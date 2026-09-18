---
tags:
  - fastapi
  - production
  - checklist
  - lvl/middle+
date: {{date}}
---

# Production Checklist — FastAPI

> [!success] Production-ready сервис = не только код, а вся система
> Этот чеклист — финальная проверка перед деплоем. Каждый пункт ссылается на детальную заметку.

---

## ⚙️ Конфигурация

- [ ] Конфиг через `pydantic-settings` — не хардкод, не `os.getenv` по всему коду
- [ ] `.env` файл локально, переменные окружения в prod
- [ ] Секреты вынесены — нет паролей и токенов в коде и git
- [ ] `.env` добавлен в `.gitignore`
- [ ] Есть `.env.example` с пустыми значениями для команды
- [ ] Разные конфиги для dev / staging / prod (`APP_ENV=production`)

```python
# ✅ Правильно
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    DATABASE_URL: str
    SECRET_KEY: str
    REDIS_URL: str = "redis://localhost:6379"
    DEBUG: bool = False
    LOG_LEVEL: str = "INFO"

    class Config:
        env_file = ".env"

settings = Settings()

# ❌ Неправильно
DATABASE_URL = "postgresql://user:password@localhost/app"  # хардкод
```

---

## 🐍 Приложение

- [ ] Нет blocking sync-кода в async handlers (`requests`, `time.sleep`, sync file I/O)
- [ ] Нет N+1 запросов — используется `selectinload` / `joinedload`
- [ ] HTTP клиенты — singleton через `lifespan`, не новый на каждый запрос
- [ ] Корректный `lifespan` — startup и shutdown обработаны
- [ ] CPU-bound задачи вынесены в `ProcessPoolExecutor` или Celery
- [ ] `BackgroundTasks` только для быстрых некритичных задач

```python
# ✅ lifespan — правильный lifecycle
from contextlib import asynccontextmanager
import httpx

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup
    app.state.http_client = httpx.AsyncClient(
        timeout=httpx.Timeout(10.0),
        limits=httpx.Limits(max_connections=100, max_keepalive_connections=20),
    )
    yield
    # Shutdown
    await app.state.http_client.aclose()

app = FastAPI(lifespan=lifespan)
```

---

## 🗄️ База данных

- [ ] Миграции через Alembic — нет `Base.metadata.create_all()` в prod
- [ ] Индексы на колонках в `WHERE`, `ORDER BY`, `JOIN`
- [ ] `pool_size` и `max_overflow` настроены явно
- [ ] `pool_pre_ping=True` — проверка живости соединений
- [ ] `pool_recycle` настроен (рекомендуется 1800 сек)
- [ ] Нет `SELECT *` — только нужные поля
- [ ] Медленные запросы проверены через `EXPLAIN ANALYZE`

```python
# ✅ Правильный connection pool
engine = create_async_engine(
    settings.DATABASE_URL,
    pool_size=10,           # workers * 2
    max_overflow=20,
    pool_timeout=30,
    pool_recycle=1800,
    pool_pre_ping=True,
    echo=False,             # True только для дебага
)
```

```bash
# Проверка медленных запросов
SELECT query, mean_exec_time, calls
FROM pg_stat_statements
WHERE mean_exec_time > 100
ORDER BY mean_exec_time DESC LIMIT 10;
```

---

## 🔌 API слой

- [ ] DTO через Pydantic схемы — ORM модели не возвращаются напрямую
- [ ] Валидация входных данных (Pydantic v2)
- [ ] Корректные HTTP статус-коды (201, 400, 404, 422, 500)
- [ ] Глобальный exception handler — нет неперехваченных исключений
- [ ] Пагинация — keyset вместо `OFFSET` на больших таблицах
- [ ] Версионирование API (`/api/v1/`)

```python
# ✅ Разделение ORM и схем
class UserORM(Base):
    __tablename__ = "users"
    id = Column(Integer, primary_key=True)
    email = Column(String)
    hashed_password = Column(String)   # никогда не должно уйти наружу

class UserResponse(BaseModel):         # только то, что можно отдать клиенту
    id: int
    email: str
    model_config = ConfigDict(from_attributes=True)

# ✅ Глобальный exception handler
@app.exception_handler(Exception)
async def global_exception_handler(request: Request, exc: Exception):
    logger.error("unhandled_exception", exc_info=True, path=request.url.path)
    return JSONResponse(status_code=500, content={"detail": "Internal server error"})
```

---

## 👁️ Observability

- [ ] Structured logging (JSON) — `structlog` или `python-json-logger`
- [ ] `request_id` через `contextvars` — есть во всех логах запроса
- [ ] Логирование времени ответа и статус-кода каждого запроса
- [ ] Метрики через Prometheus — latency, RPS, error rate
- [ ] `/health` — liveness (сервис жив?)
- [ ] `/ready` — readiness (DB и Redis доступны?)
- [ ] Трейсинг через OpenTelemetry (желательно)

```python
# ✅ Минимальный LoggingMiddleware
class LoggingMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        request_id = request.headers.get("X-Request-ID", str(uuid.uuid4()))
        structlog.contextvars.clear_contextvars()
        structlog.contextvars.bind_contextvars(request_id=request_id)

        start = time.perf_counter()
        response = await call_next(request)
        duration_ms = round((time.perf_counter() - start) * 1000, 2)

        logger.info("request_finished",
                    status_code=response.status_code,
                    duration_ms=duration_ms,
                    path=request.url.path)

        response.headers["X-Request-ID"] = request_id
        return response
```

---

## 🐳 Инфраструктура

- [ ] `Dockerfile` — multi-stage build, non-root user, `python:slim`
- [ ] `.dockerignore` — нет `.git`, `venv`, `.env`, `__pycache__`
- [ ] `HEALTHCHECK` в Dockerfile
- [ ] Gunicorn + UvicornWorker в prod (не просто `uvicorn`)
- [ ] `docker-compose.yml` — dev конфиг с hot reload
- [ ] `docker-compose.prod.yml` — prod конфиг с resource limits
- [ ] Nginx как reverse proxy — единственная точка входа
- [ ] HTTPS — TLS termination в Nginx, `ssl_protocols TLSv1.2 TLSv1.3`
- [ ] HTTP → HTTPS редирект
- [ ] `X-Forwarded-Proto` заголовок + `ProxyHeadersMiddleware` в FastAPI
- [ ] `expose` у app, а не `ports` — не торчит наружу мимо Nginx

```dockerfile
# ✅ Production Dockerfile (минимум)
FROM python:3.11-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

FROM python:3.11-slim
WORKDIR /app
COPY --from=builder /install /usr/local
COPY . .
RUN useradd -m appuser && chown -R appuser:appuser /app
USER appuser
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:8000/health || exit 1
CMD ["gunicorn", "-k", "uvicorn.workers.UvicornWorker", \
     "-w", "4", "--bind", "0.0.0.0:8000", \
     "--timeout", "120", "--access-logfile", "-", "app.main:app"]
```

---

## ⚡ Performance

- [ ] Количество workers = `CPU * 2 + 1`
- [ ] `--timeout` и `--graceful-timeout` настроены в Gunicorn
- [ ] Connection pool к БД настроен (`pool_size = workers * 2`)
- [ ] HTTP клиенты — singleton (не новый на каждый запрос)
- [ ] Кеш для дорогих и повторяемых запросов (Redis + TTL)
- [ ] Нет `OFFSET` пагинации на больших таблицах — keyset pagination
- [ ] Resource limits в docker-compose (`memory`, `cpus`)

```python
# ✅ Keyset pagination вместо OFFSET
@app.get("/posts")
async def get_posts(cursor: int | None = None, limit: int = 20, db=Depends(get_db)):
    query = select(Post).order_by(Post.id.desc()).limit(limit)
    if cursor:
        query = query.where(Post.id < cursor)
    result = await db.execute(query)
    posts = result.scalars().all()
    return {"posts": posts, "next_cursor": posts[-1].id if len(posts) == limit else None}
```

---

## 🧪 Тестирование

- [ ] Unit tests — сервисный слой с моками
- [ ] Integration tests — реальная тестовая БД
- [ ] `pytest-asyncio` для async тестов
- [ ] Фикстуры для DB — откат транзакции после каждого теста
- [ ] Тест `/health` и `/ready` эндпоинтов
- [ ] Тесты на граничные случаи — 404, 422, 500

```python
# ✅ Фикстура с откатом транзакции
@pytest_asyncio.fixture
async def db_session():
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
        async with AsyncSession(conn) as session:
            yield session
            await session.rollback()   # откат после каждого теста
```

---

## 🔒 Безопасность

- [ ] Нет секретов в коде, git истории, docker образе
- [ ] HTTPS везде — нет незашифрованного трафика
- [ ] CORS настроен явно — не `allow_origins=["*"]` в prod
- [ ] Rate limiting в Nginx (`limit_req_zone`)
- [ ] Non-root user в Docker контейнере
- [ ] Security headers в Nginx (`X-Frame-Options`, `HSTS`, `X-Content-Type-Options`)
- [ ] Старые TLS протоколы запрещены (`ssl_protocols TLSv1.2 TLSv1.3`)
- [ ] Пароли захешированы (bcrypt/argon2) — нет plain text в БД
- [ ] JWT токены с разумным TTL и refresh механизмом
- [ ] `docker inspect` не показывает секреты — нет `ENV SECRET_KEY=...` в Dockerfile

```python
# ✅ CORS — только нужные origins
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.ALLOWED_ORIGINS,  # ["https://example.com"]
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["*"],
)
```

---

## ❌ Анти-паттерны

- ❌ "Работает локально — значит ок" — dev и prod окружения разные
- ❌ Нет логов или `print` вместо structured logging
- ❌ Нет метрик — не знаешь о деградации пока не упало
- ❌ Один контейнер на всё (app + db + redis)
- ❌ `latest` тег в Docker — версия может сломать деплой
- ❌ Секреты в `docker-compose.yml` или Dockerfile
- ❌ `allow_origins=["*"]` в prod — открытый CORS
- ❌ `Base.metadata.create_all()` вместо Alembic миграций
- ❌ Нет `/ready` — k8s шлёт трафик до готовности DB
- ❌ Ручной деплой без CI/CD проверок

---

## 🔗 Связанные заметки

- [[FastAPI + Docker — Production Guide]]
- [[Docker Compose — локальная инфраструктура]]
- [[Nginx — Reverse Proxy для FastAPI]]
- [[Observability — Logs, Metrics, Tracing]]
- [[Performance Pitfalls — FastAPI]]

---

## Итог

| Область | Ключевые пункты |
|---|---|
| Конфигурация | `pydantic-settings`, `.env`, `.env.example` |
| Приложение | Нет sync I/O, N+1, singleton клиенты, `lifespan` |
| БД | Alembic, индексы, `pool_pre_ping`, нет `SELECT *` |
| API | DTO схемы, global exception handler, keyset pagination |
| Observability | JSON логи + `request_id` + Prometheus + `/ready` |
| Инфраструктура | Multi-stage Docker, Gunicorn, Nginx, HTTPS |
| Performance | Workers, pool, кеш, keyset pagination |
| Безопасность | CORS, rate limit, non-root, security headers |
