# 1. Главная идея

> **FastAPI — это не “фреймворк, который всё делает сам”, а orchestration layer поверх Starlette, Pydantic и Python type hints.**  
> Он связывает HTTP/ASGI-инфраструктуру, валидацию данных и декларативное описание API-контрактов в единую систему.


Проще говоря:

- **Starlette** даёт FastAPI **веб-движок / ASGI foundation**
- **Pydantic** даёт **валидацию, парсинг и сериализацию данных**
- **Type hints** дают **язык описания контракта endpoint**
- **FastAPI** связывает всё это в удобный API framework

**FastAPI = не магия, а очень удачная интеграция transport layer + data layer + typing metadata layer.**

> **FastAPI = Starlette (web/ASGI layer) + Pydantic (data validation/serialization) + Python typing (contract language) + DI/OpenAPI glue**


Именно это объясняет, почему FastAPI:

- лаконичный
- очень декларативный
- хорошо типизирован
- автоматически генерирует docs
- быстро масштабируется по сложности проекта


# 3. Роль Starlette

## Что такое Starlette

**Starlette** — это лёгкий **ASGI toolkit / framework**, на котором FastAPI построен как на фундаменте.

FastAPI **не заменяет Starlette**, а **расширяет его**.


## Что именно FastAPI получает от Starlette

### 1. ASGI application model

FastAPI-приложение — это **ASGI app**, совместимый с:

- Uvicorn
- Hypercorn
- Granian

Starlette даёт базовую модель:

- `scope`
- `receive`
- `send`

👉 **FastAPI — это ASGI-приложение, а не веб-сервер.**


### 2. Routing

Starlette отвечает за:

- matching по `path + method`
- dispatch к нужному endpoint
- mounted apps / sub-applications
- route tree

FastAPI сверху добавляет:

- parsing параметров
- dependency injection
- OpenAPI metadata
- `response_model`

👉 **Middle insight:**  
**Starlette умеет найти endpoint, FastAPI умеет подготовить аргументы для endpoint.**


### 3. Request / Response abstractions

Starlette даёт удобные объекты:

- `Request`
- `Response`
- `JSONResponse`
- `PlainTextResponse`
- `HTMLResponse`
- `StreamingResponse`
- `FileResponse`
- `RedirectResponse`

Через это FastAPI работает с:

- headers
- cookies
- body
- streams
- response classes


### 4. Middleware pipeline

Starlette даёт middleware-модель:

- request идёт **сверху вниз**
- response идёт **снизу вверх**

Через неё работают:

- CORS
- GZip
- TrustedHost
- custom logging
- auth wrappers
- metrics / tracing

👉 **FastAPI использует Starlette middleware system, а не свою отдельную реализацию.**


### 5. WebSocket support

Starlette реализует lifecycle WebSocket:

- handshake
- `accept()`
- `receive_*()`
- `send_*()`
- disconnect handling

FastAPI просто делает это удобнее декларативно.


### 6. Background tasks

`BackgroundTasks` в FastAPI опираются на Starlette primitives.

Важно:

- это **не очередь задач**
- это **post-response hook внутри процесса**
- не переживает crash / restart


# 4. Где заканчивается Starlette и начинается FastAPI

Это **один из лучших вопросов для middle**.

## Starlette отвечает за:

- ASGI app model
- routing dispatch
- request/response objects
- middleware
- websockets
- background tasks
- lifespan
- low-level HTTP plumbing

## FastAPI добавляет:

- dependency injection (`Depends`)
- parsing параметров по сигнатуре функции
- интеграцию с Pydantic
- input/output validation
- `response_model`
- OpenAPI generation
- automatic docs
- security utilities
- `Query`, `Path`, `Body`, `Header`, `Cookie`


# 5. Роль Pydantic

## Что такое Pydantic в FastAPI

**Pydantic** — это библиотека для:

- валидации данных
- приведения типов
- сериализации
- генерации JSON Schema
- описания API DTO / schemas

FastAPI использует её как **boundary data layer**.


## Где Pydantic участвует в FastAPI

### 1. Request body parsing + validation

Когда ты пишешь:

```python
from pydantic import BaseModel

class UserCreate(BaseModel):
    username: str
    age: int
```

```python
@app.post("/users")
async def create_user(payload: UserCreate):
    ...
```

FastAPI:

1. читает JSON body
2. передаёт данные в Pydantic
3. Pydantic валидирует
4. создаёт типизированный объект `UserCreate`


---

### 3. Response serialization / response_model

Pydantic используется для:

- output validation
- field filtering
- nested serialization
- JSON schema for responses

👉 Это важный момент:  
**Pydantic в FastAPI работает не только на входе, но и на выходе.**


### 4. JSON Schema generation

Pydantic умеет строить schema.

FastAPI использует это для:

- `/docs`
- `/redoc`
- `/openapi.json`



Сейчас уже важно мыслить в терминах **Pydantic v2**.

## Ключевые методы:

- `model_validate(...)`
- `model_dump(...)`
- `model_dump_json(...)`

## Конфиг:

- `ConfigDict(...)`
- `from_attributes=True`

### Пример:

```python
from pydantic import BaseModel, ConfigDict

class UserOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: int
    username: str
```

Если ты возвращаешь ORM object (например SQLAlchemy model), то для `response_model` часто нужен:

- `from_attributes=True`

# 7. Роль Type Hints

## Самое важное

> **В FastAPI type hints — это не просто подсказки IDE. Это runtime-декларация API-контракта.**

В обычном Python type hints часто “для разработчика”.  
В FastAPI они становятся **частью поведения фреймворка**.

# 8. Что FastAPI читает из type hints

Когда ты пишешь:

```python
@app.get("/users/{user_id}")
async def get_user(user_id: int, active: bool = True):
    ...
```
FastAPI понимает:

- `user_id: int` → path param
- `active: bool = True` → query param
- `BaseModel` → body (обычно)
- `Request` → объект запроса
- `BackgroundTasks` → special injection
- `Depends(...)` → dependency

👉 **Function signature = API declaration**


# 10. Почему `Annotated` так важен

Современный стиль FastAPI — это **`typing.Annotated`**.

```python
from typing import Annotated
from fastapi import Query

@app.get("/items")
async def list_items(
    limit: Annotated[int, Query(ge=1, le=100)] = 20
):
    ...
```

### Что здесь происходит:

- `int` → реальный тип
- `Query(...)` → metadata о том, откуда брать и как валидировать
 
`Annotated` разделяет:

- **тип данных**
- **метаданные FastAPI**

Это делает код чище и понятнее.


# 11. `Query`, `Path`, `Body`, `Header`, `Cookie`, `Depends` — это metadata

Очень важный концепт.

```python
from typing import Annotated
from fastapi import Query, Depends
```

```python
async def endpoint(
    q: Annotated[str | None, Query(min_length=3)] = None,
    user: Annotated["User", Depends(get_current_user)] = None,
):
    ...
```

Здесь:

- `str | None` — реальный тип
- `Query(...)` — metadata
- `Depends(...)` — metadata для DI

👉 **FastAPI читает не только тип, но и декларативные маркеры в сигнатуре.**


# 13. Почему FastAPI “кажется магическим”

Потому что одна сигнатура функции может описывать почти всё:

```python
from typing import Annotated
from fastapi import Query, Depends
from pydantic import BaseModel

class UserCreate(BaseModel):
    username: str
    age: int

@app.post("/users/{user_id}")
async def update_user(
    user_id: int,
    verbose: Annotated[bool, Query()] = False,
    payload: UserCreate = ...,
    current_user = Depends(get_current_user),
):
    ...
```

FastAPI из этого понимает:

- `user_id` → path
- `verbose` → query
- `payload` → body
- `current_user` → dependency

👉 **Это и есть сила FastAPI: endpoint signature = API contract.**