# Middleware

Middleware используют для **cross-cutting concerns** — логики, которая должна применяться **ко многим или всем запросам**:

- logging
- correlation-id / request-id
- request timing
- общие headers
- metrics / tracing
- auth pre-processing (иногда)
- audit / access logging

> 📌 Middleware — это код, который выполняется **до и после обработки запроса**.  
> Он “оборачивает” весь request/response pipeline.


# **Что такое Middleware**

Middleware — это слой между:

- входящим HTTP-запросом
- роутером / endpoint
- исходящим HTTP-ответом

То есть:

```
Client
  ↓
Middleware (before)
  ↓
Routing / Dependencies / Endpoint
  ↓
Middleware (after)
  ↓
Response
```


# **Зачем нужен Middleware**

Middleware хорош, когда нужно:

- выполнить **одну и ту же логику для всех запросов**
- не дублировать код по endpoint'ам
- добавить общую инфраструктурную обвязку


# **Как работает Middleware в FastAPI**

В FastAPI middleware чаще всего пишут через декоратор:

```python
from fastapi import FastAPI, Request

app = FastAPI()

@app.middleware("http")
async def example_middleware(request: Request, call_next):
    # код до endpoint
    response = await call_next(request)
    # код после endpoint
    return response
```

# **Порядок выполнения**

Если есть несколько middleware:

```python
@app.middleware("http")
async def mw1(request: Request, call_next):
    print("mw1 before")
    response = await call_next(request)
    print("mw1 after")
    return response

@app.middleware("http")
async def mw2(request: Request, call_next):
    print("mw2 before")
    response = await call_next(request)
    print("mw2 after")
    return response
```
Порядок будет такой:

```
mw2 before
mw1 before
endpoint
mw1 after
mw2 after
```
> 📌 Middleware работают как **вложенные обёртки**.

# **Request lifecycle с Middleware**

Важно понимать полный порядок:

```
Middleware (before)
  ↓
Dependencies
  ↓
Endpoint
  ↓
Dependencies cleanup (если есть yield)
  ↓
Middleware (after)
  ↓
Response отправляется клиенту
```
> 📌 Упрощённо: middleware оборачивает почти весь HTTP pipeline.

⚠️ Практически важно помнить:

- middleware срабатывает **раньше**, чем `Depends`
- middleware не знает о параметрах endpoint
- middleware — это **глобальный инфраструктурный слой**


# **Middleware vs Depends**

Очень частый вопрос.

## Когда лучше `Middleware`

Используй middleware, если логика:

- нужна **для большинства / всех запросов**
- инфраструктурная
- не зависит от конкретного endpoint signature
- должна работать **до роутинга / вокруг всего pipeline**

### Примеры:

- request-id
- timing
- access logging
- общие headers
- tracing / metrics

---

## Когда лучше `Depends`

Используй `Depends`, если логика:

- нужна **не всем endpoint**
- зависит от контекста конкретного маршрута
- должна вернуть значение в endpoint
- связана с бизнес-правилами / доступом / валидацией

### Примеры:

- `get_current_user`
- `require_admin`
- `get_db`
- tenant resolution для конкретной группы роутов
- проверка permissions

---

## Простое правило

### **Middleware = глобальная инфраструктурная обвязка**

### **Depends = точечная логика для endpoint / route layer**


# **Что такое `request.state`**

`request.state` — это место, куда можно положить данные **на время одного запроса**.

Например:

- `request_id`
- user context (если нужно временно)
- tenant id
- таймеры / trace context
- результаты pre-processing

Пример:

```python
@app.get("/demo")
async def demo(request: Request):
    return {"request_id": request.state.request_id}
```

> 📌 `request.state` живёт только в рамках текущего request lifecycle.


# **Middleware может менять response**

Например, добавить общие headers:

```python
@app.middleware("http")
async def security_headers_middleware(request: Request, call_next):
    response = await call_next(request)

    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["X-Frame-Options"] = "DENY"

    return response
```


# **Middleware может завершить запрос раньше**

То есть **не звать** `call_next(request)`.

Это полезно для:

- maintenance mode
- грубых pre-check
- IP blocklist
- простого rate-limit stub
- reject по headers

```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

app = FastAPI()

@app.middleware("http")
async def block_user_agent(request: Request, call_next):
    if request.headers.get("User-Agent") == "BadBot":
        return JSONResponse(
            status_code=403,
            content={"detail": "Forbidden"},
        )

    return await call_next(request)
```

> 📌 Если не вызвать `call_next`, endpoint вообще не выполнится.


# **Важно: не пихай в middleware всё подряд**

Middleware — мощный, но **не универсальный инструмент**.

# **Что НЕ стоит делать в middleware**

## ❌ Бизнес-логику

Например:

- проверка “может ли пользователь купить товар”
- расчёт скидки
- правила домена

Это место для:

- service layer
- `Depends`
- use case / domain logic

## ❌ Логику, завязанную на конкретный endpoint

Middleware не знает:

- какие параметры у endpoint
- какие dependency нужны
- какая сигнатура у route

Если логика нужна только для некоторых роутов — чаще лучше:

- `Depends`
- `APIRouter(..., dependencies=[...])`
- custom decorator
- custom route class

## ❌ Тяжёлые блокирующие операции

Плохая идея:

- долгие sync вызовы
- тяжёлый CPU
- медленные внешние запросы без нужды

Почему:

- middleware тормозит **все запросы**
- это глобальная точка влияния на latency


# **Middleware vs Exception Handlers**

Если задача — **единый формат ошибок**, часто лучше:

- `@app.exception_handler(...)`

а не middleware.


# **Middleware vs Lifespan**

Тоже частая путаница:

## `lifespan`

Для:

- startup / shutdown
- app-level resources

Примеры:

- DB engine
- Redis client
- `httpx.AsyncClient`

---

## `middleware`

Для:

- логики **на каждый запрос**

Примеры:

- timing
- request-id
- logging
- headers

### Простая формула:

- **Lifespan = один раз при старте/остановке**
- **Middleware = на каждый request**

# **Функциональный middleware vs class-based middleware**

Есть два стиля.

1) Через `@app.middleware("http")` — чаще всего лучший старт

```python
@app.middleware("http")
async def my_middleware(request: Request, call_next):
    response = await call_next(request)
    return response
```

### Плюсы:

- просто
- читаемо
- идеально для большинства задач

## 2) Через `add_middleware(...)` и class-based middleware

Например:

```python
from starlette.middleware.base import BaseHTTPMiddleware
from fastapi import FastAPI, Request

class CustomHeaderMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        response = await call_next(request)
        response.headers["X-App"] = "my-service"
        return response

app = FastAPI()
app.add_middleware(CustomHeaderMiddleware)
```

### Когда это полезно:

- хочешь отдельный переиспользуемый класс
- middleware конфигурируется параметрами
- нужен более модульный infra-layer

# **⚠️ Важный нюанс про `BaseHTTPMiddleware`**

`BaseHTTPMiddleware` удобен, но у него historically были нюансы/оверhead по сравнению с “чистым ASGI middleware”.

Для **обычных задач** он ок.  
Но если:

- высокая нагрузка
- тонкие edge-cases
- сложная streaming-логика

— лучше смотреть на **чистый ASGI middleware**.

> 📌 Для junior/middle заметки достаточно помнить:  
> `@app.middleware("http")` — обычно лучший и самый понятный вариант.



# **Чистый ASGI middleware (advanced)**

Это уже ближе к Starlette / ASGI уровню.

```python
class ASGILogMiddleware:
    def __init__(self, app):
        self.app = app

    async def __call__(self, scope, receive, send):
        if scope["type"] != "http":
            await self.app(scope, receive, send)
            return

        await self.app(scope, receive, send)
```

### Это нужно, когда:

- хочешь максимальный контроль
- работаешь не только с HTTP
- важна производительность
- нужен более низкий уровень интеграции

> 📌 Для начала можно знать, что **FastAPI middleware = надстройка над ASGI middleware**.


# **Практический паттерн: request context**

Очень полезный production-паттерн:

1. middleware создаёт `request_id`
2. кладёт его в `request.state`
3. логгер / dependencies / handlers используют его дальше

```python
@app.middleware("http")
async def request_context_middleware(request: Request, call_next):
    request.state.request_id = request.headers.get("X-Request-ID", "generated-id")
    return await call_next(request)
```
Потом:

```python
@app.get("/users")
async def get_users(request: Request):
    return {"request_id": request.state.request_id}
```

# **Антипаттерн: тянуть `Request` глубоко в service/domain**

## ❌ Плохо

```python
class UserService:
    async def list_users(self, request: Request):
        request_id = request.state.request_id
        ...
```

### Почему плохо:

- service начинает зависеть от FastAPI/Starlette
- нарушается граница слоёв
- сложнее тестировать
- “заражаешь” бизнес-слой web-фреймворком

---

# **Когда middleware — идеальный выбор**

## Отлично подходит для:

- request/response logging
- request timing
- correlation-id / trace-id
- common response headers
- observability hooks
- simple auth pre-processing
- maintenance mode
- audit trail
- metrics integration

# **Когда middleware — плохой выбор**

## Не лучший вариант для:

- бизнес-логики
- логики только для 1–2 endpoint
- проверки, которая должна вернуть объект в endpoint
- сложной authorization логики
- DB-зависимых route-specific проверок
- того, что лучше делается через `Depends`


# **Собесный вопрос: “Middleware или Depends?”**

### Хороший ответ:

> Если логика инфраструктурная и нужна глобально — беру middleware.  
> Если логика route-specific, должна участвовать в DI или возвращать данные в endpoint — беру `Depends`.  
> Middleware хорош для request/response pipeline, а `Depends` — для route layer и dependency graph.
