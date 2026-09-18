
## 🏗️ 1. Что такое Session

- **Session** — это Unit of Work, который:
    
    - подключением к базе,
    - транзакциями,
	- кэшированием объектов,
    - выполнением запросов.


**Unit of Work (Единица работы)** — это ==поведенческий паттерн проектирования, который группирует несколько операций с данными (создание, обновление, удаление) в одну атомарную транзакцию==.

## Lifecycle  
  
1. открыть session  
2. выполнить запросы  
3. commit / rollback  
4. закрыть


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

```
👉 Один HTTP запрос = одна session
```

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


## Почему это важно

- изоляция транзакций
- нет утечек соединений
- предсказуемое поведение

## Unit of Work (ключевая идея)

```python
user = User(email="test@test.com")
session.add(user)

# ничего не ушло в БД

await session.commit()
```

👉 Session накапливает изменения и отправляет их одной транзакцией

## Identity Map (кэш)

```python
user1 = await session.get(User, 1)
user2 = await session.get(User, 1)

assert user1 is user2
```

👉 в рамках одной session объект не запрашивается повторно


# ❌ Анти-паттерны

## 1. Глобальная session / session на всё приложение

### Почему плохо:

- Session хранит **состояние (identity map)**
- объекты кэшируются внутри неё

👉 Проблемы:

- данные “протекают” между запросами
- возможны race conditions
- memory leak (session растёт бесконечно)
- сломанная транзакционная изоляция

## 2. Открывать session внутри репозитория

### Почему плохо:

Ты теряешь контроль над транзакцией

```python
def repo_method():
    session = Session()
    ...
    session.commit()
```
Проблемы:

- каждый метод = своя транзакция
- нельзя объединить операции

💥 Пример:

```python
create_user()
create_order()
```

Если второй упадёт:

- user уже сохранён ❌
- система в неконсистентном состоянии


## 3. Забывать rollback

### Почему плохо:

После ошибки session становится **invalid**

👉 SQLAlchemy:

- помечает транзакцию как failed
- дальше session нельзя нормально использовать

💥 Итог:

- неожиданные ошибки
- “Session is in invalid state”


## 4. Делать commit в каждом методе

### Почему плохо:

Ты ломаешь **Unit of Work**

👉 commit = граница транзакции

Если делать так:

```python
repo.create_user()  # commit
repo.create_order() # commit
```

💥 Проблемы:

- нет атомарности
- нельзя откатить всё сразу
- сложно управлять логикой


# ✅ Best practice

## 1. Session создаётся на уровне DI

```python
async def get_db():
    async with SessionFactory() as session:
        yield session
```
### Почему:

- одна session = один request
- контролируем lifecycle
- нет утечек

👉 это даёт:

- изоляцию
- предсказуемость
- чистую архитектуру

---

## 2. Session передаётся в сервисы / репозитории

```python
def create_user(session: Session):
    ...
```

### Почему:

- один контекст для всех операций
- можно объединять действия

👉 это позволяет:

- строить транзакции
- управлять логикой централизованно


---

## 3. Commit на уровне use case (самое важное)

```python
def create_user_with_order(session):
    user = create_user(session)
    order = create_order(session)

    session.commit()
```

### Почему:

👉 use case знает **всю бизнес-операцию**

Плюсы:

- атомарность (всё или ничего)
- контроль ошибок
- консистентность данных

---

# 💥 Главное правило (запомни)

👉 **Session = граница транзакции**

И управлять этой границей должен:

> **не репозиторий, а use case / сервис**