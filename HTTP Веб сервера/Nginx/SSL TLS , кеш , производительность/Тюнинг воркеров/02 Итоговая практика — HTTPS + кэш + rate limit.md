# 02 Итоговая практика — HTTPS + кэш + rate limit

**Тема:** Тюнинг и итоговая практика  
**Раздел:** HTTP Веб серверы → Nginx → SSL/TLS, кэш, производительность → Тюнинг и практика  
**Теги:** #nginx #практика #повторение #итог

---

## Что повторяем

Финальный топик недели 3 — собираем production-приближенный конфиг, объединяющий все темы недели:

- [[01 TLS handshake и термины]] + [[02 OCSP stapling и HSTS]] + [[03 Редирект HTTP в HTTPS и Lets Encrypt]] — SSL/TLS
- [[01 HTTP2 в Nginx]] + [[02 HTTP3 и QUIC]] + [[03 gzip и Brotli]] — протоколы и сжатие
- [[01 proxy_cache механизм и настройка]] + [[02 Управление кэшем]] — кэширование
- [[01 limit_req — ограничение частоты запросов]] + [[02 limit_conn — ограничение соединений]] — rate limiting
- [[01 Тюнинг воркеров и системные лимиты]] — тюнинг

---

## Задача

Условный сценарий: публичный API с HTTPS, статическим фронтендом и несколькими типами эндпоинтов с разными требованиями к кэшу, лимитам и производительности.

**Требования:**

1. **Редирект HTTP → HTTPS** — на 80-м порту, с правильным 301
2. **TLS 1.2 + 1.3** — только современные протоколы, OCSP stapling, HSTS на год
3. **HTTP/2** — включён на 443
4. **gzip** — для текстовых типов, уровень 6, минимум 256 байт
5. **Rate limiting** — 20 req/s на общий API с burst=30 nodelay, жёсткий лимит 5 req/min на `/api/auth/login` (anti-brute-force), возвращать 429 вместо 503
6. **Кэширование** — `/api/public/` кэшировать на 5 минут, с обходом кэша для авторизованных запросов (через `Authorization` заголовок), `proxy_cache_use_stale` для fault tolerance, `proxy_cache_lock` против stampede
7. **Health-check** (`/health`) — точное совпадение, без кэша, без логов, без rate limiting
8. **Тюнинг** — sendfile, tcp_nopush, tcp_nodelay, open_file_cache, keepalive_timeout 15s

---

## Подсказки по структуре (если нужно подсмотреть)

> [!hint]- Структура решения (разверни если застрял)
>
> ```nginx
> # nginx.conf — верхний уровень
> worker_processes auto;
> worker_rlimit_nofile 65536;
>
> events {
>     worker_connections 4096;
>     use epoll;
>     multi_accept on;
> }
>
> http {
>     # Rate limiting zones
>     limit_req_zone $binary_remote_addr zone=api_general:10m rate=20r/s;
>     limit_req_zone $binary_remote_addr zone=api_login:10m rate=5r/m;
>     limit_req_status 429;
>
>     # Cache bypass map
>     map $http_authorization $skip_cache {
>         default 0;
>         "~*Bearer" 1;
>     }
>
>     # Proxy cache zone
>     proxy_cache_path /var/cache/nginx/api
>         levels=1:2
>         keys_zone=api_cache:10m
>         max_size=500m
>         inactive=30m
>         use_temp_path=off;
>
>     # I/O тюнинг
>     sendfile on;
>     tcp_nopush on;
>     tcp_nodelay on;
>     keepalive_timeout 15;
>     keepalive_requests 500;
>
>     # Файловый кэш
>     open_file_cache max=1000 inactive=20s;
>     open_file_cache_valid 30s;
>     open_file_cache_min_uses 2;
>     open_file_cache_errors on;
>
>     # gzip
>     gzip on;
>     gzip_vary on;
>     gzip_comp_level 6;
>     gzip_min_length 256;
>     gzip_types text/plain text/css application/json application/javascript;
>
>     # HTTP → HTTPS редирект
>     server {
>         listen 80;
>         server_name api.example.com;
>         return 301 https://$host$request_uri;
>     }
>
>     server {
>         listen 443 ssl;
>         http2 on;
>         server_name api.example.com;
>
>         ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
>         ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;
>         ssl_protocols TLSv1.2 TLSv1.3;
>
>         ssl_stapling on;
>         ssl_stapling_verify on;
>         ssl_trusted_certificate /etc/letsencrypt/live/api.example.com/chain.pem;
>         resolver 8.8.8.8 valid=300s;
>
>         add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
>
>         # Health check — без всего лишнего
>         location = /health {
>             access_log off;
>             return 200 "ok\n";
>         }
>
>         # Login — жёсткий anti-brute-force лимит
>         location = /api/auth/login {
>             limit_req zone=api_login burst=2 nodelay;
>             proxy_pass http://backend;
>         }
>
>         # Публичный API — кэширование + общий rate limit
>         location /api/public/ {
>             limit_req zone=api_general burst=30 nodelay;
>
>             proxy_pass http://backend;
>             proxy_cache api_cache;
>             proxy_cache_key "$scheme$request_method$host$request_uri";
>             proxy_cache_valid 200 5m;
>
>             proxy_cache_bypass $skip_cache;
>             proxy_no_cache $skip_cache;
>
>             proxy_cache_use_stale error timeout updating http_500 http_502 http_503;
>             proxy_cache_background_update on;
>             proxy_cache_lock on;
>
>             add_header X-Cache-Status $upstream_cache_status;
>         }
>
>         # Общий API
>         location /api/ {
>             limit_req zone=api_general burst=30 nodelay;
>             proxy_pass http://backend;
>         }
>     }
> }
> ```

---

## Самопроверка — таблица прогноза

| Ситуация | Ожидаемое поведение (твой прогноз) | Проверено? |
|---|---|---|
| `GET http://api.example.com/api/users` | | ⬜ |
| `GET https://api.example.com/health` | | ⬜ |
| `POST https://api.example.com/api/auth/login` × 10 за минуту | | ⬜ |
| `GET https://api.example.com/api/public/items` (первый запрос) | | ⬜ |
| `GET https://api.example.com/api/public/items` (повторный) | | ⬜ |
| `GET https://api.example.com/api/public/items` + `Authorization: Bearer ...` | | ⬜ |
| 25 одновременных запросов на `/api/users` (выше burst=30) | | ⬜ |
| Backend упал, но `/api/public/items` уже закэшировано | | ⬜ |

> [!important] Ключевая проверка на понимание
> Объясни вслух: почему `/health` не должен проходить через `limit_req zone=api_general` — и как конфиг выше это гарантирует? Подсказка: алгоритм выбора `location` из [[02 Порядок обработки и приоритеты location]].

---

## Чек-лист закрытия недели 3

**SSL/TLS:**
- [ ] Могу объяснить TLS handshake по шагам, включая роль SNI
- [ ] Знаю что такое OCSP stapling и зачем нужен resolver
- [ ] Понимаю разницу HSTS vs HSTS preload и риски preload
- [ ] Знаю зачем нужен deploy hook при Certbot auto-renewal

**HTTP/2, HTTP/3, сжатие:**
- [ ] Понимаю разницу между head-of-line blocking на уровне приложения (HTTP/1.1) и транспорта (TCP)
- [ ] Знаю новый синтаксис HTTP/2 в Nginx (`http2 on;` vs `listen ... http2`)
- [ ] Понимаю зачем нужен Alt-Svc заголовок для HTTP/3
- [ ] Знаю почему не сжимать jpeg/png/mp4
- [ ] Понимаю разницу gzip "на лету" vs gzip_static

**Кэширование:**
- [ ] Знаю разницу browser caching vs proxy caching
- [ ] Понимаю ловушку с proxy_cache_key и персонализированными ответами
- [ ] Знаю что такое microcaching и зачем кэшировать на 1 секунду
- [ ] Понимаю разницу proxy_cache_bypass (чтение) vs proxy_no_cache (запись)
- [ ] Знаю что такое cache stampede и как proxy_cache_lock его решает

**Rate limiting:**
- [ ] Понимаю разницу limit_req (частота) vs limit_conn (параллелизм) vs limit_rate (скорость)
- [ ] Знаю алгоритм leaky bucket и как burst+nodelay меняет поведение
- [ ] Могу настроить anti-brute-force для login-эндпоинта

**Тюнинг:**
- [ ] Понимаю три слоя тюнинга (ОС → Nginx main → Nginx http)
- [ ] Знаю зачем tcp_nopush + tcp_nodelay вместе, а не по отдельности
- [ ] Понимаю что кэширует open_file_cache

---

> [!question]- Финальные вопросы для собеса (вперемешку по всей неделе 3)
>
> **Q: Backend вернул Cache-Control: no-store. Nginx всё равно закэширует ответ, если proxy_cache_valid настроен?**
> A: Нет. По умолчанию Nginx уважает Cache-Control от backend — `no-store` означает "не кэшировать нигде вообще", и Nginx этому следует, даже если `proxy_cache_valid` настроен на зону. Переопределить это можно через `proxy_ignore_headers Cache-Control`, но это осознанное и потенциально небезопасное решение.
>
> ---
>
> **Q: Почему /health в этом конфиге не попадает под limit_req zone=api_general, хотя та директива есть в /api/ location?**
> A: Потому что `location = /health` — точное совпадение, которое по алгоритму приоритетов выигрывает у префиксного `location /api/`. Запрос попадает ровно в один location, и этот один location — `/health` без каких-либо limit_req. Алгоритм выбора location не "применяет все подходящие" — он выбирает один, наиболее специфичный.
>
> ---
>
> **Q: Certbot продлил сертификат ночью. Утром клиенты жалуются что видят просроченный сертификат. Что проверить первым делом?**
> A: Наличие и корректность deploy hook. Certbot обновляет файл на диске, но Nginx держит старый сертификат в памяти и не узнаёт об изменении файла без явного reload. Deploy hook в `/etc/letsencrypt/renewal-hooks/deploy/` должен вызывать `nginx -s reload` после каждого успешного продления. Проверить: существует ли скрипт, исполняемый ли он (`chmod +x`), и нет ли в нём ошибок (`sudo certbot renew --dry-run`).
>
> ---
>
> **Q: Почему 50 параллельных запросов на /api/public/items не перегрузили backend, хотя он обычно их обрабатывает?**
> A: Если ответ уже есть в proxy_cache — Nginx отдаёт его из кэша напрямую, вообще не обращаясь к backend. Плюс `proxy_cache_lock` гарантирует что при истёкшем кэше на backend уходит только один запрос на обновление, а остальные ждут результата — защита от cache stampede.
>
> ---
>
> **Q: Клиент жалуется что HTTP/3 не работает, хотя nginx запущен с QUIC-listener. Назови три вещи для проверки.**
> A: Первое — открыт ли UDP/443 в firewall (самая частая причина; HTTP/3 идёт по UDP, а не TCP). Второе — есть ли заголовок `Alt-Svc: h3=":443"` в ответах (без него браузер не узнает что нужно пробовать HTTP/3). Третье — поддерживает ли текущая сборка Nginx QUIC (`nginx -V 2>&1 | grep -i quic`).

---

## Связанные темы

- [[00 Тюнинг и итоговая практика — Индекс]] — оглавление блока, блок и неделя 3 закрыты
- [[01 Тюнинг воркеров и системные лимиты]] — предыдущий топик
- [[02 Порядок обработки и приоритеты location]] — логика выбора location в чек-листе
