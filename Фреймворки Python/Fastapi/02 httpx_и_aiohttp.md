# httpx и aiohttp

## Что это такое?

`httpx` и `aiohttp` — асинхронные HTTP-клиенты для Python. Позволяют делать запросы (GET, POST и т.д.) без блокировки event loop.

В FastAPI нельзя использовать обычный `requests` — он блокирующий и останавливает весь event loop, тормозя сервер.

---

## Сравнение

| Критерий | httpx | aiohttp |
|---|---|---|
| **API** | Похож на `requests` (легко учить) | Свой стиль, больше вложенности |
| **Синхронный режим** | ✅ Есть (`httpx.Client`) | ❌ Только async |
| **HTTP/2** | ✅ Поддерживает | ❌ Нет |
| **Type hints** | ✅ Отличная поддержка | ⚠️ Средняя |
| **Скорость** | Хорошая | Чуть быстрее в бенчмарках |
| **Streaming** | ✅ Есть | ✅ Мощный streaming API |
| **WebSocket** | ❌ Нет | ✅ Есть |
| **Зрелость** | С 2019 | С 2013, стабильнее |
| **Документация** | Отличная | Хорошая, но сложнее |

**Вывод:** если не нужен WebSocket-клиент или максимальный streaming — бери `httpx`. API удобнее, документация лучше.

---

## Простой GET-запрос

```python
# httpx
import httpx

async def fetch_data():
    async with httpx.AsyncClient() as client:
        response = await client.get("https://api.example.com/data")
        return response.json()  # без await!

# aiohttp
import aiohttp

async def fetch_data():
    async with aiohttp.ClientSession() as session:
        async with session.get("https://api.example.com/data") as response:
            return await response.json()  # с await!
```

---

## POST-запрос с данными

```python
# httpx
async with httpx.AsyncClient() as client:
    response = await client.post(
        "https://api.example.com/users",
        json={"name": "John", "age": 30},
        headers={"Authorization": "Bearer token"}
    )
    print(response.status_code)

# aiohttp
async with aiohttp.ClientSession() as session:
    async with session.post(
        "https://api.example.com/users",
        json={"name": "John", "age": 30},
        headers={"Authorization": "Bearer token"}
    ) as response:
        print(response.status)
```

---

## Переиспользование клиента (ВАЖНО!)

❌ **Плохо** — создавать клиент на каждый запрос:

```python
# Не делай так!
async def get_user():
    async with httpx.AsyncClient() as client:  # пересоздаётся каждый раз
        return await client.get(url)
```

✅ **Правильно** — один клиент на весь жизненный цикл приложения через `lifespan`:

```python
# httpx
from contextlib import asynccontextmanager
import httpx
from fastapi import FastAPI

http_client: httpx.AsyncClient | None = None

@asynccontextmanager
async def lifespan(app: FastAPI):
    global http_client
    http_client = httpx.AsyncClient(timeout=10.0)
    yield
    await http_client.aclose()

app = FastAPI(lifespan=lifespan)

@app.get("/users/{user_id}")
async def get_user(user_id: int):
    response = await http_client.get(f"https://api.example.com/users/{user_id}")
    return response.json()
```

```python
# aiohttp
from contextlib import asynccontextmanager
import aiohttp
from fastapi import FastAPI

session: aiohttp.ClientSession | None = None

@asynccontextmanager
async def lifespan(app: FastAPI):
    global session
    timeout = aiohttp.ClientTimeout(total=10)
    session = aiohttp.ClientSession(timeout=timeout)
    yield
    await session.close()

app = FastAPI(lifespan=lifespan)

@app.get("/users/{user_id}")
async def get_user(user_id: int):
    async with session.get(f"https://api.example.com/users/{user_id}") as response:
        return await response.json()
```

---

## Параллельные запросы

```python
# httpx
import asyncio
import httpx

async def fetch_all():
    async with httpx.AsyncClient() as client:
        tasks = [
            client.get("https://api.example.com/users/1"),
            client.get("https://api.example.com/users/2"),
            client.get("https://api.example.com/users/3"),
        ]
        responses = await asyncio.gather(*tasks)
        return [r.json() for r in responses]  # json() без await у httpx

# aiohttp
async def fetch_all():
    async with aiohttp.ClientSession() as session:
        tasks = [
            session.get("https://api.example.com/users/1"),
            session.get("https://api.example.com/users/2"),
            session.get("https://api.example.com/users/3"),
        ]
        responses = await asyncio.gather(*tasks)
        return [await r.json() for r in responses]  # json() с await у aiohttp
```

---

## WebSocket

- `httpx` — ❌ не поддерживает WebSocket-клиенты
- `aiohttp` — ✅ поддерживает

Для WebSocket с httpx нужна отдельная библиотека: `websockets` или `python-socketio`.

---

## Связанные темы

- [[Асинхронные драйверы БД]] — то же самое, но для баз данных
- [[async def vs def]] — когда использовать async (в топике многопоточности)
- [[Event Loop]] — как это работает под капотом (в топике многопоточности)
