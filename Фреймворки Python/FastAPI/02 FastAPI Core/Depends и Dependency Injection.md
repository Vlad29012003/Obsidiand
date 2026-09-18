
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
		result = await self.session.execute(select(User))  
		return result.scalars().all()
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
async def get_db():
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
    service: UserService = Depends(get_user_service)):
    return await service.get_users()
```

## 🧠 Что тут происходит
✅ Всё прозрачно  
❌ Много `get_*`  
❌ DI размазан по проекту  
❌ Application-scope (Redis, HTTP client) — вручную  



# ВАРИАНТ 2️⃣ — FastAPI + Dishka

### 📁 repository.py

```python
class UserRepository:
    def __init__(self, session):
        self.session = session

    async def list_users(self):  
		result = await self.session.execute(select(User))  
		return result.scalars().all()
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
from dishka import Provider, Scope, provide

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

```Markdown
После интеграции Dishka endpoint может получать зависимости по типу 
(через интеграционный слой), без явного `Depends(...)`.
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

| Критерий                                   |                          FastAPI DI (`Depends`) |              Dishka |
| ------------------------------------------ | ----------------------------------------------: | ------------------: |
| Простота старта                            |                                           ⭐⭐⭐⭐⭐ |                 ⭐⭐⭐ |
| Нативность для FastAPI                     |                                               ✅ | ⚠️ через интеграцию |
| Читаемость endpoint                        |                                 ⚠️ может шуметь |      🔥 очень чисто |
| Centralized DI config                      |                                ❌ часто размазан |     ✅ централизован |
| Request scope                              |                                    ✅ из коробки |                   ✅ |
| Application scope                          | ⚠️ вручную (`lifespan`, `app.state`, singleton) |         ✅ встроенно |
| Yield / cleanup lifecycle                  |                                  ✅ очень удобно |                   ✅ |
| Debug / traceability                       |                                           проще |             сложнее |
| Порог входа                                |                                          низкий |             высокий |
| Подходит для небольших API                 |                                     🔥 идеально |   ⚠️ часто overkill |
| Подходит для большой модульной архитектуры |                           ⚠️ может разрастаться |          🔥 сильнее |

**Примечание**

```
Встроенный `Depends` **не является полноценным IoC-контейнером со scope management**,  
**но application-level зависимости в FastAPI сделать можно**, например через:

- `lifespan`
- `app.state`
- singleton object
- кэширование dependency (`@lru_cache`)
- инициализацию клиента при старте приложения
```


# ДОПОЛНИТЕЛЬНЫЙ МАТЕРИАЛ

# 1) **Depends — это не просто DI, это dependency graph**

FastAPI делает не просто “подставить объект”.

Он строит **граф зависимостей**:

```python
endpoint -> service -> repo -> db
```

И сам:
- вызывает зависимости в нужном порядке
- кеширует результат **в рамках запроса**
- умеет cleanup для `yield`
- объединяет подзависимости


# 2)** Dependency cache per request**

Если одна и та же dependency используется несколько раз в рамках одного запроса,  
FastAPI по умолчанию **не создаёт её заново**, а переиспользует.

```python
def get_db():
    ...

def get_repo(db=Depends(get_db)):
    ...

def get_service(db=Depends(get_db), repo=Depends(get_repo)):
    ...
```
`get_db()` внутри одного запроса обычно выполнится **один раз**.

```python
def dep():
    print("called")
    return object()

@app.get("/demo")
def demo(
    a = Depends(dep),
    b = Depends(dep, use_cache=False),
):
    ...
```
так же и отключаем его через use_cache=False



# 3) **Depends — это не только сервисы, но и policy / validation / guards**

Depends используется не только для сервисов, но и для:

- db
- auth
- service
- permissions
- feature flags
- rate-limiting prechecks
- header validation
- tenant resolution
### Пример:

```python
def require_admin(user=Depends(get_current_user)):
    if user.role != "admin":
        raise HTTPException(status_code=403)
    return user
```


# 4) **Когда НЕ надо делать всё через Depends**

## 🚫 Антипаттерн

Не стоит "заражать" весь проект `Depends`.

Правильнее:
- `Depends` живёт на уровне FastAPI adapters (router / api layer)
- service и domain получают обычные Python-объекты через конструктор/аргументы
- внутри бизнес-логики не должно быть зависимости от FastAPI

### Правило:

**Depends хорош для boundary-layer (HTTP / API layer)**  
Но **не обязательно тащить его глубоко в domain/service**.


# 3) “Rule of thumb: когда enough Depends, когда нужен Dishka”

### Например:

```Markdown
## 🧭 Когда `Depends` достаточно

Используй чистый FastAPI DI, если:
- проект небольшой или средний
- 1–3 уровня зависимостей
- немного shared resources
- команда хорошо понимает FastAPI
- не нужен полноценный IoC-контейнер

## 🧭 Когда стоит смотреть на Dishka / IoC-контейнер

Рассмотри контейнер, если:
- проект большой и модульный
- много сервисов и провайдеров
- нужен централизованный DI wiring
- важны разные scope (app / request / singleton)
- `get_*` функции начинают разрастаться
```

