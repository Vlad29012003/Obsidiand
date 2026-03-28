
**Dependency Injection** - это паттерн, сильно помогающий следовать принципу _Инверсии зависимостей_ (**DIP** - Dependency Inversion Principle) из soli**D**.

## ⚙️ Что такое Dependency Injection в FastAPI

- **DI (Dependency Injection)** — это способ передать объект/сервис в функцию без явного создания внутри неё.
    
- В FastAPI это реализовано через `Depends`, который указывает: «для этого эндпоинта нужен такой‑то объект».
    
- Фреймворк сам вызывает функцию зависимости, передаёт результат в обработчик и управляет временем жизни объекта.

❌ Плохо:
```python
def get_users():
    db = Session()   # жёсткая зависимость
    return db.query(User).all()

```
✅ Хорошо:
```python
def get_users(db: Session):
    return db.query(User).all()
```

👉 **Кто-то другой обязан дать `db`**  
В FastAPI этим «кто-то» и является DI-система.


## 🏗 Почему DI — сердце FastAPI

FastAPI строится вокруг идеи:

> ❝ endpoint — это чистая функция,  
> а всё окружение ей даёт фреймворк ❞





## Через DI FastAPI решает **5 ключевых задач**:

### 1️⃣ Подключение к базе (самое важное)

Ты сейчас как раз к этому идёшь 👇

```python
def get_db():
    db = Session()
    try:
        yield db
    finally:
        db.close()
```
```python
@app.get("/users")
def get_users(db: Session = Depends(get_db)):
    return db.query(User).all()

```

📌 Что тут важно:
- db **создаётся не в endpoint**
- db **живёт ровно один запрос**
- endpoint **ничего не знает**, откуда db


### 2️⃣ Авторизация и аутентификация

Ты сейчас как раз к этому идёшь 👇


```python
def get_current_user(token: str = Depends(oauth2)):
    return decode_token(token)
```

```python
@app.get("/profile")
def profile(user=Depends(get_current_user)):
    return user
```

👉 DI позволяет:
- вынести auth из логики
- переиспользовать
- легко тестировать

### 3️⃣ Разделение слоёв (Clean Architecture)

Ты сейчас как раз к этому идёшь 👇

```python
@router.get("/posts")
async def get_posts(
    service: PostService = Depends(get_post_service)
):
    return await service.list_posts()
```
```python
def get_post_service(
    repo: PostRepository = Depends(get_post_repo)
):
    return PostService(repo)
```

📌 В итоге:
- router — **ничего не знает о БД**
- service — **ничего не знает о FastAPI**
- repo — **работает с БД**

💥 Это и есть **правильная архитектура**


### 4️⃣ Управление жизненным циклом (yield)

FastAPI — один из немногих фреймворков, где DI умеет:

```python
def dep():
    print("start")
    yield resource
    print("cleanup")
```
📌 FastAPI гарантирует:

- `yield` → до endpoint
- `finally` → после ответа
Это:
- БД
- транзакции
- Redis
- locks
- внешние клиенты

### 5️⃣ Тестирование (killer-feature)

`app.dependency_overrides[get_db] = get_test_db`

🔥 И ВСЁ  
Твой код **не меняется вообще**


## 🧠 Главное правило

> **DI — это про управление зависимостями,  
> а не про сокращение кода
> **




- **Чистый FastAPI DI (Depends)**
- **FastAPI + Dishka (IoC-контейнер)**


# 🎯 КЕЙС

Получить список пользователей из БД.

# ВАРИАНТ 1️⃣ — FastAPI DI (Depends)

### 📁 repository.py

```python
class UserRepository:
    def __init__(self, session):
        self.session = session

    async def list_users(self):
        return await self.session.execute("SELECT * FROM users")
```
### 📁 service.py

```python
class UserService:
    def __init__(self, repo: UserRepository):
        self.repo = repo

    async def get_users(self):
        return await self.repo.list_users()

```

### 📁 dependencies.py

```python
def get_db():
    session = AsyncSession()
    try:
        yield session
    finally:
        await session.close()
```

```python
def get_user_repo(
    db=Depends(get_db)
):
    return UserRepository(db)
```

```python
def get_user_service(
    repo=Depends(get_user_repo)):
    return UserService(repo)
```
### 📁 router.py
```python
@router.get("/users")
async def users(
    service: UserService = Depends(get_user_service)
):
    return await service.get_users()
```

## 🧠 Что тут происходит
✅ Всё прозрачно  
❌ Много `get_*`  
❌ DI размазан по проекту  
❌ Application-scope (Redis, HTTP client) — вручную  
⚠️ FastAPI знает про Service

# ВАРИАНТ 2️⃣ — FastAPI + Dishka

### 📁 repository.py

```python
class UserRepository:
    def __init__(self, session):
        self.session = session

    async def list_users(self):
        return await self.session.execute("SELECT * FROM users")

```
### 📁 service.py

```python
class UserService:
    def __init__(self, repo: UserRepository):
        self.repo = repo

    async def get_users(self):
        return await self.repo.list_users()

```
### 📁 provider.py

```python
from dishka import Container, provide, Scope

class AppContainer(Provider):

    session = provide(
        create_session,
        scope=Scope.REQUEST
    )

    user_repo = provide(
        UserRepository,
        scope=Scope.REQUEST
    )

    user_service = provide(
        UserService,
        scope=Scope.REQUEST
    )

```

### 📁 main.py
```python
container = AppContainer()

setup_dishka(container, app)

```


### 📁 router.py
```python
@router.get("/users")
async def users(service: UserService):
    return await service.get_users()
```

## 🧠 Что изменилось

✅ Endpoint — **чистая функция**  
✅ Нет Depends  
✅ Весь DI — в одном месте  
✅ Application / Request / Singleton scope  
❌ Появился контейнер  
❌ Нужно понимать IoC  
❌ Больше магии


# 🔥 КЛЮЧЕВОЕ СРАВНЕНИЕ

| Критерий            | FastAPI DI | Dishka  |
| ------------------- | ---------- | ------- |
| Простота            | ⭐⭐⭐⭐⭐      | ⭐⭐⭐     |
| Шаблон              | ❌          | ✅       |
| Читаемость endpoint | ⚠️         | 🔥      |
| Central DI config   | ❌          | ✅       |
| Application scope   | ❌          | ✅       |
| Debug               | проще      | сложнее |
| Порог входа         | низкий     | высокий |
