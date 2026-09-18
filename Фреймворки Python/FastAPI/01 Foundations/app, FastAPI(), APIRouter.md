
# `app, FastAPI(), APIRouter`

Теги: #fastapi #concept #routing #architecture #lvl/junior #lvl/middle

## Главная идея (самое важное)

> **`FastAPI()` — это корневое ASGI-приложение.**  
> Оно управляет маршрутизацией, middleware, lifecycle (`lifespan`), обработкой ошибок, OpenAPI и общими настройками приложения.


> **`APIRouter` — это способ модульно группировать маршруты и их общие настройки**,  
> а затем подключать их к главному приложению через `include_router()`.


📌 Проще:

- `FastAPI()` = **root app**
- `APIRouter` = **модуль маршрутов**
- `main.py` = **точка сборки приложения (bootstrap / composition root)**

# Что такое `FastAPI()`

## Базово

```python
from fastapi import FastAPI

app = FastAPI()
```

`app` — это **главный объект приложения**, который Uvicorn запускает как ASGI app.

Например:

```bash
uvicorn app.main:app --reload
```

Здесь:

- `app.main` → модуль
- `app` → объект `FastAPI()`


## Что реально хранит `FastAPI()`

`FastAPI()` — это не просто “переменная для роутов”.

Обычно он управляет:

- **маршрутами** (`@app.get`, `@app.post`, `include_router`)
- **middleware**
- **lifespan / startup / shutdown**
- **exception handlers**
- **OpenAPI schema**
- **Swagger UI / ReDoc**
- **app-level state** (`app.state`)
- **dependency overrides** (часто в тестах)

📌 То есть:

> **`FastAPI()` — это runtime-контейнер всего HTTP-приложения.**



# Что такое `APIRouter`

## Базово

```python
from fastapi import APIRouter

router = APIRouter()
```
`APIRouter` — это **контейнер для группы endpoint’ов**.

Пример:

```python
from fastapi import APIRouter

router = APIRouter()

@router.get("/")
async def list_users():
    return [{"id": 1, "name": "Vlad"}]
```


## Главная роль `APIRouter`

`APIRouter` нужен, чтобы:

- **разбивать API по модулям**
- **не хранить все endpoints в `main.py`**
- **переиспользовать общие настройки для группы маршрутов**
- **строить нормальную архитектуру по feature/domain**

📌 Обычно роутеры группируют по:

- сущностям (`users`, `items`, `orders`)
- фичам (`auth`, `billing`, `notifications`)
- bounded context / domain area



# Важно: `APIRouter` — это не отдельное приложение

Очень важный момент 👇

> **`APIRouter` — это НЕ полноценное ASGI-приложение.**

То есть он:

- не является root app
- не запускается сам по себе как `uvicorn module:router`
- не заменяет `FastAPI()`
- не является отдельным lifecycle-root

Он **встраивается** в `FastAPI()` через:

```python
app.include_router(router)
```

📌 Правильная мысль:

> **`APIRouter` = mini routing module, а не отдельный app**


# `include_router()` — как реально собирается приложение

## Базово

```python
from fastapi import FastAPI
from app.api.users import router as users_router

app = FastAPI()
app.include_router(users_router)
```

Это значит:

- маршруты из `users_router` добавляются в главное приложение
- они становятся частью общего:
    - middleware
    - OpenAPI
    - dependency graph
    - exception handling

📌 То есть:

> **Приложение в FastAPI часто собирается композицией роутеров через `include_router()`**

Это очень важная архитектурная идея.


# Что можно задавать на уровне `APIRouter`

Одна из сильных сторон `APIRouter` — **общие настройки для группы маршрутов**.

## `prefix`

```python
router = APIRouter(prefix="/users")
```

Тогда:

```python
@router.get("/")
```

станет:

```http
GET /users/
```

## `tags`

```python
router = APIRouter(
    prefix="/users",
    tags=["Users"]
)
```

Используется для:

- группировки в Swagger UI
- более понятной OpenAPI документации

## `dependencies`

```python
from fastapi import Depends

router = APIRouter(
    prefix="/users",
    tags=["Users"],
    dependencies=[Depends(require_auth)]
)
```

Это значит:

- для всех endpoint’ов этого роутера будет вызываться `require_auth`

📌 Удобно для:

- auth
- tenant resolution
- audit / access checks
- common guards

## `responses`

Можно задать общие описания ответов:

```python
router = APIRouter(
    prefix="/users",
    tags=["Users"],
    responses={404: {"description": "Not found"}}
)
```

