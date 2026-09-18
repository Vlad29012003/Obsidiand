# 04 — Проектирование REST API

## Нейминг ресурсов

### Основные правила

```
✅ Существительные, не глаголы
✅ Множественное число для коллекций
✅ Строчные буквы
✅ Дефис вместо underscore (kebab-case)
✅ Иерархия отражает отношения
```

```http
// ✅ Хорошо
GET  /users
GET  /users/42
GET  /users/42/orders
GET  /users/42/orders/7

// ❌ Плохо — глаголы в URI
GET  /getUsers
POST /createUser
POST /deleteUser/42

// ❌ Плохо — camelCase или snake_case в URI
GET  /userOrders
GET  /user_orders

// ✅ Хорошо — kebab-case
GET  /user-orders
GET  /blog-posts/42/related-articles
```

### Вложенность — когда ограничивать

Глубокая вложенность усложняет API:

```http
// ❌ Слишком глубоко
GET /companies/1/departments/5/teams/3/members/42/tasks

// ✅ Лучше — плоская структура с фильтрацией
GET /tasks?memberId=42&teamId=3

// ✅ Или максимум 2 уровня вложенности
GET /teams/3/members
GET /members/42/tasks
```

> Правило: вложенность ≤ 2 уровней. Глубже — переходи на query params.

---

## Версионирование API

### Способ 1: URL (самый распространённый)

```http
GET /api/v1/users
GET /api/v2/users
```

**Плюсы:** очевидно, легко тестировать в браузере, хорошо кэшируется  
**Минусы:** нарушает принцип REST (URI должен идентифицировать ресурс, не версию)

### Способ 2: Заголовок Accept (REST-pure)

```http
GET /users
Accept: application/vnd.myapi.v2+json
```

**Плюсы:** URI остаётся чистым, соответствует REST  
**Минусы:** сложнее тестировать, хуже кэшируется

### Способ 3: Кастомный заголовок

```http
GET /users
API-Version: 2
```

**Плюсы:** URI чистый, явно  
**Минусы:** нестандартный, не кэшируется CDN

### Способ 4: Query parameter (не рекомендуется)

```http
GET /users?version=2
```

**Минусы:** засоряет query string, плохо кэшируется

### Что выбрать

| Ситуация        | Рекомендация                 |
| --------------- | ---------------------------- |
| Публичное API   | URL-версионирование (`/v1/`) |
| Внутреннее API  | Заголовок или URL            |
| Нужно REST-pure | Accept header                |

> **На практике:** URL-версионирование выигрывает из-за простоты. Используют GitHub, Stripe, Twilio.

### Deprecation — как правильно устаревать версию

```http
// Заголовки предупреждения в ответе
Deprecation: true
Sunset: Sat, 31 Dec 2025 23:59:59 GMT
Link: <https://api.example.com/v2/users>; rel="successor-version"
```

---

## Пагинация

### Способ 1: Offset/Limit (Page-based)

```http
GET /users?page=2&limit=20
GET /users?offset=40&limit=20
```

```json
{
  "data": [...],
  "pagination": {
    "page": 2,
    "limit": 20,
    "total": 243,
    "totalPages": 13
  }
}
```

**Плюсы:** интуитивно, легко перейти на любую страницу  
**Минусы:** при вставке новых записей элементы могут дублироваться или пропускаться

### Способ 2: Cursor-based (рекомендуется для больших данных)

```http
// Первый запрос
GET /users?limit=20

// Следующая страница — cursor из предыдущего ответа
GET /users?cursor=eyJpZCI6NDJ9&limit=20
```

```json
{
  "data": [...],
  "pagination": {
    "nextCursor": "eyJpZCI6NjJ9",
    "prevCursor": "eyJpZCI6MjJ9",
    "hasMore": true
  }
}
```

**Плюсы:** стабильно при изменении данных, эффективно для БД  
**Минусы:** нельзя перепрыгнуть на произвольную страницу

### Способ 3: Keyset (похож на cursor, но явный ключ)

```http
GET /users?after_id=42&limit=20
GET /users?created_after=2025-01-01T00:00:00Z&limit=20
```

### Когда что выбрать

| Сценарий                       | Пагинация    |
| ------------------------------ | ------------ |
| Простой CRUD, небольшие данные | Offset/Limit |
| Лента, чат, большие таблицы    | Cursor-based |
| Экспорт данных                 | Keyset       |

---

## Фильтрация

```http
// Простые фильтры
GET /users?age=25&city=Moscow&role=admin

// Операторы сравнения (нет стандарта, но распространённые конвенции)
GET /products?price[gte]=100&price[lte]=500
GET /products?price_gte=100&price_lte=500

// Множественные значения
GET /users?role=admin&role=moderator
GET /users?role=admin,moderator

// Полнотекстовый поиск
GET /articles?q=rest+api

// Фильтр по дате
GET /orders?created_after=2025-01-01&created_before=2025-04-01
```

---

## Сортировка

```http
// Один критерий
GET /users?sort=created_at          // ASC
GET /users?sort=-created_at         // DESC (минус = desc)

// Несколько критериев
GET /users?sort=-created_at,name    // сначала по дате DESC, потом по имени ASC

// Альтернативный синтаксис
GET /users?sort_by=created_at&order=desc
```

---

## Выборка полей (Sparse Fieldsets)

Уменьшает размер ответа — клиент запрашивает только нужные поля:

```http
GET /users?fields=id,name,email

→ {
    "id": 42,
    "name": "Vlad",
    "email": "vlad@example.com"
    // avatar, bio, settings и т.д. — не возвращаются
  }
```

> Активно используется в JSON:API и GraphQL. В REST — по необходимости.

---

## Связанные ресурсы (Include / Expand)

Избегает N+1 запросов — клиент запрашивает связанные данные сразу:

```http
// Без expand — нужно делать отдельный запрос за автором
GET /articles/1
→ { "id": 1, "title": "REST Guide", "authorId": 42 }

// С expand — автор вложен в ответ
GET /articles/1?include=author
→ {
    "id": 1,
    "title": "REST Guide",
    "author": {
      "id": 42,
      "name": "Vlad"
    }
  }

// Несколько связей
GET /orders/7?include=user,items,items.product
```

---

## Bulk операции

Когда нужно создать/обновить/удалить несколько ресурсов за один запрос:

```http
// Bulk create
POST /users/bulk
[
  { "name": "Vlad", "email": "vlad@example.com" },
  { "name": "Ivan", "email": "ivan@example.com" }
]
→ 207 Multi-Status
[
  { "status": 201, "id": 42 },
  { "status": 409, "error": "email_exists" }
]

// Bulk update
PATCH /orders/bulk
[
  { "id": 1, "status": "shipped" },
  { "id": 2, "status": "shipped" }
]
```

> **207 Multi-Status** — статус для bulk операций, где часть могла завершиться успешно, а часть — с ошибкой.

---

## Асинхронные операции

Когда операция долгая — не держи клиента в ожидании:

```http
// 1. Запрос на долгую операцию
POST /reports/generate
{ "type": "monthly", "month": "2025-03" }

→ 202 Accepted
   Location: /jobs/abc123
   { "jobId": "abc123", "status": "pending" }

// 2. Клиент периодически проверяет статус (polling)
GET /jobs/abc123
→ { "jobId": "abc123", "status": "processing", "progress": 45 }

// 3. Готово
GET /jobs/abc123
→ { "jobId": "abc123", "status": "completed", "resultUrl": "/reports/march-2025" }
```

> Альтернатива polling — **Webhooks**: сервер сам уведомит клиента когда готово.

---

## Нейминг — быстрая шпаргалка

```http
// Коллекция
GET    /articles          // список
POST   /articles          // создать

// Элемент
GET    /articles/42       // получить
PUT    /articles/42       // заменить
PATCH  /articles/42       // обновить
DELETE /articles/42       // удалить

// Вложенный ресурс
GET    /articles/42/comments
POST   /articles/42/comments

// Действие (когда нет подходящего HTTP-метода)
POST   /articles/42/publish
POST   /orders/7/cancel
POST   /users/42/block

// Поиск
GET    /articles?q=rest&sort=-created_at&page=1&limit=10
```

---

## Связанные заметки

- [[00_overview]] — принципы REST, Uniform Interface
- [[01_http_methods]] — методы для CRUD
- [[03_headers]] — версионирование через заголовки, Deprecation
- [[REST vs GraphQL vs gRPC vs RPC]] — когда REST недостаточно (GraphQL)

---

## Вопросы для самопроверки

- [ ] Почему вложенность URI стоит ограничивать двумя уровнями?
- [ ] Чем cursor-based пагинация лучше offset/limit?
- [ ] Какие есть способы версионирования API и когда что выбрать?
- [ ] Что такое sparse fieldsets и зачем они нужны?
- [ ] Как обрабатывать долгие операции (async pattern)?
- [ ] Когда использовать 207 Multi-Status?
