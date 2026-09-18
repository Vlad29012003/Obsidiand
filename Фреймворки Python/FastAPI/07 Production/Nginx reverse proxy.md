---
tags:
  - fastapi
  - nginx
  - deployment
  - infra
  - lvl/middle+
date: {{date}}
---

# Nginx — Reverse Proxy для FastAPI

## Зачем нужен

Nginx — входная точка системы перед FastAPI:

- Принимает HTTP/HTTPS запросы от клиентов
- Проксирует их в приложение
- Обрабатывает TLS (HTTPS) — FastAPI работает по чистому HTTP
- Управляет заголовками, таймаутами, rate limiting
- Отдаёт статические файлы быстрее Python
- Балансирует нагрузку между несколькими инстансами

---

## Архитектура

```
Client
  │
  ▼
Nginx :443 (TLS termination, rate limit, gzip)
  │
  ▼
Gunicorn + UvicornWorker :8000
  │
  ▼
FastAPI app
```

> [!tip] Приложение не торчит наружу — Nginx единственная точка входа. Gunicorn слушает только внутри Docker-сети.

---

## upstream блок — основа проксирования

> [!warning] Без `upstream` нет нормального проксирования и балансировки
> Это то, что отличает рабочий конфиг от учебного примера.

```nginx
upstream fastapi_app {
    server app:8000;

    # Несколько инстансов — балансировка round-robin:
    # server app1:8000;
    # server app2:8000;
    # server app3:8000;

    # Least connections — лучше для долгих запросов:
    # least_conn;

    keepalive 32;  # пул keep-alive соединений к upstream
}
```

---

## Полная конфигурация — HTTP → HTTPS redirect

```nginx
# /etc/nginx/conf.d/app.conf

# HTTP — только редирект на HTTPS
server {
    listen 80;
    server_name example.com www.example.com;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;  # для Let's Encrypt
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

# HTTPS — основной сервер
server {
    listen 443 ssl http2;
    server_name example.com www.example.com;

    # TLS
    ssl_certificate     /etc/ssl/certs/cert.pem;
    ssl_certificate_key /etc/ssl/private/key.pem;

    # Безопасные протоколы (не TLS 1.0/1.1)
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_ciphers         HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;
    ssl_session_cache   shared:SSL:10m;
    ssl_session_timeout 10m;

    # Gzip сжатие
    gzip on;
    gzip_types text/plain application/json application/javascript text/css;
    gzip_min_length 1000;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN"          always;
    add_header X-Content-Type-Options "nosniff"      always;
    add_header X-XSS-Protection "1; mode=block"      always;
    add_header Referrer-Policy "strict-origin"        always;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    # Rate limiting (зона определяется в http блоке)
    limit_req zone=api burst=20 nodelay;

    # Статические файлы — Nginx отдаёт напрямую, без Python
    location /static/ {
        alias /app/static/;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    # Основной проксинг
    location / {
        proxy_pass http://fastapi_app;

        # Обязательные заголовки
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;  # важно для HTTPS!

        # Таймауты
        proxy_connect_timeout 5s;
        proxy_read_timeout    60s;
        proxy_send_timeout    60s;

        # Буферизация
        proxy_buffering    on;
        proxy_buffer_size  4k;
        proxy_buffers      8 8k;
    }

    # WebSocket (отдельный location если нужен)
    location /ws/ {
        proxy_pass http://fastapi_app;

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Обязательно для WebSocket
        proxy_http_version 1.1;
        proxy_set_header Upgrade    $http_upgrade;
        proxy_set_header Connection "upgrade";

        proxy_read_timeout 3600s;  # долгие соединения
    }
}
```

---

## nginx.conf — глобальный http блок

```nginx
# /etc/nginx/nginx.conf
http {
    # Rate limiting — определяется здесь, используется в server
    limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

    # Логи
    log_format main '$remote_addr - $remote_user [$time_local] '
                    '"$request" $status $body_bytes_sent '
                    '"$http_referer" "$http_user_agent" '
                    'rt=$request_time uct=$upstream_connect_time '
                    'uht=$upstream_header_time urt=$upstream_response_time';

    access_log /var/log/nginx/access.log main;

    include /etc/nginx/conf.d/*.conf;
}
```

---

## Важные заголовки — почему каждый нужен

| Заголовок           | Что передаёт              | Зачем FastAPI                     |
| ------------------- | ------------------------- | --------------------------------- |
| `Host`              | Оригинальный хост клиента | URL generation, роутинг           |
| `X-Real-IP`         | IP клиента                | Логи, rate limiting, геолокация   |
| `X-Forwarded-For`   | Цепочка прокси            | Аудит, безопасность               |
| `X-Forwarded-Proto` | `http` или `https`        | Генерация правильных redirect URL |

> [!danger] Без `X-Forwarded-Proto` FastAPI генерирует `http://` ссылки даже когда сайт работает по HTTPS
> Это ломает OAuth redirect, cookies с `secure` флагом и swagger UI.

---

## FastAPI — ProxyHeadersMiddleware

Nginx передаёт заголовки — но FastAPI должен их читать. Без middleware `request.client.host` вернёт IP Nginx, а не клиента.

```python
from fastapi import FastAPI
from uvicorn.middleware.proxy_headers import ProxyHeadersMiddleware

app = FastAPI()

# Доверяем заголовкам только от нашего Nginx
app.add_middleware(ProxyHeadersMiddleware, trusted_hosts="*")

# Строже — только конкретный IP nginx-контейнера:
# app.add_middleware(ProxyHeadersMiddleware, trusted_hosts="172.20.0.0/16")

@app.get("/debug")
async def debug(request: Request):
    return {
        "client_ip": request.client.host,        # реальный IP клиента
        "forwarded_for": request.headers.get("x-forwarded-for"),
        "proto": request.headers.get("x-forwarded-proto"),
    }
```

---

## Rate Limiting

```nginx
# В http блоке nginx.conf:
# 10 запросов/сек с одного IP, зона 10MB (~160k адресов)
limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

# В location:
location /api/ {
    limit_req zone=api burst=20 nodelay;
    # burst=20  — разрешить всплеск до 20 запросов
    # nodelay   — не ставить в очередь, сразу 429 если burst исчерпан

    proxy_pass http://fastapi_app;
}

# Более мягко для авторизованных эндпоинтов:
location /api/auth/ {
    limit_req zone=api burst=5 nodelay;
    proxy_pass http://fastapi_app;
}
```

---

## Docker Compose интеграция

```yaml
# docker-compose.yml
services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./static:/app/static:ro
      - ./certbot/conf:/etc/ssl:ro
      - ./certbot/www:/var/www/certbot:ro
    depends_on:
      app:
        condition: service_healthy
    restart: always

  app:
    build: .
    expose:
      - "8000"        # только внутри сети, не наружу!
    # НЕ ports — app не должен быть доступен снаружи
    env_file:
      - .env
    depends_on:
      db:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s
    restart: always

  db:
    image: postgres:15-alpine
    expose:
      - "5432"        # только внутри сети
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 5s
      retries: 5
    restart: always

volumes:
  postgres_data:
```

> [!tip] `expose` vs `ports`
> - `expose` — порт виден только внутри Docker-сети
> - `ports` — порт проброшен на хост-машину
>
> У `app` и `db` должен быть только `expose`. Снаружи — только Nginx.

---

## Структура файлов

```
project/
├── docker-compose.yml
├── Dockerfile
├── nginx/
│   ├── nginx.conf          # глобальный http блок
│   └── conf.d/
│       └── app.conf        # конфиг сервера
├── static/                 # статика (монтируется в nginx)
└── certbot/
    ├── conf/               # SSL сертификаты
    └── www/                # для ACME challenge
```

---

## Таймауты — что каждый значит

```nginx
proxy_connect_timeout 5s;   # время на установку соединения с upstream
proxy_read_timeout    60s;  # время ожидания ответа от upstream
proxy_send_timeout    60s;  # время на отправку запроса к upstream
```

> [!warning] Для долгих операций (экспорт, ML inference) увеличь `proxy_read_timeout`
> Иначе Nginx вернёт 504 Gateway Timeout раньше, чем FastAPI закончит работу.

---

## Анти-паттерны

- ❌ Проксировать без заголовков — ломаются логи, IP, HTTPS-редиректы
- ❌ Нет `X-Forwarded-Proto` — FastAPI генерирует `http://` ссылки на HTTPS сайте
- ❌ Открывать `ports` у app — контейнер доступен в обход Nginx
- ❌ Нет HTTP → HTTPS редиректа — часть трафика идёт незашифрованной
- ❌ Старые TLS протоколы — TLS 1.0/1.1 уязвимы, запрети явно
- ❌ Нет rate limiting — открыт для брутфорса и DDoS
- ❌ Нет `ProxyHeadersMiddleware` в FastAPI — `request.client.host` возвращает IP Nginx
- ❌ WebSocket без `Upgrade` заголовков — соединение не устанавливается
- ❌ Нет таймаутов — зависшие соединения накапливаются

---

## Итог

| Компонент     | Ключевое решение                                           |
| ------------- | ---------------------------------------------------------- |
| Проксирование | `upstream` блок + `keepalive`                              |
| HTTPS         | TLS в Nginx, FastAPI по HTTP внутри                        |
| Заголовки     | Host + X-Real-IP + X-Forwarded-For + **X-Forwarded-Proto** |
| FastAPI       | `ProxyHeadersMiddleware` обязателен                        |
| Безопасность  | Security headers + rate limiting + только `expose` у app   |
| WebSocket     | `Upgrade` + `Connection` + увеличенный `read_timeout`      |
| Docker        | `expose` у app, `ports` только у Nginx                     |

> [!success] Nginx = единственная точка входа в систему
> `upstream` + правильные заголовки + `ProxyHeadersMiddleware` — это то, что отличает рабочий прод от учебного примера.
