# 1. Главная идея

> **Request-Response lifecycle в FastAPI — это последовательность стадий, через которые проходит HTTP-запрос: от ASGI-сервера и middleware до роутинга, dependency injection, валидации, вызова endpoint, сериализации ответа и финального cleanup ресурсов.**


FastAPI работает поверх **Starlette** и использует:

- **ASGI protocol**
- **Starlette routing + middleware**
- **dependency injection system**
- **Pydantic validation / serialization**

Если API “ведёт себя странно”, проблема часто находится **не в endpoint**, а на одной из стадий lifecycle:

- middleware
- dependency resolution
- body parsing
- validation
- exception handlers
- response serialization
- cleanup `yield` dependencies



# 2. Упрощённая схема (high-level)

1. Запрос приходит в **Uvicorn** (ASGI server)
2. Uvicorn передаёт `scope`, `receive`, `send` в **FastAPI ASGI app**
3. Запрос проходит через **middleware chain**
4. **Router** ищет подходящий маршрут
5. FastAPI строит и выполняет **dependency graph**
6. Парсятся и валидируются:
    - path params
    - query params
    - headers
    - cookies
    - request body
7. Вызывается **endpoint**
8. Результат преобразуется в **response**
9. Выполняется:
    - response serialization
    - `response_model` validation/filtering (если задан)
10. Response проходит обратно через **middleware**
11. Ответ отправляется клиенту через **ASGI send**
12. Выполняется cleanup:

- `yield` dependencies (`finally`)
- background tasks (после отправки response)


# 3. Реальный lifecycle по шагам

---

## 1. Request приходит в ASGI server (Uvicorn)

Uvicorn:

- принимает TCP connection
- парсит HTTP
- создаёт ASGI `scope`
- передаёт управление приложению

### ASGI-примитивы:

- `scope` → метаданные запроса (method, path, headers, type)
- `receive` → получение body/events
- `send` → отправка response/events

👉 **FastAPI — это ASGI app**, а не “сам сервер”.


## 2. Запрос проходит через middleware chain

Перед тем как попасть в endpoint, запрос проходит через middleware.

### Middleware может:

- логировать запросы
- мерить latency
- добавлять request ID
- проверять auth/token
- модифицировать request/response
- ловить исключения (частично, в зависимости от порядка)

### Примеры:

- CORS middleware
- GZip middleware
- TrustedHost middleware
- custom logging middleware

👉 **Middle+ insight:**  
**Порядок middleware важен.**  
Request идёт **сверху вниз**, response возвращается **снизу вверх**.


## 3. Router матчится по path + method

FastAPI / Starlette:

- ищет маршрут по `path`
- проверяет HTTP method (`GET`, `POST`, ...)
- выбирает нужный endpoint

Если маршрут не найден:

- `404 Not Found`

Если путь есть, но метод не подходит:

- `405 Method Not Allowed`


## 4. Строится dependency graph

Перед вызовом endpoint FastAPI:

- анализирует `Depends(...)`
- строит **dependency graph**
- понимает порядок выполнения зависимостей
- разрешает вложенные зависимости

### Пример:

- endpoint зависит от `get_current_user`
- `get_current_user` зависит от `get_db`
- `get_db` может зависеть от config/provider

👉 Это **не просто “вызвать функции”**, а **мини-DI container на один request**.

### Важно:

- зависимости могут быть:
    - sync (`def`)
    - async (`async def`)
    - generator (`yield`)
- sync зависимости могут выполняться через threadpool


## 5. Парсинг и валидация входных данных

FastAPI собирает данные из разных источников:

- **Path params**
- **Query params**
- **Headers**
- **Cookies**
- **Form / Files**
- **JSON body**

### Что происходит:

- body читается из ASGI `receive`
- JSON парсится
- данные приводятся к типам Python
- Pydantic валидирует схемы

### Если валидация не прошла:

- FastAPI возвращает **422 Unprocessable Entity**

**422 — это не “ошибка endpoint”, а ошибка стадии input validation до вызова endpoint.**



# 6. Выполняются dependencies

После построения dependency graph FastAPI:

- вызывает зависимости в правильном порядке
- кэширует их **в рамках одного request** (если нужно)
- передаёт результат дальше

### Важно:

По умолчанию dependency может быть вызвана **один раз на request**, даже если используется несколько раз в одной цепочке.

👉 Это важный нюанс для:

- DB session
- auth context
- config objects

---

# 7. Вызывается endpoint

Теперь FastAPI вызывает сам endpoint.

### Если endpoint:

- `async def` → выполняется в **event loop**
- `def` → обычно выполняется через **threadpool**

### Здесь происходит:

- бизнес-логика
- запросы к БД
- вызовы внешних API
- доменные операции

👉 **Критично:**  
Если внутри `async def` используется blocking код (`requests`, `time.sleep`, sync DB driver) — это может **заблокировать event loop**.


# 8. Обработка исключений (exception handling)

Во время dependencies или endpoint могут возникнуть исключения.

### FastAPI / Starlette обрабатывают:

- `HTTPException`
- `RequestValidationError`
- кастомные exception handlers
- unhandled exceptions → обычно `500 Internal Server Error`

### Где может быть перехват:

- custom middleware
- `@app.exception_handler(...)`
- встроенные handlers

👉 **Middle+ insight:**  
Исключение может произойти **до endpoint**, например:

- в dependency
- при body parsing
- при validation


# 9. Формирование response

Endpoint может вернуть:

- `dict`
- `list`
- Pydantic model
- `Response`
- `JSONResponse`
- `StreamingResponse`
- `FileResponse`
- `RedirectResponse`

### Что делает FastAPI:

Если ты не вернул готовый `Response`, FastAPI:

- преобразует результат
- сериализует данные
- подбирает response class (обычно JSON)


# 10. `response_model` validation / filtering

Если у маршрута задан:

```python
@app.get("/users/{id}", response_model=UserOut)
```

то FastAPI:

- валидирует выходные данные
- фильтрует лишние поля
- приводит типы
- сериализует в ожидаемую схему

👉 **Очень важный middle-момент:**  
`response_model` — это **не только документация**, это ещё и:

- **output validation**
- **shape control**
- **security filter** (например, чтобы не утёк `password_hash`)


# 11. Response проходит обратно через middleware

После того как response создан:

- он возвращается назад по цепочке middleware
- middleware может:
    - добавить headers
    - логировать статус-код
    - замерить duration
    - сжать ответ
    - изменить response

👉 Поэтому middleware работает **в обе стороны**:

- request path → вниз
- response path → вверх


# 12. Ответ отправляется клиенту

Uvicorn через ASGI `send`:

- отправляет status code
- headers
- body (возможно чанками)
- завершает HTTP response

Для streaming responses:

- body может отправляться **частями**


# 13. Cleanup `yield` dependencies

После завершения обработки запроса FastAPI закрывает generator-dependencies:

```python
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

### Что важно:

- код **после `yield`** выполняется как cleanup
- это похоже на request-scoped teardown
- обычно здесь закрывают:
    - DB session
    - network clients
    - transactional contexts

👉 **Middle+ insight:**  
Если cleanup не происходит корректно — получишь:

- connection leaks
- session leaks
- exhausted DB pool


# 14. BackgroundTasks выполняются после отправки response

Если используется `BackgroundTasks`, то задачи:

- планируются во время endpoint
- запускаются **после того, как response уже отправлен клиенту**

### Важно:

`BackgroundTasks` — это **не полноценная очередь задач**.

Они:

- выполняются в рамках процесса приложения
- не переживают restart/crash
- не подходят для критичных или долгих job

👉 Для серьёзных задач:

- Celery
- Dramatiq
- RQ
- отдельный worker service



# 15. Что НЕ входит в request lifecycle напрямую

Важно не путать:

## Lifespan (`startup` / `shutdown`)

Это **не шаг каждого request**.

Это lifecycle **приложения**, а не конкретного запроса.

### Используется для:

- инициализации DB pool
- Redis clients
- `httpx.AsyncClient`
- загрузки моделей
- освобождения shared ресурсов при shutdown

👉 Очень частая ошибка в голове:  
**request lifecycle ≠ application lifecycle**


# 17. Короткая схема для запоминания

> **Uvicorn → Middleware → Router → Dependencies → Input Validation → Endpoint → Response Serialization → Response Middleware → Send → Cleanup (`yield`) → BackgroundTasks**