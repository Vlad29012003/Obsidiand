# 01 auth_request — делегированная авторизация

**Тема:** Nginx как API Gateway  
**Раздел:** HTTP Веб серверы → Nginx → Безопасность, логи, Docker → API Gateway  
**Теги:** #nginx #auth_request #авторизация #api-gateway

---

## Теория

### Идея — вынести авторизацию из backend

Стандартный паттерн: каждый микросервис сам проверяет JWT/сессию клиента. Это дублирование логики — при изменении правил авторизации нужно обновлять каждый сервис.

```
БЕЗ auth_request (авторизация в каждом сервисе):
  Клиент → Nginx → Service A (сам проверяет токен)
  Клиент → Nginx → Service B (сам проверяет токен)
  Клиент → Nginx → Service C (сам проверяет токен)
  → дублирование, рассинхронизация правил

С auth_request (централизованная авторизация):
  Клиент → Nginx → Auth Service (единственное место проверки)
                ↓ (если 200 OK)
              Backend Service (уже доверяет — Nginx проверил)
```

---

### Как работает auth_request

```nginx
location /api/ {
    auth_request /auth-check;
    proxy_pass http://backend;
}

location = /auth-check {
    internal;
    proxy_pass http://auth-service/verify;
    proxy_pass_request_body off;           # тело запроса не нужно auth-сервису
    proxy_set_header Content-Length "";
    proxy_set_header X-Original-URI $request_uri;
}
```

**Что происходит при запросе на `/api/users`:**

```
1. Клиент → Nginx: GET /api/users (с токеном в заголовке Authorization)

2. Nginx делает внутренний подзапрос:
   → GET http://auth-service/verify
     Authorization: Bearer <токен из запроса клиента>
     X-Original-URI: /api/users

3. Auth-сервис проверяет токен:
   → 200 OK           — токен валиден → Nginx продолжает
   → 401 Unauthorized — токен невалиден → Nginx возвращает 401 клиенту
   → 403 Forbidden    — токен валиден, но прав нет → клиент получает 403

4. Если 200 → Nginx проксирует оригинальный запрос на backend
```

> [!important] auth_request — подзапрос, не редирект
> Клиент не видит и не знает про запрос к auth-сервису. Это внутренний механизм Nginx — клиент ждёт ответа на свой запрос, пока Nginx в фоне синхронно проверяет токен. Если auth-сервис медленный — это напрямую увеличивает latency каждого запроса.

---

### auth_request_set — передать данные от auth-сервиса в backend

Auth-сервис может вернуть полезную информацию в заголовках — например, ID пользователя, роль, организацию. `auth_request_set` позволяет сохранить эти заголовки в переменные Nginx, а потом передать в backend.

```nginx
location /api/ {
    auth_request /auth-check;

    # Сохранить заголовки из ответа auth-сервиса в переменные
    auth_request_set $user_id   $upstream_http_x_user_id;
    auth_request_set $user_role $upstream_http_x_user_role;

    # Передать их backend как заголовки запроса
    proxy_set_header X-User-Id   $user_id;
    proxy_set_header X-User-Role $user_role;

    proxy_pass http://backend;
}
```

```
Auth-сервис возвращает:
  HTTP/1.1 200 OK
  X-User-Id: 42
  X-User-Role: admin

Nginx сохраняет → передаёт backend:
  X-User-Id: 42
  X-User-Role: admin
```

Backend получает уже расшифрованные данные о пользователе без необходимости самому работать с токеном — это и есть суть паттерна.

---

### Обработка 401 — редирект на логин

```nginx
location /api/ {
    auth_request /auth-check;
    error_page 401 = @login_redirect;
    proxy_pass http://backend;
}

location = /auth-check {
    internal;
    proxy_pass http://auth-service/verify;
    proxy_pass_request_body off;
    proxy_set_header Content-Length "";
}

location @login_redirect {
    return 302 /login?next=$request_uri;
}
```

Когда auth-сервис вернул 401 — Nginx делает internal redirect (через named location `@login_redirect`) и возвращает клиенту редирект на страницу логина. Это уже разобранный в [[03 Named locations]] паттерн в реальном применении.

---

### Кэширование auth_request — снизить нагрузку на auth-сервис

Каждый запрос к `/api/` генерирует подзапрос к auth-сервису. При высокой нагрузке auth-сервис может стать узким местом. Решение — кэшировать успешные ответы от него.

```nginx
http {
    proxy_cache_path /var/cache/nginx/auth
        levels=1:2
        keys_zone=auth_cache:1m
        max_size=10m
        inactive=5m
        use_temp_path=off;
}

location = /auth-check {
    internal;
    proxy_pass http://auth-service/verify;
    proxy_pass_request_body off;
    proxy_set_header Content-Length "";

    proxy_cache auth_cache;
    proxy_cache_key "$http_authorization";  # ключ кэша — сам токен
    proxy_cache_valid 200 30s;             # кэшировать успешную проверку на 30 секунд
    proxy_cache_valid 401 5s;              # кэшировать отказ ненадолго
    proxy_ignore_headers Cache-Control;    # auth-сервис не должен влиять на наш кэш
}
```

> [!warning] Риск кэширования авторизации
> Если токен был отозван (logout, смена пароля), кэш auth-сервиса может ещё 30 секунд считать его валидным. TTL кэша — компромисс между нагрузкой и безопасностью. Для критических операций (смена прав, блокировка аккаунта) TTL должен быть минимальным или кэш отключён для конкретных эндпоинтов.

---

### Полная схема — реальный микросервисный сценарий

```nginx
http {
    upstream auth_service { server auth:8001; keepalive 16; }
    upstream api_service  { server api:8000;  keepalive 32; }

    proxy_cache_path /var/cache/nginx/auth
        levels=1:2 keys_zone=auth_cache:1m max_size=10m use_temp_path=off;

    server {
        listen 443 ssl;
        http2 on;
        server_name api.example.com;

        # Public — без авторизации
        location = /api/auth/login {
            proxy_pass http://auth_service;
        }

        location = /health {
            access_log off;
            return 200 "ok\n";
        }

        # Protected — с проверкой токена
        location /api/ {
            auth_request /auth-check;

            auth_request_set $user_id   $upstream_http_x_user_id;
            auth_request_set $user_role $upstream_http_x_user_role;

            proxy_set_header X-User-Id   $user_id;
            proxy_set_header X-User-Role $user_role;

            error_page 401 = @login_redirect;
            error_page 403 = @forbidden;

            proxy_pass http://api_service;
        }

        location = /auth-check {
            internal;
            proxy_pass http://auth_service/verify;
            proxy_pass_request_body off;
            proxy_set_header Content-Length "";
            proxy_set_header X-Original-URI $request_uri;

            proxy_cache auth_cache;
            proxy_cache_key "$http_authorization";
            proxy_cache_valid 200 30s;
            proxy_ignore_headers Cache-Control;
        }

        location @login_redirect {
            return 302 /login?next=$request_uri;
        }

        location @forbidden {
            return 403 '{"error": "access denied"}';
            add_header Content-Type application/json always;
        }
    }
}
```

---

## Практика

### Задание 1 — поднять минимальную схему auth_request

```python
# auth_service.py — простой auth-сервис
import http.server

class H(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        auth = self.headers.get('Authorization', '')
        if auth == 'Bearer valid-token':
            self.send_response(200)
            self.send_header('X-User-Id', '42')
            self.send_header('X-User-Role', 'admin')
        else:
            self.send_response(401)
        self.end_headers()

http.server.HTTPServer(('', 8001), H).serve_forever()
```

```nginx
location /api/ {
    auth_request /auth-check;
    auth_request_set $user_id $upstream_http_x_user_id;
    proxy_set_header X-User-Id $user_id;
    proxy_pass http://127.0.0.1:9000;
}

location = /auth-check {
    internal;
    proxy_pass http://127.0.0.1:8001/verify;
    proxy_pass_request_body off;
    proxy_set_header Content-Length "";
}
```

```bash
# Без токена — 401
curl -I http://localhost:8080/api/data

# С валидным токеном — 200, и X-User-Id должен дойти до backend
curl -H "Authorization: Bearer valid-token" http://localhost:8080/api/data
```

### Задание 2 — проверить что кэш auth-сервиса работает

```bash
# Посмотреть количество запросов к auth-сервису при нескольких вызовах с одним токеном
# Без кэша: N запросов к /api/ → N запросов к auth-сервису
# С кэшем: N запросов к /api/ → 1 запрос к auth-сервису (пока кэш живой)
for i in {1..5}; do
  curl -s -H "Authorization: Bearer valid-token" http://localhost:8080/api/data
done
# Посмотреть логи auth-сервиса — сколько раз он реально вызвался
```

---

> [!question]- Вопросы для собеса
>
> **Q: Что такое auth_request и как именно он работает?**
> A: Директива `auth_request` заставляет Nginx делать синхронный внутренний подзапрос к указанному location перед обработкой основного запроса. Если подзапрос возвращает 2xx — Nginx продолжает обработку. При 401 или 403 — клиент получает соответствующий код ошибки. Клиент при этом ничего не знает про внутренний подзапрос к auth-сервису.
>
> ---
>
> **Q: Как передать данные из ответа auth-сервиса в backend?**
> A: Через `auth_request_set` — директива сохраняет заголовки из ответа auth-сервиса в Nginx-переменные. Затем эти переменные можно передать в backend через `proxy_set_header`. Например, auth-сервис возвращает `X-User-Id: 42`, Nginx сохраняет его в `$user_id` и добавляет как заголовок к запросу на backend.
>
> ---
>
> **Q: Почему для location /auth-check важна директива internal?**
> A: `internal` запрещает прямые внешние запросы к этому location — только внутренние редиректы от Nginx (в том числе от `auth_request`). Без неё любой клиент мог бы напрямую обратиться к `/auth-check` и получить ответ от auth-сервиса, минуя всю защиту.
>
> ---
>
> **Q: Зачем proxy_pass_request_body off в location auth-check?**
> A: Auth-сервису нужны только заголовки запроса (токен в Authorization) для проверки прав. Тело запроса (например, большой JSON или файл загрузки) передавать на auth-сервис бессмысленно и расточительно — это увеличивало бы нагрузку и latency. `proxy_pass_request_body off` отключает передачу тела, оставляя только заголовки.
>
> ---
>
> **Q: Какой риск несёт кэширование ответов auth-сервиса и как его минимизировать?**
> A: Если токен отозван (logout, смена пароля, блокировка аккаунта), кэш может ещё некоторое время (в пределах TTL) считать его валидным — это окно уязвимости. Минимизация: держать TTL кэша маленьким (5-30 секунд), для критических действий (смена прав, блокировка) отключать кэш через `proxy_cache_bypass` на конкретных эндпоинтах.

---

## Связанные темы

- [[00 Nginx как API Gateway — Индекс]] — оглавление блока
- [[03 Named locations]] — @login_redirect — named location в реальном применении
- [[04 Фазы обработки запроса]] — auth_request на фазе ACCESS
- [[01 proxy_cache механизм и настройка]] — кэш auth-сервиса
- [[02 sub_filter и njs]] — следующий топик
