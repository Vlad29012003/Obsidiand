---
tags:
  - fastapi
  - performance
  - pitfalls
  - optimization
  - production
  - lvl/middle+
date: {{date}}
---

# Performance Pitfalls — FastAPI

## Что это

Типичные ошибки, которые приводят к деградации под нагрузкой. Часто всё работает нормально на dev, но падает в prod.

> [!warning] Правило: сначала измерить, потом оптимизировать
> Premature optimization без метрик и профилирования — трата времени. Сначала найди bottleneck.

---

## 1. Sync I/O в async коде — блокировка event loop

> [!danger] Самая частая и незаметная проблема
> Один блокирующий вызов останавливает обработку ВСЕХ запросов.

```python
# ❌ requests блокирует event loop — все запросы встают в очередь
import requests

@app.get("/users/{id}")
async def get_user(id: int):
    response = requests.get(f"https://api.example.com/users/{id}")
    return response.json()

# ❌ time.sleep блокирует event loop
async def handler():
    time.sleep(1)

# ❌ Синхронное чтение файла
async def handler():
    with open("big_file.csv") as f:
        data = f.read()
```

```python
# ✅ httpx — async HTTP клиент
import httpx

@app.get("/users/{id}")
async def get_user(id: int):
    async with httpx.AsyncClient() as client:
        response = await client.get(f"https://api.example.com/users/{id}")
    return response.json()

# ✅ asyncio.sleep не блокирует
await asyncio.sleep(1)

# ✅ aiofiles для файлов
import aiofiles

async def handler():
    async with aiofiles.open("big_file.csv") as f:
        data = await f.read()
```

### Когда async версии нет — run_in_executor

```python
import asyncio
from functools import partial

# Запускаем блокирующий код в отдельном thread pool
# Event loop не блокируется
async def handler():
    loop = asyncio.get_event_loop()

    # Вариант 1 — lambda
    result = await loop.run_in_executor(None, requests.get, url)

    # Вариант 2 — partial для kwargs
    result = await loop.run_in_executor(
        None,
        partial(some_blocking_function, arg1, kwarg=value)
    )
    return result
```

> [!tip] `run_in_executor(None, ...)` использует стандартный `ThreadPoolExecutor`.
> Для CPU-bound задач передавай `ProcessPoolExecutor` — иначе GIL не даст параллелизма.

---

## 2. N+1 queries — убийца производительности БД

```python
# ❌ N+1: 1 запрос за users + N запросов за posts (по одному на каждого юзера)
@app.get("/users")
async def get_users(db: AsyncSession = Depends(get_db)):
    users = await db.execute(select(User))
    users = users.scalars().all()

    result = []
    for user in users:
        posts = await db.execute(select(Post).where(Post.user_id == user.id))
        result.append({"user": user, "posts": posts.scalars().all()})
    return result
```

```python
# ✅ selectinload — 2 запроса вместо N+1
from sqlalchemy.orm import selectinload

@app.get("/users")
async def get_users(db: AsyncSession = Depends(get_db)):
    result = await db.execute(
        select(User).options(selectinload(User.posts))
    )
    return result.scalars().all()

# ✅ joinedload — 1 запрос (JOIN), хорошо для один-к-одному
from sqlalchemy.orm import joinedload

result = await db.execute(
    select(User).options(joinedload(User.profile))
)

# ✅ Явный JOIN с нужными полями (максимальный контроль)
result = await db.execute(
    select(User, Post)
    .join(Post, Post.user_id == User.id)
    .where(User.is_active == True)
)
```

### Как обнаружить N+1

```python
# Включить логирование SQL в SQLAlchemy
import logging
logging.getLogger("sqlalchemy.engine").setLevel(logging.INFO)

# Или через middleware — считать запросы на запрос
# Если на один HTTP запрос идёт 50 SQL — почти наверняка N+1
```

| Стратегия      | Когда использовать                     |
| -------------- | -------------------------------------- |
| `selectinload` | Один-ко-многим (User → Posts)          |
| `joinedload`   | Один-к-одному (User → Profile)         |
| `subqueryload` | Большие коллекции с фильтрацией        |
| Явный JOIN     | Нужны конкретные поля, сложные условия |

---

## 3. Отсутствие индексов — full table scan

```python
# ❌ Без индекса — Postgres сканирует всю таблицу
SELECT * FROM users WHERE email = 'test@test.com';
# При 1M записей -> 1000ms+ вместо 1ms
```

```python
# ✅ В SQLAlchemy моделях
from sqlalchemy import Index

class User(Base):
    __tablename__ = "users"

    id = Column(Integer, primary_key=True)
    email = Column(String, nullable=False)
    created_at = Column(DateTime)
    is_active = Column(Boolean, default=True)

    __table_args__ = (
        Index("idx_users_email", "email", unique=True),
        Index("idx_users_created_at", "created_at"),
        # Составной индекс — порядок важен (active фильтр + сортировка)
        Index("idx_users_active_created", "is_active", "created_at"),
    )
```

```sql
-- Диагностика: EXPLAIN ANALYZE покажет используется ли индекс
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'test@test.com';

-- Seq Scan  -> нет индекса или он не используется
-- Index Scan -> индекс работает

-- Медленные запросы (выполнялись дольше 100ms)
SELECT query, mean_exec_time, calls
FROM pg_stat_statements
WHERE mean_exec_time > 100
ORDER BY mean_exec_time DESC
LIMIT 20;
```

> [!tip] Составной индекс `(is_active, created_at)` работает для запросов по `is_active` И по `(is_active, created_at)`, но НЕ для запросов только по `created_at`. Порядок колонок важен.

---

## 4. Новый HTTP клиент на каждый запрос

```python
# ❌ Новое TCP соединение на каждый запрос — overhead ~100-300ms
@app.get("/data")
async def handler():
    async with httpx.AsyncClient() as client:   # создаёт и уничтожает соединение
        return await client.get("https://api.example.com/data")
```

```python
# ✅ Singleton клиент через lifespan — соединение переиспользуется
from contextlib import asynccontextmanager
from fastapi import FastAPI
import httpx

http_client: httpx.AsyncClient = None

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup
    global http_client
    http_client = httpx.AsyncClient(
        timeout=httpx.Timeout(10.0),
        limits=httpx.Limits(max_connections=100, max_keepalive_connections=20),
    )
    yield
    # Shutdown
    await http_client.aclose()

app = FastAPI(lifespan=lifespan)

# Через dependency (чище)
def get_http_client() -> httpx.AsyncClient:
    return http_client

@app.get("/data")
async def handler(client: httpx.AsyncClient = Depends(get_http_client)):
    return await client.get("https://api.example.com/data")
```

---

## 5. Connection Pool к БД — параметры

```python
# ❌ Без пула — новое соединение на каждый запрос
engine = create_async_engine("postgresql+asyncpg://...")

# ✅ С настроенным пулом
engine = create_async_engine(
    "postgresql+asyncpg://user:pass@db:5432/app",
    pool_size=10,          # постоянных соединений в пуле
    max_overflow=20,       # дополнительных при пиковой нагрузке
    pool_timeout=30,       # ждать свободное соединение (секунд)
    pool_recycle=1800,     # пересоздавать соединение каждые 30 минут
    pool_pre_ping=True,    # проверять живость соединения перед выдачей
    echo=False,            # True только для дебага — логирует каждый SQL
)
```

```python
# Формула pool_size:
# pool_size = gunicorn_workers * 2
# При 4 workers -> pool_size=8, max_overflow=16

# Проверить использование пула:
from sqlalchemy import pool
engine.pool.status()  # QueuePool size=10 overflow=0 checked_out=3
```

---

## 6. OFFSET на больших таблицах — скрытый bottleneck

```python
# ❌ OFFSET сканирует и выбрасывает N строк — при большом offset очень медленно
# На странице 1000 с 20 записями -> Postgres читает 20000 строк и выбрасывает 19980
SELECT * FROM posts ORDER BY created_at DESC LIMIT 20 OFFSET 19980;
```

```python
# ✅ Keyset pagination (cursor-based) — O(log n) вместо O(n)
# Вместо "перейди на страницу 1000" используем "дай записи после этого ID"

@app.get("/posts")
async def get_posts(
    cursor: int | None = None,  # ID последней записи с предыдущей страницы
    limit: int = 20,
    db: AsyncSession = Depends(get_db)
):
    query = select(Post).order_by(Post.id.desc()).limit(limit)

    if cursor:
        query = query.where(Post.id < cursor)

    result = await db.execute(query)
    posts = result.scalars().all()

    next_cursor = posts[-1].id if len(posts) == limit else None
    return {"posts": posts, "next_cursor": next_cursor}
```

---

## 7. Кеширование — Redis

```bash
pip install redis fastapi-cache2
```

```python
# main.py
from fastapi_cache import FastAPICache
from fastapi_cache.backends.redis import RedisBackend
from redis import asyncio as aioredis

@asynccontextmanager
async def lifespan(app: FastAPI):
    redis = aioredis.from_url("redis://redis:6379")
    FastAPICache.init(RedisBackend(redis), prefix="fastapi-cache")
    yield

app = FastAPI(lifespan=lifespan)
```

```python
# Использование
from fastapi_cache.decorator import cache

@app.get("/products/{id}")
@cache(expire=300)  # кешируем на 5 минут
async def get_product(id: int, db: AsyncSession = Depends(get_db)):
    return await product_service.get(id, db)

# Инвалидация при изменении данных
from fastapi_cache import FastAPICache

@app.put("/products/{id}")
async def update_product(id: int, data: ProductUpdate, db: AsyncSession = Depends(get_db)):
    product = await product_service.update(id, data, db)
    await FastAPICache.clear(namespace="fastapi-cache")  # сбрасываем кеш
    return product
```

```python
# Ручное кеширование для гибкости
async def get_user_stats(user_id: int, redis: Redis) -> dict:
    cache_key = f"user_stats:{user_id}"

    cached = await redis.get(cache_key)
    if cached:
        return json.loads(cached)

    # Дорогой запрос к БД
    stats = await compute_user_stats(user_id)

    await redis.setex(cache_key, 300, json.dumps(stats))  # TTL 5 минут
    return stats
```

---

## 8. CPU-bound задачи и GIL

```python
# ❌ CPU-bound в async — блокирует event loop несмотря на await
@app.post("/process")
async def process_image(file: UploadFile):
    data = await file.read()
    result = heavy_image_processing(data)  # CPU-bound — GIL не отпускается
    return result
```

```python
# ✅ ProcessPoolExecutor для CPU-bound задач
from concurrent.futures import ProcessPoolExecutor
import asyncio

executor = ProcessPoolExecutor(max_workers=4)

@app.post("/process")
async def process_image(file: UploadFile):
    data = await file.read()
    loop = asyncio.get_event_loop()
    # Запускаем в отдельном процессе — обходим GIL
    result = await loop.run_in_executor(executor, heavy_image_processing, data)
    return result

# ✅ Или выносить в Celery для долгих задач
@app.post("/process")
async def process_image(file: UploadFile):
    data = await file.read()
    task = celery_app.send_task("tasks.process_image", args=[data])
    return {"task_id": task.id}  # клиент потом проверит статус
```

---

## 9. Background Tasks — частые ошибки

```python
# ❌ Долгие операции в BackgroundTasks — без очереди, без retry, без мониторинга
@app.post("/users")
async def create_user(data: UserCreate, background_tasks: BackgroundTasks):
    user = await user_service.create(data)
    background_tasks.add_task(send_welcome_email, user.email)  # если упадёт — никто не узнает
    return user

# ✅ Для важных задач — Celery или ARQ (async task queue)
# Celery: retry, dead letter queue, мониторинг в Flower
@celery_app.task(bind=True, max_retries=3, default_retry_delay=60)
def send_welcome_email(self, email: str):
    try:
        email_service.send(email)
    except Exception as exc:
        raise self.retry(exc=exc)

@app.post("/users")
async def create_user(data: UserCreate):
    user = await user_service.create(data)
    send_welcome_email.delay(user.email)  # в очередь
    return user
```

> [!tip] `BackgroundTasks` — только для быстрых, некритичных задач (логирование, аналитика).
> Для email, платежей, уведомлений — всегда Celery или ARQ с retry.

---

## 10. Как диагностировать — инструменты

```python
# 1. Считать SQL запросы на один HTTP запрос
# Если > 10 — скорее всего N+1
import logging
logging.getLogger("sqlalchemy.engine").setLevel(logging.INFO)

# 2. py-spy — профилировщик без изменения кода (attach к процессу)
pip install py-spy
py-spy top --pid <gunicorn_pid>        # live top
py-spy record -o profile.svg --pid <pid>  # flamegraph

# 3. Locust — нагрузочное тестирование
pip install locust
```

```python
# locustfile.py
from locust import HttpUser, task, between

class APIUser(HttpUser):
    wait_time = between(1, 3)

    @task(3)
    def get_users(self):
        self.client.get("/api/users")

    @task(1)
    def create_user(self):
        self.client.post("/api/users", json={"email": "test@test.com"})

# locust -f locustfile.py --host=http://localhost:8000
```

```sql
-- Медленные запросы в Postgres
SELECT query, mean_exec_time, calls, total_exec_time
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 10;

-- Отсутствующие индексы (seq scans на больших таблицах)
SELECT relname, seq_scan, idx_scan
FROM pg_stat_user_tables
WHERE seq_scan > idx_scan
ORDER BY seq_scan DESC;
```

---

## Чеклист при деградации производительности

- [ ] Есть ли sync I/O в async handlers? (`requests`, `time.sleep`, sync file read)
- [ ] Сколько SQL запросов на один HTTP запрос? (> 5 — подозрительно)
- [ ] Есть ли индексы на колонках в `WHERE` и `ORDER BY`?
- [ ] Используется ли connection pool с правильными параметрами?
- [ ] HTTP клиенты — singleton или новый на каждый запрос?
- [ ] Пагинация через `OFFSET` на больших таблицах?
- [ ] CPU-bound задачи в async handlers?
- [ ] Кеширование для дорогих и повторяемых запросов?

---

## Итог

| Проблема | Симптом | Решение |
|---|---|---|
| Sync I/O | Низкий throughput, event loop заблокирован | async библиотеки или `run_in_executor` |
| N+1 queries | Много SQL на запрос, высокая latency | `selectinload` / `joinedload` |
| Нет индексов | Медленные запросы, высокий CPU на DB | `EXPLAIN ANALYZE` + добавить индексы |
| Новый HTTP клиент | Высокая latency внешних запросов | Singleton через `lifespan` |
| Плохой pool | Таймауты под нагрузкой | Настроить `pool_size`, `max_overflow` |
| OFFSET пагинация | Деградация на высоких страницах | Keyset / cursor pagination |
| Нет кеша | Повторные дорогие запросы к DB | Redis + TTL |
| CPU-bound в async | Event loop заблокирован | `ProcessPoolExecutor` или Celery |

> [!success] Алгоритм: измерить → найти bottleneck → исправить → измерить снова
> Без метрик и профилирования оптимизация вслепую — трата времени.
