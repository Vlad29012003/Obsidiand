
## 🏗️ 1. Что такое Session

- **Session** — это объект SQLAlchemy, который управляет:
    
    - подключением к базе,
    - транзакциями,
	- кэшированием объектов,
    - выполнением запросов.

В FastAPI мы обычно создаём **одну фабрику сессий** (`SessionLocal`) и используем её через dependency injection.

## ⚙️ 2. Sync vs Async

### 🔹 Синхронная сессия

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

DATABASE_URL = "sqlite:///./test.db"

engine = create_engine(DATABASE_URL, echo=True)
SessionLocal = sessionmaker(bind=engine, autoflush=False, autocommit=False)

```

Использование:

```python
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

```

### 🔹 Асинхронная сессия

```python
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from sqlalchemy.orm import sessionmaker

DATABASE_URL = "postgresql+asyncpg://user:password@localhost/dbname"

engine = create_async_engine(DATABASE_URL, echo=True)
AsyncSessionLocal = sessionmaker(
    bind=engine,
    class_=AsyncSession,
    expire_on_commit=False,
    autoflush=False,
    autocommit=False
)
```

Использование:

```python
async def get_db():
    async with AsyncSessionLocal() as session:
        yield session

```

## 🧩 3. Dependency Injection в FastAPI

В эндпоинтах мы получаем сессию через `Depends`:

### Синхронный пример

```python
from fastapi import FastAPI, Depends
from sqlalchemy.orm import Session

app = FastAPI()

@app.get("/users/")
def read_users(db: Session = Depends(get_db)):
    return db.query(User).all()

```


### Асинхронный пример

```python
from fastapi import FastAPI, Depends
from sqlalchemy.ext.asyncio import AsyncSession

app = FastAPI()

@app.get("/users/")
async def read_users(db: AsyncSession = Depends(get_db)):
    result = await db.execute(select(User))
    return result.scalars().all()

```

## 🔄 4. Context Manager

- Для **sync**: используем `try/finally` и `db.close()`.
- Для **async**: используем `async with AsyncSessionLocal() as session`.

## 📋 5. SessionLocal

- `SessionLocal` — это **фабрика** (через `sessionmaker`), которая создаёт новые сессии.
- Важно: **каждый запрос в FastAPI должен иметь свою сессию**.
- Никогда не делай глобальную сессию — это приведёт к утечкам соединений и багам.


## 🏗️ Session-per-request паттерн

1. **Фабрика сессий** Используем `async_sessionmaker` (или `sessionmaker` для sync) как фабрику:

```python
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker, AsyncSession

engine = create_async_engine(DATABASE_URL, echo=True)
SessionFactory = async_sessionmaker(bind=engine, expire_on_commit=False, autoflush=False)
```

**Одна сессия на запрос** В FastAPI создаём зависимость, которая выдаёт новую сессию для каждого HTTP‑запроса:

```python
async def get_db() -> AsyncSession:
    async with SessionFactory() as session:
        yield session
```
👉 Здесь `async with` гарантирует, что сессия будет закрыта после завершения запроса (даже при ошибке).

**Dependency Injection** В эндпоинтах получаем сессию через `Depends`:
```python
from fastapi import Depends

@app.get("/users/")
async def read_users(db: AsyncSession = Depends(get_db)):
    result = await db.execute(select(User))
    return result.scalars().all()
```
👉 Все репозитории и сервисы внутри одного запроса получают **одну и ту же сессию**.