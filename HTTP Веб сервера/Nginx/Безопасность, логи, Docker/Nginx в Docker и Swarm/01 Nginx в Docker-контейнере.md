# 01 Nginx в Docker-контейнере

**Тема:** Nginx в Docker и Swarm  
**Раздел:** HTTP Веб серверы → Nginx → Безопасность, логи, Docker → Docker  
**Теги:** #nginx #docker #envsubst #daemon-off

---

## Теория

### daemon off — почему это критично в контейнере

Разобрали в [[01 Master и worker процессы]], но в контексте Docker это особенно важно.

```
Без daemon off (дефолтное поведение):
  Docker запускает nginx
  nginx fork'ает себя в фон (демонизируется)
  Исходный процесс (PID 1) завершается
  Docker видит: "PID 1 завершился" → контейнер останавливается
  Nginx уже запущен в фоне, но контейнер мёртв
```

```
С daemon off:
  Docker запускает nginx
  nginx остаётся на переднем плане (PID 1)
  Docker видит: "PID 1 жив" → контейнер работает нормально
```

```dockerfile
# Способ 1 — через CMD (предпочтительнее)
CMD ["nginx", "-g", "daemon off;"]

# Способ 2 — в nginx.conf
# daemon off;  ← первая строка файла
```

> [!info] Официальный образ уже содержит daemon off
> Официальный образ `nginx` из Docker Hub уже настраивает `daemon off` в своём entrypoint. Важно помнить при сборке **собственного** образа на базе `ubuntu`/`debian` где nginx ставится через `apt`.

---

### Официальный образ nginx — структура

```bash
# Что внутри официального образа
docker run --rm nginx:latest nginx -V 2>&1 | head -5

# Основные пути в контейнере:
# /etc/nginx/nginx.conf        — главный конфиг
# /etc/nginx/conf.d/*.conf     — подключаемые конфиги
# /usr/share/nginx/html/       — дефолтный webroot
# /var/log/nginx/access.log    — симлинк на /dev/stdout
# /var/log/nginx/error.log     — симлинк на /dev/stderr
```

> [!important] Логи → stdout/stderr
> В официальном образе лог-файлы — это симлинки на `/dev/stdout` и `/dev/stderr`. Это правильный Docker-паттерн: контейнер не должен хранить логи внутри себя (эфемерный), логи идут в Docker logging driver (json-file, syslog, journald, Loki и т.п.).
>
> При использовании **собственного** образа — либо делать аналогичные симлинки, либо настроить `access_log /dev/stdout; error_log /dev/stderr warn;` в конфиге.

---

### Монтирование конфига — три варианта

#### Вариант 1 — bind mount (для разработки)

```yaml
# docker-compose.yml
services:
  nginx:
    image: nginx:latest
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./conf.d:/etc/nginx/conf.d:ro
```

Конфиг живёт на хосте, монтируется в контейнер. Изменение конфига → `docker exec nginx nginx -s reload` или перезапуск контейнера.

#### Вариант 2 — COPY в Dockerfile (для production-образа)

```dockerfile
FROM nginx:1.25-alpine

# Копируем кастомный конфиг
COPY nginx.conf /etc/nginx/nginx.conf
COPY conf.d/ /etc/nginx/conf.d/

# Копируем статику
COPY dist/ /usr/share/nginx/html/

EXPOSE 80 443
CMD ["nginx", "-g", "daemon off;"]
```

Конфиг "запечён" в образ. Изменение конфига → пересборка образа → деплой нового образа.

#### Вариант 3 — шаблон + envsubst (для гибкого конфига)

Самый гибкий для production — конфиг содержит переменные окружения, подставляемые при старте контейнера.

```bash
# nginx.conf.template
server {
    listen ${NGINX_PORT};
    server_name ${NGINX_HOST};

    location /api/ {
        proxy_pass http://${BACKEND_HOST}:${BACKEND_PORT};
    }
}
```

```dockerfile
FROM nginx:1.25-alpine

COPY nginx.conf.template /etc/nginx/templates/default.conf.template
# Официальный образ автоматически обрабатывает файлы из /etc/nginx/templates/
# через envsubst при старте контейнера
```

```yaml
# docker-compose.yml
services:
  nginx:
    image: my-nginx:latest
    environment:
      - NGINX_PORT=80
      - NGINX_HOST=api.example.com
      - BACKEND_HOST=api-service
      - BACKEND_PORT=8000
```

> [!info] Автоматическая обработка шаблонов
> Официальный образ nginx содержит entrypoint-скрипт, который при старте ищет файлы `*.template` в `/etc/nginx/templates/`, прогоняет их через `envsubst` и кладёт результат в `/etc/nginx/conf.d/`. Это встроенная механика, не нужно писать свой скрипт.

---

### envsubst — как работает и подводные камни

```bash
# Вручную — что делает envsubst
export BACKEND_HOST=api-service
export BACKEND_PORT=8000

envsubst < nginx.conf.template > /etc/nginx/nginx.conf
```

> [!warning] envsubst заменяет ВСЕ $ПЕРЕМЕННЫЕ — включая Nginx-переменные
> Nginx сам использует синтаксис `$variable` для своих переменных (`$host`, `$request_uri` и т.п.). envsubst попытается заменить и их тоже — получишь пустые строки вместо `$host`.
>
> **Решение** — указать `envsubst` явный список переменных для замены:
> ```bash
> # Заменить только явно перечисленные переменные
> envsubst '$BACKEND_HOST $BACKEND_PORT $NGINX_HOST' < nginx.conf.template > /etc/nginx/nginx.conf
> ```
> Тогда `$host`, `$request_uri` и другие Nginx-переменные останутся нетронутыми.

---

### Healthcheck для контейнера Nginx

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD curl -f http://localhost/health || exit 1
```

```yaml
# или в docker-compose.yml
services:
  nginx:
    image: my-nginx:latest
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/health"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
```

```nginx
# В конфиге — эндпоинт для health check
location = /health {
    access_log off;
    return 200 "ok\n";
    add_header Content-Type text/plain;
}
```

---

### nginx -t перед reload в контейнере

```bash
# Проверить конфиг внутри запущенного контейнера
docker exec nginx_container nginx -t

# Graceful reload (применить новый конфиг без потери соединений)
docker exec nginx_container nginx -s reload

# Полный перезапуск (только если reload не помогает)
docker restart nginx_container
```

---

## Практика

### Задание 1 — собрать минимальный кастомный образ

```dockerfile
# Dockerfile
FROM nginx:1.25-alpine

COPY nginx.conf /etc/nginx/nginx.conf

HEALTHCHECK --interval=30s --timeout=5s \
  CMD curl -f http://localhost/health || exit 1

EXPOSE 80
```

```nginx
# nginx.conf
daemon off;

events { worker_connections 1024; }

http {
    server {
        listen 80;
        location = /health { return 200 "ok\n"; }
        location / { return 200 "custom nginx image\n"; }
    }
}
```

```bash
docker build -t my-nginx:test .
docker run -d --name test-nginx -p 8080:80 my-nginx:test
curl http://localhost:8080/
docker inspect test-nginx --format='{{.State.Health.Status}}'
```

### Задание 2 — шаблон с envsubst

```bash
# nginx.conf.template
cat << 'EOF' > nginx.conf.template
server {
    listen 80;
    server_name ${NGINX_HOST};

    location / {
        proxy_pass http://${BACKEND_HOST}:${BACKEND_PORT};
        proxy_set_header Host $host;
    }
}
EOF

# Применить envsubst с явным списком переменных
export NGINX_HOST=example.com
export BACKEND_HOST=api-service
export BACKEND_PORT=8000
envsubst '$NGINX_HOST $BACKEND_HOST $BACKEND_PORT' < nginx.conf.template
# Проверить: $host в proxy_set_header остался нетронутым
```

### Задание 3 — проверить что логи идут в stdout

```bash
docker run -d --name nginx-logs nginx:latest
docker logs nginx-logs  # должны быть видны access_log и error_log
curl http://localhost:80/ 2>/dev/null || true
docker logs nginx-logs --tail 5
```

---

> [!question]- Вопросы для собеса
>
> **Q: Почему без daemon off контейнер с Nginx сразу завершается?**
> A: Docker отслеживает PID 1 запущенного процесса. Nginx по умолчанию демонизируется — форкает рабочий процесс в фон и завершает исходный PID 1. Docker видит завершение PID 1 и останавливает контейнер, хотя сам nginx ещё работал бы в фоне. `daemon off` держит nginx на переднем плане как PID 1, и контейнер работает нормально.
>
> ---
>
> **Q: Почему в официальном образе nginx лог-файлы — симлинки на /dev/stdout и /dev/stderr?**
> A: Это правильный Docker-паттерн — контейнер не должен хранить состояние (включая логи) внутри себя, потому что при пересоздании контейнера локальные файлы теряются. Логи через stdout/stderr попадают в Docker logging driver (json-file, syslog, Loki и т.п.) и могут быть собраны централизованно независимо от жизненного цикла конкретного контейнера.
>
> ---
>
> **Q: Какую проблему решает envsubst при настройке Nginx в Docker и в чём его главный подводный камень?**
> A: Позволяет хранить nginx.conf как шаблон с переменными окружения, которые подставляются при старте контейнера — не нужно пересобирать образ при изменении адреса backend. Главный подводный камень — envsubst заменяет ВСЕ `$ПЕРЕМЕННЫЕ`, включая Nginx-переменные (`$host`, `$request_uri`), обнуляя их. Решение — передавать в envsubst явный список только своих переменных для замены.
>
> ---
>
> **Q: Чем bind mount отличается от COPY при деплое конфига Nginx в Docker?**
> A: Bind mount монтирует файл с хоста в контейнер — удобно для разработки (можно менять конфиг без пересборки). Для production предпочтительнее COPY в Dockerfile — конфиг становится частью неизменяемого образа, что даёт воспроизводимые деплои и возможность откатиться к предыдущей версии образа.

---

## Связанные темы

- [[00 Nginx в Docker и Swarm — Индекс]] — оглавление блока
- [[01 Master и worker процессы]] — daemon off объяснён через архитектуру master-процесса
- [[02 Nginx в Docker Swarm]] — следующий топик
