# Lifespan, startup, shutdown

Теги: #fastapi #lifespan #lvl/junior

# Lifespan, startup, shutdown

Теги: #fastapi #lifespan #startup #shutdown #lvl/junior

---

## ⚙️ Что такое Lifespan в FastAPI

**Lifespan** — это механизм FastAPI/Starlette для управления **жизненным циклом приложения**.

Через `lifespan` создают и закрывают **app-level ресурсы**, которые должны жить **всё время работы приложения**, а не один HTTP-запрос.

Примеры:
- DB engine
- Redis client
- `httpx.AsyncClient`
- кэши
- connection pools
- модели ML / heavy shared objects
- producer/consumer clients (если архитектурно уместно)

---

## 🧠 Главная идея

> **`Depends` = request-level lifecycle**  
> **`lifespan` = application-level lifecycle**

То есть:

- `Depends` создаёт/закрывает ресурс **на каждый запрос**
- `lifespan` создаёт ресурс **один раз при старте приложения**
- и закрывает его **один раз при остановке приложения**

💥 Это одна из самых важных ментальных моделей в FastAPI.

---

## 🏗 Почему Lifespan — сердце app-level ресурсов

FastAPI строится вокруг идеи:

> ❝ тяжёлые и общие ресурсы не должны создаваться на каждый запрос ❞

Если у тебя есть:
- `AsyncEngine`
- `Redis`
- `httpx.AsyncClient`
- shared cache
- expensive init object

…то создавать их внутри endpoint или `Depends` на каждый запрос — **плохая идея**.

Именно для этого нужен `lifespan`.

---

# ❌ Плохо

```python
from fastapi import FastAPI
import httpx

app = FastAPI()

@app.get("/users")
async def get_users():
    async with httpx.AsyncClient() as client:
        response = await client.get("https://example.com/users")
        return response.json()
```

### Почему плохо:
- `AsyncClient` создаётся **на каждый запрос**
- каждый раз создаётся новый connection pool
- хуже производительность
- лишние TCP/TLS overhead
- плохое переиспользование ресурсов

---

# ✅ Хорошо

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI
import httpx

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.http_client = httpx.AsyncClient()
    try:
        yield
    finally:
        await app.state.http_client.aclose()

app = FastAPI(lifespan=lifespan)

@app.get("/users")
async def get_users():
    response = await app.state.http_client.get("https://example.com/users")
    return response.json()
```

### Что тут важно:
- `httpx.AsyncClient` создаётся **один раз**
- живёт **всё время работы приложения**
- закрывается **при shutdown**
- endpoint не создаёт инфраструктуру сам

---

# 🧩 Что такое `startup` и `shutdown`

Исторически в FastAPI были события:

- `@app.on_event("startup")`
- `@app.on_event("shutdown")`

Пример:

```python
@app.on_event("startup")
async def startup():
    ...

@app.on_event("shutdown")
async def shutdown():
    ...
```

Но сейчас **рекомендуемый подход** — это **`lifespan`**.

### Почему?
Потому что `lifespan`:
- объединяет startup + shutdown в одном месте
- лучше показывает lifecycle ресурса
- ближе к Python context manager mental model
- удобнее для связанных ресурсов

💥 **Современный production-подход: использовать `lifespan`, а не `on_event`.**

---

# 🧠 Что такое `lifespan` технически

`lifespan` — это **async context manager** для всего приложения.

То есть по сути:

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    # startup
    yield
    # shutdown
```

### Ментальная модель:
- код **до `yield`** → выполняется **при старте приложения**
- `yield` → приложение начинает принимать запросы
- код **после `yield`** → выполняется **при остановке приложения**

---

# 📌 Базовый шаблон

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    print("startup: init resources")
    try:
        yield
    finally:
        print("shutdown: cleanup resources")

app = FastAPI(lifespan=lifespan)
```

---

# 🔥 Самая важная мысль

## Lifespan = место для **app-level ресурсов**

Через `lifespan` обычно создают:

- SQLAlchemy `AsyncEngine`
- Redis client / pool
- `httpx.AsyncClient`
- connection pools
- shared caches
- конфигурационные singletons
- дорогостоящие объекты, которые нужно переиспользовать

### Не надо туда класть:
- request-level session
- per-request transaction
- `current_user`
- request-specific data
- то, что должно жить только один запрос

💥 То есть:

- **Engine** → `lifespan`
- **Session** → `Depends(get_db)`

Это супер важное разделение.

---

# 1️⃣ База данных: правильная связка `lifespan + Depends`

## Правильный production mental model

- **Engine** создаётся один раз в `lifespan`
- **Session** создаётся на каждый запрос через `Depends`

---

## Пример

```python
from contextlib import asynccontextmanager
from collections.abc import AsyncGenerator

from fastapi import FastAPI, Request, Depends
from sqlalchemy.ext.asyncio import (
    AsyncSession,
    AsyncEngine,
    create_async_engine,
    async_sessionmaker,
)

@asynccontextmanager
async def lifespan(app: FastAPI):
    engine: AsyncEngine = create_async_engine(
        "postgresql+asyncpg://user:pass@localhost/db",
        pool_pre_ping=True,
    )

    app.state.engine = engine
    app.state.session_maker = async_sessionmaker(
        bind=engine,
        class_=AsyncSession,
        expire_on_commit=False,
    )

    try:
        yield
    finally:
        await engine.dispose()

app = FastAPI(lifespan=lifespan)

async def get_db(request: Request) -> AsyncGenerator[AsyncSession, None]:
    session_maker = request.app.state.session_maker

    async with session_maker() as session:
        yield session

@app.get("/users")
async def get_users(db: AsyncSession = Depends(get_db)):
    ...
```

---

## 🧠 Почему так правильно

### `Engine`
- тяжёлый shared resource
- держит pool соединений
- должен жить долго
- создаётся **один раз**

### `Session`
- request-scoped unit of work
- должна жить **один запрос**
- создаётся через `Depends`

💥 Это **один из самых важных production patterns в FastAPI**.

---

# 2️⃣ Redis: app-level клиент

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI
import redis.asyncio as redis

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.redis = redis.Redis(host="localhost", port=6379, decode_responses=True)

    try:
        yield
    finally:
        await app.state.redis.aclose()

app = FastAPI(lifespan=lifespan)

@app.get("/cache/{key}")
async def get_cache(key: str):
    value = await app.state.redis.get(key)
    return {"key": key, "value": value}
```

### Почему через lifespan:
- Redis client держит connection pool
- его не надо создавать на каждый запрос

---

# 3️⃣ `httpx.AsyncClient`: очень частый кейс

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI
import httpx

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.http = httpx.AsyncClient(timeout=5.0)

    try:
        yield
    finally:
        await app.state.http.aclose()

app = FastAPI(lifespan=lifespan)

@app.get("/external")
async def external():
    response = await app.state.http.get("https://example.com")
    return {"status": response.status_code}
```

### Почему это важно:
`AsyncClient`:
- имеет connection pooling
- переиспользует соединения
- лучше живёт как singleton/app-level client

---

# 4️⃣ Кэш / shared in-memory state

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.cache = {}

    try:
        yield
    finally:
        app.state.cache.clear()

app = FastAPI(lifespan=lifespan)
```

⚠️ Но важно понимать:

- это **in-memory cache внутри одного процесса**
- при `--workers 4` у каждого процесса будет **свой отдельный cache**
- это **не общий distributed cache**

---

# 🧠 Где хранить app-level ресурсы

Обычно ресурсы кладут в:

```python
app.state
```

Примеры:

- `app.state.engine`
- `app.state.session_maker`
- `app.state.redis`
- `app.state.http_client`

### Почему `app.state`
Это стандартное место для пользовательского состояния приложения в Starlette/FastAPI.

---

# Как получить доступ к `app.state` внутри endpoint

## Вариант 1 — через `Request`

```python
from fastapi import Request

@app.get("/ping")
async def ping(request: Request):
    client = request.app.state.http_client
    ...
```

---

## Вариант 2 — через dependency (предпочтительнее)

Часто лучше не тянуть `request.app.state` прямо в endpoint, а завернуть это в dependency:

```python
from fastapi import Request, Depends

def get_http_client(request: Request):
    return request.app.state.http_client

@app.get("/users")
async def get_users(client = Depends(get_http_client)):
    response = await client.get("https://example.com/users")
    return response.json()
```

### Почему это лучше:
- endpoint чище
- проще тестировать
- меньше привязки к `app.state`
- лучше сочетается с DI

💥 Это очень сильный паттерн:

- **ресурс создаётся в `lifespan`**
- **достаётся через `Depends`**

---

# 🔗 Связка `lifespan + Depends`

Это одна из самых важных архитектурных идей в FastAPI.

## Правильная схема:

```python
lifespan -> app.state -> Depends -> endpoint
```

### Пример:
- `lifespan` создаёт `AsyncEngine`
- `app.state` хранит `session_maker`
- `Depends(get_db)` создаёт request-scoped session
- endpoint получает `db`

💥 Это уже **production-grade мышление**.

---

# 🚫 Что НЕ надо делать через Lifespan

## 1) Не создавать request-level session в lifespan

❌ Плохо:

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.db_session = AsyncSession(...)
    yield
    await app.state.db_session.close()
```

### Почему плохо:
- одна session на всё приложение
- проблемы с concurrency
- нарушает unit-of-work per request
- возможны race conditions / грязное состояние

---

## 2) Не хранить `current_user` в `app.state`

❌ Нельзя:

- пользователь — это request-scoped данные
- разные запросы = разные пользователи

---

## 3) Не класть туда всё подряд

Если объект:
- зависит от конкретного запроса
- должен создаваться заново
- содержит request-specific state

→ это **не lifespan resource**

---

# 🧠 Lifespan vs Depends (самое важное сравнение)

| Критерий          |                 `lifespan` |                                   `Depends` |
| ----------------- | -------------------------: | ------------------------------------------: |
| Уровень жизни     |                 приложение |                                      запрос |
| Когда создаётся   |      при старте приложения |                       при обработке запроса |
| Когда закрывается |               при shutdown |                    после завершения запроса |
| Подходит для      |           shared resources |                    request-scoped resources |
| Примеры           | engine, redis, http client |              session, current_user, service |
| Частота создания  |           1 раз на процесс | 1+ раз на запрос (с кэшем в рамках запроса) |

---

# 🧩 Startup / Shutdown mental model

## Упрощённо:

```python
startup -> app starts serving -> shutdown
```

## В терминах `lifespan`:

```python
before yield -> app serves requests -> after yield
```

---

# ⚠️ Важный нюанс: при нескольких workers

Если запускаешь:

```bash
uvicorn app:app --workers 4
```

То у тебя будет **4 процесса**.

Это значит:

- `lifespan` выполнится **в каждом worker отдельно**
- у каждого worker будет:
  - свой `app.state`
  - свой `AsyncEngine`
  - свой Redis client
  - свой `httpx.AsyncClient`
  - свой in-memory cache

💥 Очень важный инсайт:

> **App-level в FastAPI = process-level, а не global-cluster-level**

---

# ⚠️ Важный нюанс: app-level ≠ distributed shared state

Если ты создал:

```python
app.state.cache = {}
```

Это:

- не общий кэш между воркерами
- не общий кэш между контейнерами
- не общий кэш между pod-ами

Если нужен реально общий state:
- Redis
- Memcached
- DB
- внешний distributed store

---

# 🧪 Тестирование

Если код зависит от ресурсов из `app.state`, обычно тестируют так:

- поднимают приложение с test lifespan
- или переопределяют dependency, которая достаёт ресурс из `app.state`

### Пример подхода:
```python
def get_http_client(request: Request):
    return request.app.state.http_client

app.dependency_overrides[get_http_client] = get_test_http_client
```

💥 Поэтому даже app-level ресурс часто лучше **оборачивать dependency-функцией**, а не тянуть напрямую из `app.state` везде.

---

# 🚀 Старый способ: `@app.on_event(...)`

## Раньше делали так:

```python
@app.on_event("startup")
async def startup():
    app.state.http = httpx.AsyncClient()

@app.on_event("shutdown")
async def shutdown():
    await app.state.http.aclose()
```

## Сейчас лучше так:

```python
app = FastAPI(lifespan=lifespan)
```

### Почему:
- один lifecycle-блок
- проще видеть init/cleanup пары
- лучше читается
- современнее

---

# 🔥 Production best practices

## 1) Тяжёлые shared ресурсы → `lifespan`
- DB engine
- Redis
- `httpx.AsyncClient`
- pools
- shared clients

## 2) Request-scoped ресурсы → `Depends`
- DB session
- transaction
- `current_user`
- request services
- unit-of-work

## 3) Не тащи `app.state` в каждый endpoint напрямую
Лучше:
- создать dependency-функцию
- получить ресурс через `Depends`

## 4) Помни про workers
- `app.state` не shared между процессами
- in-memory state локален для worker

## 5) Не делай в lifespan тяжёлую бизнес-логику
`lifespan` — это место для **инициализации инфраструктуры**, а не для доменных операций.

---

# 🧠 Главное правило

> **`lifespan` — это про управление app-level ресурсами,  
> а не про “выполнить какой-то код при старте”.**

То есть смысл не в самом “startup/shutdown”, а в:

- **создать shared resource**
- **дать ему жить всё время работы приложения**
- **гарантированно освободить его при shutdown**

---

# 💥 Самая важная архитектурная связка

## Правильный production mental model:

- **Lifespan** → создаёт **app-level shared resources**
- **app.state** → хранит эти ресурсы
- **Depends** → достаёт/оборачивает их
- **Endpoint** → получает готовую dependency

### Формула:
```python
lifespan -> app.state -> Depends -> endpoint
```

---

# 🚫 Антипаттерны

## ❌ Создавать `AsyncClient` на каждый запрос
Плохо для производительности и connection pooling.

## ❌ Держать одну `Session` на всё приложение
Нарушает request lifecycle и concurrency safety.

## ❌ Хранить request data в `app.state`
`app.state` — не место для `current_user`, request id и т.д.

## ❌ Использовать in-memory state как “общий кэш”
При нескольких workers это не общий state.

## ❌ Пихать в lifespan бизнес-логику
`lifespan` — инфраструктура, не доменная логика.

---

# 🔥 Коротко для собеса

## Что такое `lifespan`?
`lifespan` — это lifecycle-механизм FastAPI для инициализации и cleanup app-level ресурсов.

## Чем отличается от `Depends`?
- `lifespan` управляет ресурсами уровня приложения
- `Depends` — ресурсами уровня запроса

## Что туда обычно кладут?
- DB engine
- Redis client
- `httpx.AsyncClient`
- pools
- shared caches / clients

## Что туда класть нельзя?
- request-scoped session
- current_user
- request-specific state

## Какой современный подход?
Использовать `FastAPI(lifespan=...)`, а не `@app.on_event("startup"/"shutdown")`.

---

# 🧾 Итог одной фразой

> **`lifespan` в FastAPI — это правильное место для создания и закрытия app-level shared ресурсов, которые должны жить всё время работы приложения; request-scoped ресурсы при этом по-прежнему создаются через `Depends`.**