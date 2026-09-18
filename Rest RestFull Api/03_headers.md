# 03 — HTTP заголовки

## Категории заголовков

| Категория          | Примеры                                           |
| ------------------ | ------------------------------------------------- |
| **Контент**        | Content-Type, Content-Length, Accept              |
| **Кэширование**    | Cache-Control, ETag, Last-Modified, If-None-Match |
| **Аутентификация** | Authorization, WWW-Authenticate                   |
| **CORS**           | Origin, Access-Control-Allow-*                    |
| **Трассировка**    | X-Request-ID, X-Correlation-ID                    |
| **Rate Limiting**  | X-RateLimit-Limit, Retry-After                    |

---

## Content-Type и Accept

### Content-Type — что я отправляю

```http
POST /users
Content-Type: application/json

{ "name": "Vlad" }
```

```http
POST /upload
Content-Type: multipart/form-data; boundary=----boundary123
```

### Accept — что я хочу получить (Content Negotiation)

```http
GET /users/42
Accept: application/json

// Или несколько форматов с приоритетом (q — quality factor)
Accept: application/json;q=1.0, application/xml;q=0.8, */*;q=0.5
```

Сервер выбирает подходящий формат и указывает его в ответе:

```http
→ 200 OK
   Content-Type: application/json
```

Если сервер не может вернуть нужный формат:

```http
→ 406 Not Acceptable
```

> **Content Negotiation** — механизм согласования формата между клиентом и сервером. Редко используется на практике (почти везде JSON), но спрашивают на собесах.

---

## Кэширование

### Cache-Control

Главный заголовок управления кэшем. Может быть в запросе и в ответе.

#### В ответе (сервер → клиент)

```http
// Кэшировать на 1 час, публично (CDN тоже кэширует)
Cache-Control: max-age=3600, public

// Кэшировать на 1 час, только в браузере (не в CDN)
Cache-Control: max-age=3600, private

// Не кэшировать вообще
Cache-Control: no-store

// Кэшировать, но всегда проверять актуальность (revalidate)
Cache-Control: no-cache

// Кэшировать, но при устаревании сначала проверить сервер
Cache-Control: max-age=3600, must-revalidate
```

#### Разница no-store vs no-cache

```
no-store → вообще не сохранять в кэш
no-cache → сохранить, но перед использованием проверить у сервера (через ETag/Last-Modified)
```

---

### ETag и условные запросы

**ETag (Entity Tag)** — хэш или версия ресурса. Используется для:
- Кэш-валидации (избежать лишней передачи данных)
- Optimistic locking (избежать конфликтов при обновлении)

#### Сценарий 1: кэш-валидация

```http
// 1. Первый запрос — сервер отдаёт ETag
GET /users/42
→ 200 OK
   ETag: "abc123"
   Cache-Control: max-age=3600
   { "id": 42, "name": "Vlad" }

// 2. Повторный запрос — клиент отправляет ETag
GET /users/42
If-None-Match: "abc123"

// 3а. Ресурс не изменился — сервер отвечает без тела
→ 304 Not Modified
   ETag: "abc123"

// 3б. Ресурс изменился — сервер отдаёт новую версию
→ 200 OK
   ETag: "xyz789"
   { "id": 42, "name": "Vladimir" }
```

#### Сценарий 2: optimistic locking

```http
// 1. Получаем ресурс с ETag
GET /users/42
→ ETag: "abc123"

// 2. Обновляем только если версия совпадает
PUT /users/42
If-Match: "abc123"
{ "name": "Vladimir" }

// Успех
→ 200 OK
   ETag: "xyz789"

// Конфликт — кто-то уже изменил ресурс
→ 412 Precondition Failed
```

---

### Last-Modified и If-Modified-Since

Альтернатива ETag на основе времени (менее точная):

```http
GET /articles/1
→ 200 OK
   Last-Modified: Tue, 15 Apr 2025 10:00:00 GMT

// Повторный запрос
GET /articles/1
If-Modified-Since: Tue, 15 Apr 2025 10:00:00 GMT

→ 304 Not Modified  // если не изменилась
→ 200 OK            // если изменилась
```

> Используй ETag, если точность важна. Last-Modified — если ETag слишком дорог по вычислениям.

---

## Authorization

### Схемы аутентификации

```http
// Bearer Token (JWT, OAuth2)
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...

// Basic Auth (логин:пароль в base64) — только HTTPS!
Authorization: Basic dmxhZDpwYXNzd29yZA==

// API Key (нестандартный заголовок)
X-API-Key: sk-abc123

// Digest (устаревшее)
Authorization: Digest username="Vlad", ...
```

### WWW-Authenticate — ответ сервера при 401

```http
→ 401 Unauthorized
   WWW-Authenticate: Bearer realm="api", error="invalid_token"
```

Подробнее про схемы → [[05_security]]

---

## Заголовки трассировки

Позволяют отследить запрос через несколько сервисов (микросервисная архитектура):

```http
// Клиент генерирует или сервер назначает
X-Request-ID: 550e8400-e29b-41d4-a716-446655440000
X-Correlation-ID: 7f3b2c1a-9d4e-4b5f-8a6d-1c2e3f4a5b6c
X-Trace-ID: abc123

// Ответ сервера включает тот же ID для логов
→ 200 OK
   X-Request-ID: 550e8400-e29b-41d4-a716-446655440000
```

> Стандарт W3C — **Traceparent**: `traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01`  
> Используется в OpenTelemetry.

---

## Rate Limiting заголовки

```http
→ 200 OK
   X-RateLimit-Limit: 1000        // лимит запросов
   X-RateLimit-Remaining: 42      // осталось запросов
   X-RateLimit-Reset: 1713520800  // когда сбросится (Unix timestamp)

// При превышении лимита
→ 429 Too Many Requests
   Retry-After: 30                // подожди 30 секунд
```

---

## Idempotency-Key

Кастомный заголовок для идемпотентных POST-запросов:

```http
POST /payments
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
Content-Type: application/json

{ "amount": 5000, "currency": "RUB" }
```

Подробнее → [[01_http_methods]]

---

## Полезные кастомные заголовки

```http
// Версия API через заголовок (вместо URL)
Accept: application/vnd.myapi.v2+json

// Указание формата ответа
X-Response-Format: minimal

// Deprecation warning
Deprecation: true
Sunset: Sat, 31 Dec 2025 23:59:59 GMT
Link: <https://api.example.com/v2/users>; rel="successor-version"
```

---

## Шпаргалка: заголовок → назначение

| Заголовок | Направление | Назначение |
|---|---|---|
| `Content-Type` | Запрос / Ответ | Тип тела |
| `Accept` | Запрос | Желаемый тип ответа |
| `Authorization` | Запрос | Токен / credentials |
| `Cache-Control` | Ответ | Правила кэширования |
| `ETag` | Ответ | Версия ресурса |
| `If-None-Match` | Запрос | Условный GET (кэш) |
| `If-Match` | Запрос | Условный PUT/DELETE (optimistic lock) |
| `Last-Modified` | Ответ | Время последнего изменения |
| `If-Modified-Since` | Запрос | Условный GET (по времени) |
| `Location` | Ответ | URI созданного ресурса (201) |
| `Retry-After` | Ответ | Когда повторить запрос (429, 503) |
| `X-Request-ID` | Оба | Трассировка запроса |
| `X-RateLimit-*` | Ответ | Статус rate limiting |

---

## Связанные заметки

- [[01_http_methods]] — Idempotency-Key, HEAD
- [[02_status_codes]] — 304, 406, 412, 429
- [[04_design]] — версионирование через заголовки
- [[05_security]] — Authorization, CORS заголовки

---

## Вопросы для самопроверки

- [ ] Чем ETag отличается от Last-Modified?
- [ ] Что такое optimistic locking через If-Match?
- [ ] Чем no-cache отличается от no-store?
- [ ] Что такое Content Negotiation?
- [ ] Зачем нужен X-Request-ID?
- [ ] Как работает кэш-валидация через ETag (шаги)?
