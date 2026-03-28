## Основы асинхронного подключения к базе в FastAPI

FastAPI асинхронное подключение к базе данных строится на трёх китах:

**1. AsyncEngine** — это движок, который управляет пулом соединений к базе данных. Он создаётся один раз при старте приложения и живёт на протяжении всей жизни приложения.

**2. AsyncSession** — это сессия для работы с базой данных в рамках одного запроса. Сессия управляет транзакциями и отслеживает изменения объектов ORM.

**3. async_sessionmaker** — фабрика, которая создаёт новые сессии с нужными настройками. Это удобная обёртка, чтобы не настраивать каждую сессию вручную.


### Почему асинхронность важна?

Когда ты делаешь запрос к базе данных синхронно, твой код блокируется и ждёт ответа. В асинхронном режиме FastAPI может обрабатывать другие запросы, пока ждёт ответа от базы. Это критично для производительности при высокой нагрузке.


### Типичный workflow:

1. При старте приложения создаётся **AsyncEngine** с пулом соединений
2. Для каждого запроса создаётся **AsyncSession** через фабрику
3. Все операции с БД выполняются через эту сессию
4. После завершения запроса сессия закрывается, соединение возвращается в пул
5. При остановке приложения движок dispose() закрывает все соединения


SQLAlchemy pool



# ============================================================================ # ПОЛНЫЙ ГАЙД ПО АСИНХРОННОМУ ПОДКЛЮЧЕНИЮ К БД В FASTAPI # ============================================================================

# ==========================================================================  1. ASYNCENGINE - Движок базы данных # ============================================================================

""" AsyncEngine - это главный объект для управления подключениями к БД. Создаётся ОДИН РАЗ при старте приложения и живёт до его остановки. 
Основные параметры: 

- ***url****: строка подключения (postgresql+asyncpg://user:pass@host:port/dbname) 
- ***pool_pre_ping***: проверяет соединение перед использованием (защита от "мёртвых" коннектов) 
- ***echo***: логирование всех SQL-запросов (полезно для отладки) - pool_size: количество постоянных соединений в пуле (по умолчанию 5) 
- ***max_overflow***: сколько дополнительных соединений можно создать при пиковой нагрузке (по умолчанию 10) """

```python
# ============================================================================
# 1. AsyncEngine - Движок для асинхронной работы с БД
# ============================================================================
# AsyncEngine управляет пулом соединений к базе данных.
# Создаётся ОДИН РАЗ при старте приложения и живёт всё время работы.
# ============================================================================

from sqlalchemy.ext.asyncio import AsyncEngine, create_async_engine


def make_engine(
    url: str,
    *,
    echo: bool,
    pool_size: int | None = None,
    max_overflow: int | None = None,
) -> AsyncEngine:
    """
    
    Параметры движка:
    -----------------
    pool_pre_ping
    echo
    max_overflow

        
        📊 Рекомендации:
           - Обычно ставят равным pool_size или в 2 раза больше
           - Если pool_size=20, то max_overflow=20 или 40
        
        💡 Формула максимальных соединений: pool_size + max_overflow
           Пример: pool_size=20, max_overflow=20 → максимум 40 соединений
    """
    kwargs: dict[str, object] = {
        "pool_pre_ping": True,  # Проверка соединения перед использованием
        "echo": echo,           # Логирование SQL
    }
    
    # Настраиваем размер пула только если указано явно
    if pool_size is not None:
        kwargs["pool_size"] = pool_size
    if max_overflow is not None:
        kwargs["max_overflow"] = max_overflow
    
    return create_async_engine(url, **kwargs)


```

# ============================================================================ # ПРИМЕРЫ ИСПОЛЬЗОВАНИЯ # ============================================================================

```python
# Пример 1: Минимальная настройка для development
# -----------------------------------------------------------------------------
engine_dev = make_engine(
    url="postgresql+asyncpg://user:password@localhost:5432/mydb",
    echo=True,  # Видим все SQL-запросы в консоли
)

# Пример 2: Production настройка с настройкой пула
# -----------------------------------------------------------------------------
engine_prod = make_engine(
    url="postgresql+asyncpg://user:password@db.example.com:5432/mydb",
    echo=False,           # Не логируем SQL (производительность)
    pool_size=20,         # 20 постоянных соединений
    max_overflow=30,      # + до 30 временных при пиках = max 50 соединений
)

# Пример 3: Высоконагруженное приложение
# -----------------------------------------------------------------------------
engine_highload = make_engine(
    url="postgresql+asyncpg://user:password@db.example.com:5432/mydb",
    echo=False,
    pool_size=50,         # 50 постоянных соединений
    max_overflow=50,      # + до 50 временных = max 100 соединений
)

# Пример 4: Микросервис с малой нагрузкой
# -----------------------------------------------------------------------------
engine_micro = make_engine(
    url="postgresql+asyncpg://user:password@localhost:5432/microservice_db",
    echo=False,
    pool_size=5,          # Всего 5 соединений достаточно
    max_overflow=5,       # + до 5 временных = max 10
)


# ============================================================================
# ВАЖНЫЕ МОМЕНТЫ ПРИ РАБОТЕ С AsyncEngine
# ============================================================================

async def example_engine_lifecycle():
    """Пример жизненного цикла движка в приложении."""
    
    # 1. Создание движка (обычно при старте приложения)
    engine = make_engine(
        url="postgresql+asyncpg://user:password@localhost:5432/mydb",
        echo=True,
        pool_size=10,
        max_overflow=10,
    )
    
    # 2. Использование движка (например, для создания сессий)
    # ... работа приложения ...
    
    # 3. Закрытие движка (обязательно при остановке приложения!)
    await engine.dispose()
    # ⚠️ dispose() закрывает все соединения в пуле
    # Без этого соединения останутся висеть на сервере БД!


# ============================================================================
# ЧАСТЫЕ ОШИБКИ И КАК ИХ ИЗБЕЖАТЬ
# ============================================================================

# ❌ ОШИБКА 1: Создание нового движка на каждый запрос
# async def wrong_approach():
#     engine = make_engine(...)  # НЕ ДЕЛАЙ ТАК!
#     # Это создаст новый пул соединений на каждый запрос = утечка памяти

# ✅ ПРАВИЛЬНО: Создай движок ОДИН РАЗ при старте приложения
# engine = make_engine(...)  # В глобальной области или в provider

# ❌ ОШИБКА 2: Забыть вызвать dispose() при остановке
# Соединения останутся открытыми на сервере БД

# ✅ ПРАВИЛЬНО: Всегда используй try/finally или lifespan контекст
# try:
#     # работа приложения
# finally:
#     await engine.dispose()

# ❌ ОШИБКА 3: Слишком большой pool_size
# pool_size=1000  # Это убьёт сервер БД!

# ✅ ПРАВИЛЬНО: Начни с малых значений и увеличивай по мониторингу
# pool_size=20, max_overflow=20  # Достаточно для большинства приложений


# ============================================================================
# ПОДБОР ПРАВИЛЬНЫХ ЗНАЧЕНИЙ pool_size
# ============================================================================

"""
🎯 КАК ВЫБРАТЬ ПРАВИЛЬНЫЙ pool_size:

1. Начни с малых значений:
   - Development: pool_size=2-5
   - Production: pool_size=10-20

2. Мониторь метрики:
   - Сколько соединений используется в среднем
   - Сколько соединений используется в пиковые моменты
   - Время ожидания соединения из пула

3. Увеличивай постепенно:
   - Если видишь много ожиданий → увеличь pool_size
   - Если соединения почти не используются → уменьши

4. Учитывай ограничения PostgreSQL:
   - По умолчанию PostgreSQL допускает max_connections=100
   - Оставь запас для других сервисов и мониторинга
   - Если у тебя 3 сервиса, не ставь pool_size=50 в каждом!

💡 ФОРМУЛА: pool_size ≤ (max_connections * 0.8) / количество_сервисов
   Пример: max_connections=100, 2 сервиса → pool_size ≤ 40 на сервис
"""
```



# ============================================================================ # Sync Engine для SQLAdmin - Полный рабочий пример # ============================================================================

# SQLAdmin требует синхронный движок, так как он не поддерживает async. # Создаём отдельный sync engine специально для admin панели. # ============================================================================

```python
from typing import Any

from fastapi import FastAPI
from sqlalchemy import Engine, create_engine
from sqlalchemy.ext.asyncio import AsyncEngine, AsyncSession, async_sessionmaker
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column
from sqladmin import Admin, ModelView

from dishka import Provider, Scope, provide
from dishka.integrations.fastapi import FromDishka, setup_dishka
from dishka import make_async_container


# ============================================================================
# 1. МОДЕЛИ БД (Пример)
# ============================================================================

class Base(DeclarativeBase):
    """Базовый класс для всех моделей."""
    pass


class User(Base):
    """Модель пользователя."""
    __tablename__ = "users"
    
    id: Mapped[int] = mapped_column(primary_key=True)
    username: Mapped[str] = mapped_column(unique=True)
    email: Mapped[str]
    is_active: Mapped[bool] = mapped_column(default=True)


class Post(Base):
    """Модель поста."""
    __tablename__ = "posts"
    
    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str]
    content: Mapped[str]
    user_id: Mapped[int]


# ============================================================================
# 2. SETTINGS (Упрощённая версия)
# ============================================================================

from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    """Настройки приложения."""
    
    # Async подключение (для основного приложения)
    DATABASE_URL: str = "postgresql+asyncpg://user:pass@localhost:5432/mydb"
    
    # Sync подключение (для SQLAdmin)
    SYNC_DATABASE_URL: str | None = None
    SYNC_DB_DRIVER: str = "postgresql+psycopg2"
    
    # Компоненты подключения
    DB_HOST: str = "localhost"
    DB_PORT: int = 5432
    DB_USER: str = "user"
    DB_PASSWORD: str = "pass"
    DB_NAME: str = "mydb"
    
    # Настройки пула
    DB_POOL_SIZE: int = 10
    DB_MAX_OVERFLOW: int = 10
    
    DEBUG: bool = True

    def get_sync_database_url(self) -> str:
        """
        Получает sync database URL для SQLAdmin.
        
        Логика:
        1. Если SYNC_DATABASE_URL указан → используем его
        2. Иначе собираем из компонентов с SYNC_DB_DRIVER
        """
        if self.SYNC_DATABASE_URL:
            return self.SYNC_DATABASE_URL
        
        # Собираем из компонентов
        from urllib.parse import quote_plus
        safe_user = quote_plus(self.DB_USER)
        safe_pass = quote_plus(self.DB_PASSWORD)
        
        return (
            f"{self.SYNC_DB_DRIVER}://{safe_user}:{safe_pass}"
            f"@{self.DB_HOST}:{self.DB_PORT}/{self.DB_NAME}"
        )


# ============================================================================
# 3. PROVIDER С SYNC ENGINE
# ============================================================================

class DBProvider(Provider):
    """Провайдер БД с поддержкой sync и async."""

    # Async engine для основного приложения
    @provide(scope=Scope.APP)
    async def async_engine(self, settings: Settings) -> AsyncEngine:
        """Async engine для FastAPI эндпоинтов."""
        from sqlalchemy.ext.asyncio import create_async_engine
        
        engine = create_async_engine(
            settings.DATABASE_URL,
            echo=settings.DEBUG,
            pool_pre_ping=True,
            pool_size=settings.DB_POOL_SIZE,
            max_overflow=settings.DB_MAX_OVERFLOW,
        )
        
        try:
            yield engine
        finally:
            await engine.dispose()

    @provide(scope=Scope.APP)
    def session_factory(self, engine: AsyncEngine) -> async_sessionmaker[AsyncSession]:
        """Фабрика async сессий."""
        return async_sessionmaker(
            bind=engine,
            expire_on_commit=False,
        )

    @provide(scope=Scope.REQUEST)
    async def session(
        self, factory: async_sessionmaker[AsyncSession]
    ) -> AsyncSession:
        """Async сессия для каждого запроса."""
        async with factory() as session:
            yield session

    # Sync engine для SQLAdmin
    @provide(scope=Scope.APP)
    def sync_engine(self, settings: Settings) -> Engine:
        """
        Sync engine специально для SQLAdmin.
        
        ⚠️ ВАЖНО:
        - SQLAdmin не поддерживает async
        - Создаём отдельный пул соединений для admin
        - Используем sync драйвер (postgresql+psycopg2)
        
        Raises:
            ValueError: Если не удалось получить sync URL
        """
        sync_url = settings.get_sync_database_url()
        
        if not sync_url:
            raise ValueError(
                "No sync database URL available. "
                "Set SYNC_DATABASE_URL or SYNC_DB_DRIVER with DB_HOST/DB_USER/DB_PASSWORD/DB_NAME"
            )
        
        # Создаём sync engine
        engine = create_engine(
            sync_url,
            echo=settings.DEBUG,           # Логируем SQL в debug режиме
            pool_pre_ping=True,            # Проверяем соединение перед использованием
            pool_size=settings.DB_POOL_SIZE,
            max_overflow=settings.DB_MAX_OVERFLOW,
        )
        
        return engine
        # Примечание: Для sync engine не нужен dispose() в Provider,
        # так как он не async и будет закрыт автоматически при остановке приложения


# ============================================================================
# 4. SQLADMIN MODEL VIEWS
# ============================================================================

class UserAdmin(ModelView, model=User):
    """Admin view для модели User."""
    
    # Настройка отображения в админке
    column_list = [User.id, User.username, User.email, User.is_active]
    column_searchable_list = [User.username, User.email]
    column_sortable_list = [User.id, User.username]
    
    # Настройка форм
    form_columns = [User.username, User.email, User.is_active]
    
    # Отображаемое название
    name = "User"
    name_plural = "Users"
    icon = "fa-solid fa-user"


class PostAdmin(ModelView, model=Post):
    """Admin view для модели Post."""
    
    column_list = [Post.id, Post.title, Post.user_id]
    column_searchable_list = [Post.title, Post.content]
    
    form_columns = [Post.title, Post.content, Post.user_id]
    
    name = "Post"
    name_plural = "Posts"
    icon = "fa-solid fa-newspaper"


# ============================================================================
# 5. СОЗДАНИЕ FASTAPI ПРИЛОЖЕНИЯ
# ============================================================================

def create_app() -> FastAPI:
    """
    Создаёт FastAPI приложение с настроенным SQLAdmin.
    
    Шаги:
    1. Создаём FastAPI app
    2. Настраиваем Dishka DI
    3. Получаем sync_engine из контейнера
    4. Создаём SQLAdmin с sync_engine
    5. Регистрируем ModelView'ы
    """
    app = FastAPI(title="My App with SQLAdmin")
    
    # Создаём контейнер Dishka
    container = make_async_container(
        DBProvider(),
    )
    
    # Интегрируем Dishka с FastAPI
    setup_dishka(container, app)
    
    # ⚡ ВАЖНО: Получаем sync_engine из контейнера
    # Dishka создаст его через DBProvider.sync_engine()
    sync_engine = container.get(Engine)
    
    # Создаём SQLAdmin с sync engine
    admin = Admin(
        app,
        sync_engine,
        title="My App Admin",
        base_url="/admin",  # Admin будет доступен на /admin
    )
    
    # Регистрируем ModelView'ы
    admin.add_view(UserAdmin)
    admin.add_view(PostAdmin)
    
    return app


# ============================================================================
# 6. ПРИМЕР API ЭНДПОИНТОВ (используют async)
# ============================================================================

from fastapi import HTTPException
from sqlalchemy import select

app = create_app()


@app.get("/users")
async def list_users(session: FromDishka[AsyncSession]):
    """
    Список пользователей через async session.
    
    Этот эндпоинт использует async подключение к БД.
    """
    stmt = select(User)
    result = await session.execute(stmt)
    users = result.scalars().all()
    
    return [
        {"id": u.id, "username": u.username, "email": u.email}
        for u in users
    ]


@app.post("/users")
async def create_user(
    username: str,
    email: str,
    session: FromDishka[AsyncSession],
):
    """
    Создание пользователя через async session.
    """
    user = User(username=username, email=email)
    session.add(user)
    await session.commit()
    
    return {"id": user.id, "username": user.username, "email": user.email}


@app.get("/users/{user_id}")
async def get_user(user_id: int, session: FromDishka[AsyncSession]):
    """Получение пользователя по ID."""
    stmt = select(User).where(User.id == user_id)
    result = await session.execute(stmt)
    user = result.scalar_one_or_none()
    
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    
    return {"id": user.id, "username": user.username, "email": user.email}


# ============================================================================
# 7. ЗАПУСК ПРИЛОЖЕНИЯ
# ============================================================================

if __name__ == "__main__":
    import uvicorn
    
    # Запускаем FastAPI
    uvicorn.run(
        app,
        host="0.0.0.0",
        port=8000,
        reload=True,  # Auto-reload в development
    )
    
    # После запуска:
    # - API доступен на http://localhost:8000
    # - API docs на http://localhost:8000/docs
    # - SQLAdmin на http://localhost:8000/admin


# ============================================================================
# 8. КОНФИГУРАЦИЯ ДЛЯ РАЗНЫХ СЦЕНАРИЕВ
# ============================================================================

"""
СЦЕНАРИЙ 1: Простая настройка (одна БД для всего)
--------------------------------------------------
.env:
    DATABASE_URL=postgresql+asyncpg://user:pass@localhost:5432/mydb
    SYNC_DB_DRIVER=postgresql+psycopg2
    DB_HOST=localhost
    DB_PORT=5432
    DB_USER=user
    DB_PASSWORD=pass
    DB_NAME=mydb

Результат:
- API использует postgresql+asyncpg (async)
- SQLAdmin использует postgresql+psycopg2 (sync)
- Оба подключаются к одной БД через разные драйверы


СЦЕНАРИЙ 2: Разные URL для async и sync
----------------------------------------
.env:
    DATABASE_URL=postgresql+asyncpg://user:pass@master-db:5432/mydb
    SYNC_DATABASE_URL=postgresql+psycopg2://user:pass@replica-db:5432/mydb

Результат:
- API работает с master (read/write)
- SQLAdmin работает с replica (read-only)
- Снижается нагрузка на master БД


СЦЕНАРИЙ 3: PgBouncer для sync и async
---------------------------------------
.env:
    DATABASE_URL=postgresql+asyncpg://user:pass@pgbouncer:6432/mydb?pool_mode=session
    SYNC_DATABASE_URL=postgresql://user:pass@pgbouncer:6432/mydb?pool_mode=transaction

Результат:
- API через PgBouncer в session mode (для async)
- SQLAdmin через PgBouncer в transaction mode (для sync)
- PgBouncer управляет всеми соединениями к PostgreSQL


СЦЕНАРИЙ 4: Production с Docker secrets
----------------------------------------
Docker secrets:
    /run/secrets/db_password
    /run/secrets/db_host

Environment:
    DB_USER=myapp_user
    DB_NAME=myapp_prod
    DB_PORT=5432
    SYNC_DB_DRIVER=postgresql+psycopg2

Результат:
- Пароль загружается из Docker secret
- URL собирается автоматически
- Безопасная конфигурация для production
"""


# ============================================================================
# ЧАСТЫЕ ВОПРОСЫ И РЕШЕНИЯ
# ============================================================================

"""
❓ Q: Почему нужен отдельный sync engine?
💡 A: SQLAdmin построен на Flask-Admin, который полностью синхронный.
      Async engine не будет работать с SQLAdmin.

❓ Q: Можно ли использовать один engine для async и sync?
💡 A: Нет. AsyncEngine нельзя использовать в sync коде, и наоборот.
      Нужны два отдельных engine с разными драйверами.

❓ Q: Не будет ли дублирования соединений?
💡 A: Да, будет два отдельных пула. Но это нормально:
      - Async пул для API (большой, например 20 соединений)
      - Sync пул для Admin (малый, например 2-5 соединений)
      - В сумме всё равно меньше max_connections PostgreSQL

❓ Q: Можно ли использовать одну БД для async и sync?
💡 A: Да! Это стандартный подход. Разные драйверы, одна БД.

❓ Q: А если у меня SQLite?
💡 A: Принцип тот же:
      - Async: sqlite+aiosqlite:///./mydb.db
      - Sync: sqlite:///./mydb.db

❓ Q: Нужно ли настраивать разные pool_size?
💡 A: Необязательно, но рекомендуется:
      - Async pool (API): больше (10-50)
      - Sync pool (Admin): меньше (2-5)
      Admin обычно использует мало соединений.

❓ Q: Можно ли использовать async_engine в SQLAdmin?
💡 A: Нет, SQLAdmin не поддерживает async. Только sync engine.

❓ Q: А если я не использую SQLAdmin?
💡 A: Тогда sync_engine не нужен! Используй только async_engine.
      Sync нужен только для библиотек, которые не поддерживают async.
"""


# ============================================================================
# МОНИТОРИНГ И ОТЛАДКА
# ============================================================================

"""
ЛОГИРОВАНИЕ SQL:

1. В development включи echo=True:
   engine = create_engine(url, echo=True)
   # Будут видны все SQL запросы в консоли

2. Логирование в файл:
   import logging
   logging.basicConfig()
   logging.getLogger('sqlalchemy.engine').setLevel(logging.INFO)

МОНИТОРИНГ ПУЛОВ:

# Async engine
print(f"Async pool size: {async_engine.pool.size()}")
print(f"Async checked out: {async_engine.pool.checkedout()}")

# Sync engine
print(f"Sync pool size: {sync_engine.pool.size()}")
print(f"Sync checked out: {sync_engine.pool.checkedout()}")

HEALTH CHECK для обоих движков:

@app.get("/health")
async def health_check(session: FromDishka[AsyncSession]):
    # Проверяем async подключение
    await session.execute(text("SELECT 1"))
    return {"async": "ok", "sync": "ok"}

# Для sync engine можно добавить отдельный эндпоинт
# или проверить через SQLAdmin
"""
```
