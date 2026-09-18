# 05 — Безопасность REST API

## Аутентификация vs Авторизация

```
Аутентификация → "Кто ты?" → проверка личности
Авторизация    → "Что тебе можно?" → проверка прав
```

---

## Схемы аутентификации

### 1. API Key

```http
// В заголовке (предпочтительно)
GET /users
X-API-Key: sk-abc123xyz

// В query param (не рекомендуется — попадает в логи)
GET /users?api_key=sk-abc123xyz
```

**Плюсы:** просто, подходит для server-to-server  
**Минусы:** нет срока истечения, нет стандарта отзыва, сложно ротировать

---

### 2. Basic Auth

```http
// login:password в base64
Authorization: Basic dmxhZDpwYXNzd29yZA==
```

**Только через HTTPS!** Base64 — не шифрование, легко декодируется.  
Используется для простых внутренних инструментов, не для продакшена.

---

### 3. Bearer Token (JWT)

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

#### Структура JWT

```
Header.Payload.Signature

eyJhbGciOiJIUzI1NiJ9        // {"alg":"HS256","typ":"JWT"}
.eyJzdWIiOiI0MiIsInJvbGUiOiJhZG1pbiIsImV4cCI6MTcxMzUyMDgwMH0=  // payload
.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c  // HMAC подпись
```

#### Payload (claims)

```json
{
  "sub": "42",           // subject — ID пользователя
  "role": "admin",
  "exp": 1713520800,     // expiration — Unix timestamp
  "iat": 1713517200,     // issued at
  "jti": "uuid-abc"      // JWT ID — для отзыва токена
}
```

**Плюсы:** stateless, самодостаточен, легко масштабировать  
**Минусы:** нельзя отозвать до истечения (без blocklist), растёт при большом payload

#### Access + Refresh Token паттерн

```
Access Token  → короткоживущий (15 мин), используется в каждом запросе
Refresh Token → долгоживущий (30 дней), хранится безопасно, только для обновления
```

```http
// Токен истёк
GET /users
Authorization: Bearer <expired-token>
→ 401 Unauthorized
   { "error": "token_expired" }

// Клиент обновляет токен
POST /auth/refresh
{ "refreshToken": "rt-xyz..." }
→ 200 OK
   { "accessToken": "new-jwt...", "expiresIn": 900 }
```

---

### 4. OAuth 2.0

Стандарт делегированной авторизации. Позволяет приложению получить доступ к ресурсам пользователя без его пароля.

#### Основные flows

| Flow                          | Когда использовать                          |
| ----------------------------- | ------------------------------------------- |
| **Authorization Code**        | Web-приложения с backend (самый безопасный) |
| **Authorization Code + PKCE** | SPA и мобильные приложения                  |
| **Client Credentials**        | Server-to-server, без пользователя          |
| **Device Code**               | TV, CLI, устройства без браузера            |

#### Authorization Code Flow (упрощённо)

```
1. Клиент → редирект на сервер авторизации (Google, GitHub)
2. Пользователь логинится и даёт согласие
3. Сервер авторизации → возвращает code клиенту
4. Клиент обменивает code на access_token (server-side)
5. Клиент использует access_token для запросов к API
```

```http
// Шаг 4 — обмен кода на токен
POST /oauth/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=abc123
&redirect_uri=https://myapp.com/callback
&client_id=my-client
&client_secret=my-secret

→ {
    "access_token": "eyJ...",
    "token_type": "Bearer",
    "expires_in": 3600,
    "refresh_token": "rt-xyz"
  }
```

---

## CORS

**Cross-Origin Resource Sharing** — механизм браузера, который ограничивает запросы к другому origin.

```
Origin = scheme + host + port
https://myapp.com ≠ https://api.myapp.com  // разные subdomain
https://myapp.com ≠ http://myapp.com       // разный scheme
```

### Simple Request vs Preflight

#### Simple Request (GET, POST с простыми заголовками)

```
Browser → GET https://api.example.com/users
           Origin: https://myapp.com

Server  → 200 OK
           Access-Control-Allow-Origin: https://myapp.com
```

#### Preflight (DELETE, PATCH, кастомные заголовки)

```http
// 1. Браузер автоматически отправляет OPTIONS
OPTIONS /users/42
Origin: https://myapp.com
Access-Control-Request-Method: DELETE
Access-Control-Request-Headers: Authorization

// 2. Сервер отвечает — разрешено ли
→ 204 No Content
   Access-Control-Allow-Origin: https://myapp.com
   Access-Control-Allow-Methods: GET, POST, PUT, PATCH, DELETE
   Access-Control-Allow-Headers: Authorization, Content-Type
   Access-Control-Max-Age: 86400   // кэшировать preflight 24 часа

// 3. Браузер выполняет основной запрос
DELETE /users/42
Authorization: Bearer ...
```

### CORS заголовки

```http
// Разрешить конкретный origin
Access-Control-Allow-Origin: https://myapp.com

// Разрешить всем (только для публичных API без credentials)
Access-Control-Allow-Origin: *

// Разрешить cookies/credentials
Access-Control-Allow-Credentials: true
// При credentials нельзя использовать *, нужен конкретный origin

// Какие заголовки клиент может читать из ответа
Access-Control-Expose-Headers: X-Request-ID, X-RateLimit-Remaining
```

> CORS — это защита браузера, не сервера. Postman и curl CORS не применяют.

---

## Rate Limiting

Защита от злоупотреблений и DDoS.

### Алгоритмы

| Алгоритм | Суть | Плюсы / Минусы |
|---|---|---|
| **Fixed Window** | N запросов за период | Прост, но уязвим к burst на границе окна |
| **Sliding Window** | N запросов за скользящий период | Точнее, сложнее |
| **Token Bucket** | Токены накапливаются, каждый запрос тратит токен | Допускает burst, сглаживает нагрузку |
| **Leaky Bucket** | Запросы обрабатываются с постоянной скоростью | Стабильная нагрузка, очередь |

### Стратегии

```
По IP         → защита от анонимных атак
По API Key    → защита от злоупотреблений конкретного клиента
По User ID    → справедливое распределение для авторизованных
По endpoint   → /login строже, чем /articles
```

### Ответ при превышении

```http
→ 429 Too Many Requests
   Retry-After: 30
   X-RateLimit-Limit: 1000
   X-RateLimit-Remaining: 0
   X-RateLimit-Reset: 1713520800

{
  "error": "rate_limit_exceeded",
  "message": "Too many requests. Try again in 30 seconds."
}
```

---

## Защита от типичных атак

### Injection

```
// Всегда валидируй и санитизируй входные данные
// Используй параметризованные запросы (не конкатенацию строк в SQL)
```

### Mass Assignment

```http
// ❌ Опасно — клиент может передать role: "admin"
POST /users
{ "name": "Vlad", "email": "v@v.com", "role": "admin", "isVerified": true }

// ✅ Whitelist — принимай только разрешённые поля
allowedFields = ["name", "email", "password"]
```

### Sensitive Data в ответах

```json
// ❌ Никогда не возвращать
{
  "id": 42,
  "passwordHash": "$2b$10$...",
  "creditCard": "4111111111111111",
  "ssn": "123-45-6789"
}

// ✅ Только нужное
{
  "id": 42,
  "name": "Vlad",
  "email": "vlad@example.com"
}
```

### HTTPS

- Всегда HTTPS в продакшене
- Redirect HTTP → HTTPS
- HSTS заголовок:

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

---

## Чеклист безопасности API

- [ ] HTTPS везде
- [ ] Токены с коротким TTL + refresh
- [ ] Rate limiting на все endpoints (строже на /auth/*)
- [ ] Валидация всех входных данных
- [ ] Whitelist полей (защита от mass assignment)
- [ ] Не возвращать чувствительные данные в ответах
- [ ] CORS настроен корректно (не `*` при credentials)
- [ ] Логировать с X-Request-ID, не логировать токены/пароли
- [ ] 401 vs 403 используются корректно

---

## Связанные заметки

- [[02_status_codes]] — 401, 403, 429
- [[03_headers]] — Authorization, WWW-Authenticate, CORS заголовки
- [[07_interview]] — вопросы про безопасность

---

## Вопросы для самопроверки

- [ ] Чем аутентификация отличается от авторизации?
- [ ] Что такое PKCE и зачем он нужен для SPA?
- [ ] Почему нельзя использовать `*` с `Allow-Credentials: true`?
- [ ] Чем Token Bucket отличается от Fixed Window?
- [ ] Что такое preflight запрос и когда он происходит?
- [ ] Как правильно хранить refresh token на клиенте?
