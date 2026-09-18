# 01 Итоговая практика — production-конфиг с нуля

**Тема:** Итоговая практика  
**Раздел:** HTTP Веб серверы → Nginx → Безопасность, логи, Docker  
**Теги:** #nginx #практика #итог #production

---

## Что повторяем

Финальный топик всего курса. Собираем один production-конфиг, объединяющий материал всех 4 недель:

**Неделя 1 — Архитектура и конфигурация:**
- [[03 worker_processes и worker_connections]] — настройка воркеров
- [[05 Контекст location и наследование]] — ловушка add_header
- [[01 Типы совпадений location]] + [[02 Порядок обработки и приоритеты location]] — location-матчинг
- [[04 Переменные и map]] — map для условной логики

**Неделя 2 — Upstream, балансировка, proxy:**
- [[01 Upstream-блок и балансировка]] — least_conn, keepalive
- [[02 proxy_pass и заголовки]] — стандартные заголовки, WebSocket
- [[04 Health checks и отказоустойчивость]] — max_fails, proxy_next_upstream

**Неделя 3 — SSL/TLS, кэш, производительность:**
- [[01 TLS handshake и термины]] + [[02 OCSP stapling и HSTS]] + [[03 Редирект HTTP в HTTPS и Lets Encrypt]] — HTTPS
- [[01 HTTP2 в Nginx]] — http2 on
- [[03 gzip и Brotli]] — сжатие
- [[01 proxy_cache механизм и настройка]] + [[02 Управление кэшем]] — кэширование
- [[01 limit_req — ограничение частоты запросов]] + [[02 limit_conn — ограничение соединений]] — rate limiting
- [[01 Тюнинг воркеров и системные лимиты]] — тюнинг

**Неделя 4 — Безопасность, логи, Docker:**
- [[01 Базовый hardening]] + [[02 Защита от типовых атак]] — security headers
- [[01 log_format и access_log]] — JSON-логи
- [[02 error_log и debug-режим]] — stub_status
- [[01 auth_request — делегированная авторизация]] — API Gateway

---

## Задача

**Сценарий:** продакшн-сервер с FastAPI-бэкендом (2 инстанса), публичным API, авторизованными эндпоинтами, WebSocket-чатом, статическим фронтендом и мониторинговым эндпоинтом.

**Требования:**

1. **Тюнинг** — оптимальные worker_processes, worker_connections, worker_rlimit_nofile, sendfile, tcp_nopush, tcp_nodelay, open_file_cache, keepalive_timeout 15s

2. **Rate limiting** — 2 зоны: общий API (30 req/s, burst=50 nodelay), login (5 req/min, burst=2), возвращать 429

3. **Cache bypass map** — пропускать кэш для авторизованных запросов (Authorization header)

4. **Upstream** — 2 FastAPI-инстанса, least_conn, keepalive 32, max_fails=2 fail_timeout=10s, backup-заглушка

5. **HTTP → HTTPS редирект** — `return 301`

6. **HTTPS сервер:**
   - TLS 1.2 + 1.3
   - OCSP stapling + resolver
   - HSTS на год
   - HTTP/2
   - gzip для текстовых типов

7. **Security headers** — через include-файл (ловушка наследования add_header)

8. **JSON-логи** с `$request_time` и `$upstream_cache_status`

9. **Эндпоинты:**
   - `/health` — точное совпадение, без логов, без rate limit, без кэша
   - `/nginx_status` — stub_status, только localhost
   - `/static/` — `^~`, gzip_static, expires 30d
   - `/api/auth/login` — жёсткий rate limit, без кэша
   - `/api/public/` — кэш 5 минут, bypass для авторизованных, proxy_cache_use_stale, proxy_cache_lock
   - `/api/` — общий rate limit, auth_request, заголовки X-User-Id/X-User-Role из auth-сервиса
   - `/ws/` — WebSocket, proxy_read_timeout 3600s, proxy_buffering off
   - `/` — SPA fallback через try_files + @spa_fallback

---

## Подсказки по структуре

> [!hint]- Полное решение (разверни если застрял)
>
> ```nginx
> # /etc/nginx/snippets/proxy_params.conf
> proxy_set_header Host              $host;
> proxy_set_header X-Real-IP         $remote_addr;
> proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
> proxy_set_header X-Forwarded-Proto $scheme;
> proxy_http_version 1.1;
> ```
>
> ```nginx
> # /etc/nginx/snippets/security_headers.conf
> add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
> add_header X-Frame-Options          "SAMEORIGIN"                           always;
> add_header X-Content-Type-Options   "nosniff"                              always;
> add_header Referrer-Policy          "strict-origin-when-cross-origin"      always;
> add_header Permissions-Policy       "camera=(), microphone=()"             always;
> ```
>
> ```nginx
> # /etc/nginx/nginx.conf
> user www-data;
> worker_processes auto;
> worker_cpu_affinity auto;
> worker_rlimit_nofile 65536;
> pid /run/nginx.pid;
> error_log /var/log/nginx/error.log warn;
>
> events {
>     worker_connections 4096;
>     use epoll;
>     multi_accept on;
> }
>
> http {
>     # --- Тюнинг ---
>     sendfile    on;
>     tcp_nopush  on;
>     tcp_nodelay on;
>
>     keepalive_timeout  15;
>     keepalive_requests 500;
>
>     open_file_cache          max=1000 inactive=20s;
>     open_file_cache_valid    30s;
>     open_file_cache_min_uses 2;
>     open_file_cache_errors   on;
>
>     client_max_body_size        10m;
>     client_body_timeout         10s;
>     client_header_timeout       10s;
>     server_tokens off;
>
>     # --- gzip ---
>     gzip              on;
>     gzip_vary         on;
>     gzip_comp_level   6;
>     gzip_min_length   256;
>     gzip_types text/plain text/css application/json application/javascript text/xml;
>
>     # --- Rate limiting ---
>     limit_req_zone $binary_remote_addr zone=api_general:10m rate=30r/s;
>     limit_req_zone $binary_remote_addr zone=api_login:10m   rate=5r/m;
>     limit_req_status 429;
>
>     # --- Cache bypass map ---
>     map $http_authorization $skip_cache {
>         default    0;
>         "~*Bearer" 1;
>     }
>
>     # --- Proxy cache ---
>     proxy_cache_path /var/cache/nginx/api
>         levels=1:2
>         keys_zone=api_cache:10m
>         max_size=500m
>         inactive=30m
>         use_temp_path=off;
>
>     # --- Auth cache ---
>     proxy_cache_path /var/cache/nginx/auth
>         levels=1:2
>         keys_zone=auth_cache:1m
>         max_size=10m
>         use_temp_path=off;
>
>     # --- JSON access log ---
>     log_format json_log escape=json
>         '{"time":"$time_iso8601",'
>          '"remote_addr":"$remote_addr",'
>          '"request":"$request",'
>          '"status":$status,'
>          '"request_time":$request_time,'
>          '"upstream_response_time":"$upstream_response_time",'
>          '"cache_status":"$upstream_cache_status",'
>          '"http_user_agent":"$http_user_agent"}';
>
>     # --- Upstream ---
>     upstream fastapi_backend {
>         least_conn;
>         server 10.0.0.1:8000 max_fails=2 fail_timeout=10s;
>         server 10.0.0.2:8000 max_fails=2 fail_timeout=10s;
>         server 127.0.0.1:9999 backup;
>         keepalive 32;
>     }
>
>     upstream auth_service {
>         server 10.0.0.3:8001;
>         keepalive 16;
>     }
>
>     # --- HTTP → HTTPS редирект ---
>     server {
>         listen 80;
>         server_name api.example.com;
>         return 301 https://$host$request_uri;
>     }
>
>     # --- Основной HTTPS сервер ---
>     server {
>         listen 443 ssl;
>         http2 on;
>         server_name api.example.com;
>
>         ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
>         ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;
>         ssl_protocols TLSv1.2 TLSv1.3;
>         ssl_stapling on;
>         ssl_stapling_verify on;
>         ssl_trusted_certificate /etc/letsencrypt/live/api.example.com/chain.pem;
>         resolver 8.8.8.8 1.1.1.1 valid=300s;
>
>         access_log /var/log/nginx/access.log json_log buffer=64k flush=5s;
>
>         root /var/www/html;
>
>         # --- health check ---
>         location = /health {
>             access_log off;
>             return 200 "ok\n";
>             add_header Content-Type text/plain;
>         }
>
>         # --- stub_status ---
>         location = /nginx_status {
>             stub_status;
>             allow 127.0.0.1;
>             deny all;
>             access_log off;
>         }
>
>         # --- статика ---
>         location ^~ /static/ {
>             include /etc/nginx/snippets/security_headers.conf;
>             gzip_static on;
>             expires 30d;
>             add_header Cache-Control "public, immutable";
>         }
>
>         # --- login с жёстким лимитом ---
>         location = /api/auth/login {
>             include /etc/nginx/snippets/security_headers.conf;
>             include /etc/nginx/snippets/proxy_params.conf;
>             limit_req zone=api_login burst=2 nodelay;
>             proxy_pass http://fastapi_backend;
>         }
>
>         # --- публичный кэшируемый API ---
>         location /api/public/ {
>             include /etc/nginx/snippets/security_headers.conf;
>             include /etc/nginx/snippets/proxy_params.conf;
>             limit_req zone=api_general burst=50 nodelay;
>             proxy_pass http://fastapi_backend;
>
>             proxy_cache api_cache;
>             proxy_cache_key "$scheme$request_method$host$request_uri";
>             proxy_cache_valid 200 5m;
>             proxy_cache_bypass $skip_cache;
>             proxy_no_cache $skip_cache;
>             proxy_cache_use_stale error timeout updating http_500 http_502 http_503;
>             proxy_cache_background_update on;
>             proxy_cache_lock on;
>             add_header X-Cache-Status $upstream_cache_status always;
>         }
>
>         # --- защищённый API через auth_request ---
>         location /api/ {
>             include /etc/nginx/snippets/security_headers.conf;
>             include /etc/nginx/snippets/proxy_params.conf;
>             limit_req zone=api_general burst=50 nodelay;
>
>             auth_request /auth-check;
>             auth_request_set $user_id   $upstream_http_x_user_id;
>             auth_request_set $user_role $upstream_http_x_user_role;
>             proxy_set_header X-User-Id   $user_id;
>             proxy_set_header X-User-Role $user_role;
>
>             error_page 401 = @login_redirect;
>
>             proxy_next_upstream error timeout http_502 http_503;
>             proxy_next_upstream_tries 2;
>             proxy_connect_timeout 3s;
>             proxy_read_timeout 30s;
>
>             proxy_pass http://fastapi_backend;
>         }
>
>         # --- WebSocket ---
>         location /ws/ {
>             include /etc/nginx/snippets/proxy_params.conf;
>             proxy_set_header Upgrade    $http_upgrade;
>             proxy_set_header Connection "upgrade";
>             proxy_read_timeout  3600s;
>             proxy_buffering     off;
>             proxy_pass http://fastapi_backend;
>         }
>
>         # --- auth check (internal) ---
>         location = /auth-check {
>             internal;
>             proxy_pass http://auth_service/verify;
>             proxy_pass_request_body off;
>             proxy_set_header Content-Length "";
>             proxy_set_header X-Original-URI $request_uri;
>
>             proxy_cache auth_cache;
>             proxy_cache_key "$http_authorization";
>             proxy_cache_valid 200 30s;
>             proxy_ignore_headers Cache-Control;
>         }
>
>         # --- SPA fallback ---
>         location / {
>             include /etc/nginx/snippets/security_headers.conf;
>             try_files $uri $uri/ @spa_fallback;
>         }
>
>         location @spa_fallback {
>             rewrite ^ /index.html break;
>         }
>
>         location @login_redirect {
>             return 302 /login?next=$request_uri;
>         }
>     }
> }
> ```

---

## Самопроверка — таблица прогноза

| Ситуация | Ожидаемое поведение | Проверено? |
|---|---|---|
| `GET http://api.example.com/api/users` | | ⬜ |
| `GET https://api.example.com/health` | | ⬜ |
| `GET https://api.example.com/static/app.css` | | ⬜ |
| `POST https://api.example.com/api/auth/login` × 10 за минуту | | ⬜ |
| `GET https://api.example.com/api/public/items` — первый запрос | | ⬜ |
| `GET https://api.example.com/api/public/items` — повторный | | ⬜ |
| `GET https://api.example.com/api/users` без Authorization | | ⬜ |
| `GET https://api.example.com/api/users` с Bearer-токеном | | ⬜ |
| WebSocket соединение на `/ws/chat` без активности 10 минут | | ⬜ |
| Backend упал, `/api/public/items` закэшировано | | ⬜ |
| `GET https://api.example.com/some/spa-route` (файла нет) | | ⬜ |

> [!important] Ключевые проверки на понимание
>
> **1.** Почему `/static/app.js.php` НЕ попадёт на FastAPI, даже если позже кто-то добавит `location ~ \.php$`?
> Подсказка: [[02 Порядок обработки и приоритеты location]] — `^~` блокирует проверку regex.
>
> **2.** Почему security headers из `/api/public/` location присутствуют, даже хотя там есть свои `add_header` (X-Cache-Status)?
> Подсказка: [[05 Контекст location и наследование]] — именно поэтому используется include-файл.
>
> **3.** Почему auth_request к `/auth-check` не виден клиенту и не увеличивает число запросов в access_log?
> Подсказка: [[04 Фазы обработки запроса]] — internal подзапрос не проходит через LOG-фазу как отдельный запрос.

---

## Финальный чек-лист — всего курса

### Неделя 1 — Архитектура
- [ ] Могу объяснить разницу master и worker процессов
- [ ] Понимаю event loop и почему один воркер держит тысячи соединений
- [ ] Знаю иерархию контекстов: main → events → http → server → location
- [ ] Понимаю алгоритм выбора location и приоритеты (=, ^~, ~, prefix)
- [ ] Знаю ловушку наследования proxy_set_header и add_header

### Неделя 2 — Upstream
- [ ] Знаю все 5 алгоритмов балансировки и когда какой выбрать
- [ ] Понимаю разницу слеша в proxy_pass (с/без)
- [ ] Знаю 4 стандартных заголовка proxy и зачем каждый
- [ ] Понимаю разницу proxy_connect/send/read_timeout
- [ ] Знаю что open-source Nginx не имеет активных health checks

### Неделя 3 — Производительность
- [ ] Могу объяснить TLS handshake по шагам
- [ ] Знаю что такое OCSP stapling и зачем resolver
- [ ] Понимаю разницу TCP head-of-line blocking (HTTP/2 не решает) и QUIC
- [ ] Знаю ловушку Nginx-переменных при использовании envsubst
- [ ] Понимаю разницу proxy_cache_bypass (чтение) vs proxy_no_cache (запись)
- [ ] Знаю что такое cache stampede и как proxy_cache_lock решает
- [ ] Понимаю разницу limit_req (частота) / limit_conn (параллелизм) / limit_rate (скорость)

### Неделя 4 — Production
- [ ] Знаю зачем каждый security header (X-Frame, nosniff, CSP)
- [ ] Знаю ловушку add_header inheritance и как её обойти через include
- [ ] Понимаю как работает auth_request и как передать данные auth-сервиса в backend
- [ ] Понимаю разницу Docker configs vs secrets
- [ ] Знаю зачем order: start-first при rolling update в Swarm
- [ ] Понимаю ловушку envsubst с Nginx-переменными в Docker

---

## Финальные вопросы для собеса — вперемешку по всему курсу

> [!question]- Открыть финальные вопросы
>
> **Q: Объясни полный путь HTTP-запроса через Nginx — от TCP-соединения до ответа клиенту.**
> A: Клиент устанавливает TCP-соединение (TLS handshake если HTTPS). Воркер принимает его через epoll. Запрос проходит через 11 фаз: POST_READ → SERVER_REWRITE → FIND_CONFIG (выбор location) → REWRITE → POST_REWRITE → PREACCESS (limit_req/limit_conn) → ACCESS (allow/deny, auth_request) → POST_ACCESS → PRECONTENT (try_files) → CONTENT (proxy_pass, return) → LOG. На каждой фазе срабатывают зарегистрированные модули.
>
> ---
>
> **Q: У тебя 4 ядра. Какой максимум одновременных клиентов при worker_connections 4096, если Nginx работает как reverse proxy?**
> A: `max_clients = worker_processes × worker_connections / 2` = 4 × 4096 / 2 = 8 192. Делится на 2 потому что каждое проксируемое соединение использует 2 file descriptor: от клиента к Nginx и от Nginx к backend. Также нужно убедиться что `worker_rlimit_nofile ≥ worker_connections` и системный `ulimit -n` не меньше.
>
> ---
>
> **Q: Что произойдёт если в location /api/ добавить один свой add_header, при этом security headers заданы в server-блоке?**
> A: Все `add_header` из server-блока перестанут применяться для этого location — это ловушка наследования: если в дочернем контексте есть хотя бы один свой `add_header`, все из родителя теряются. Решение — вынести security headers в `include`-файл и подключать его явно в каждом location.
>
> ---
>
> **Q: Backend отдаёт Cache-Control: private. Закэширует ли Nginx ответ, если proxy_cache настроен?**
> A: Нет. Nginx по умолчанию уважает Cache-Control от backend — `private` означает "только браузер клиента, не промежуточные прокси". Nginx это соблюдает даже при настроенном `proxy_cache_valid`. Обойти можно через `proxy_ignore_headers Cache-Control`, но это осознанное и потенциально небезопасное решение.
>
> ---
>
> **Q: Клиент жалуется на медленный ответ API. Как по логам определить — проблема в Nginx или в backend?**
> A: Сравнить `$request_time` и `$upstream_response_time` в access_log (оба должны логироваться в кастомном формате). Если `$upstream_response_time` ≈ `$request_time` — backend медленный. Если `$request_time` значительно больше — узкое место в сети между клиентом и Nginx, или в буферизации на стороне Nginx. Дополнительно проверить `$upstream_addr` — не перегружен ли конкретный инстанс.
>
> ---
>
> **Q: Расскажи про свой опыт с Nginx в Docker Swarm — какие были нетривиальные моменты?**
> A: (Здесь используй свой реальный опыт с Tele2/chat-service.) Ключевые точки которые стоит упомянуть: `daemon off` для корректной работы как PID 1, Docker configs для nginx.conf (immutable, обновляем через создание новой версии), Docker secrets для SSL (нельзя прочитать обратно), ловушка envsubst с Nginx-переменными (`$host`), rolling update с `order: start-first` + health check для zero-downtime, deploy hook для обновления certbot-сертификатов.

---

## Связанные темы

- Весь курс — это и есть список связанных тем. Используй checklists выше для навигации.
