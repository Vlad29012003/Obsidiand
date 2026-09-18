# 13 — pytest-asyncio

> Теги: #pytest #async #asyncio  
> Связи: [[06_Фикстуры и scope]] | [[08_Моки и заглушки]]

---

## Что это и зачем

`pytest-asyncio` позволяет писать **асинхронные тесты** с `async/await`. Без него pytest не умеет запускать coroutine-функции.

---

## Установка

```bash
pip install pytest-asyncio
```

---

## Настройка

```ini
# pytest.ini
[pytest]
asyncio_mode = auto
```

С `auto` — не нужно декорировать каждый тест `@pytest.mark.asyncio`.

Или явный режим (без `auto`):

```python
@pytest.mark.asyncio
async def test_something():
    ...
```

---

## Базовый асинхронный тест

```python
import pytest
import asyncio

async def fetch_user(user_id: int) -> dict:
    await asyncio.sleep(0.1)  # имитация IO
    return {"id": user_id, "name": "Alice"}

async def test_fetch_user():
    user = await fetch_user(1)
    assert user["name"] == "Alice"
```

---

## Асинхронные фикстуры

```python
import pytest
import aiohttp

@pytest.fixture
async def http_session():
    async with aiohttp.ClientSession() as session:
        yield session

async def test_api_request(http_session):
    async with http_session.get("https://api.example.com/health") as resp:
        assert resp.status == 200
```

---

## Тестирование FastAPI / aiohttp

```python
from httpx import AsyncClient
from myapp.main import app

@pytest.fixture
async def client():
    async with AsyncClient(app=app, base_url="http://test") as c:
        yield c

async def test_create_user(client):
    response = await client.post("/users", json={"name": "Bob"})
    assert response.status_code == 201
    assert response.json()["name"] == "Bob"

async def test_get_user(client):
    response = await client.get("/users/1")
    assert response.status_code == 200
```

---

## Мокирование async функций

```python
from unittest.mock import AsyncMock, patch

async def test_sends_notification():
    with patch("myapp.notify.send_async_email", new_callable=AsyncMock) as mock_send:
        mock_send.return_value = {"status": "sent"}

        await notify_user(user_id=1)

        mock_send.assert_called_once()
        call_args = mock_send.call_args
        assert call_args.kwargs["to"] == "alice@example.com"
```

---

## AsyncMock — мок для корутин

```python
from unittest.mock import AsyncMock

mock_db = AsyncMock()
mock_db.fetch_one.return_value = {"id": 1, "name": "Alice"}

# Использование
result = await mock_db.fetch_one("SELECT * FROM users WHERE id = 1")
assert result["name"] == "Alice"

# Проверка
mock_db.fetch_one.assert_awaited_once()
```

---

## scope для async фикстур

```python
@pytest.fixture(scope="session")
async def db_pool():
    pool = await asyncpg.create_pool(DATABASE_URL)
    yield pool
    await pool.close()

@pytest.fixture
async def db_conn(db_pool):
    async with db_pool.acquire() as conn:
        tr = conn.transaction()
        await tr.start()
        yield conn
        await tr.rollback()
```

---

## Таймауты для async тестов

```python
import asyncio

@pytest.mark.timeout(5)
async def test_does_not_hang():
    result = await asyncio.wait_for(
        slow_coroutine(),
        timeout=3.0
    )
    assert result is not None
```

---

## Типичные ошибки

- Забыть `await` — тест пройдёт, но проверит coroutine-объект, а не результат
- Использовать `MagicMock` вместо `AsyncMock` — `await mock()` бросит TypeError
- Смешивать sync и async фикстуры без учёта scope

---

## Связанные темы

- [[06_Фикстуры и scope]] — scope работает и для async фикстур
- [[08_Моки и заглушки]] — `AsyncMock` вместо `MagicMock`
