---
tags:
  - fastapi
  - docker
  - production
  - lvl/middle+
date: {{date}}
---

# FastAPI + Docker — Production Guide

## Зачем нужен Docker

- Воспроизводимое окружение — работает везде одинаково
- Одинаковый запуск на dev / staging / prod
- Изоляция зависимостей — нет конфликтов между проектами
- Удобный деплой и горизонтальное масштабирование

---

## Базовый Dockerfile

> [!warning] Порядок слоёв критичен
> Docker кешируeт каждый слой. Если `COPY . .` идёт до `pip install` — любое изменение кода инвалидирует кеш и pip переустанавливает всё заново. Это может добавить 2–5 минут к каждой сборке.

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# 1. Сначала только requirements — Docker кешируeт этот слой
# Если код изменился, но зависимости нет — pip не переустанавливается
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 2. Только потом копируем код
COPY . .

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## Production запуск: Gunicorn + UvicornWorker

> [!danger] НЕ запускать просто `uvicorn` в production
> Он однопоточный и не управляет воркерами.

Почему gunicorn:
- Управляет воркерами и перезапускает упавшие
- Лучше справляется с нагрузкой
- Корректный graceful shutdown по SIGTERM
- Стабильнее в проде

```bash
gunicorn \
  -k uvicorn.workers.UvicornWorker \
  -w 4 \
  --bind 0.0.0.0:8000 \
  --timeout 120 \           # воркер убивается, если завис
  --graceful-timeout 30 \   # время на завершение запросов при shutdown
  --keep-alive 5 \          # keep-alive для соединений
  --access-logfile - \      # логи в stdout (важно для Docker)
  --error-logfile - \
  app.main:app
```

В `Dockerfile`:

```dockerfile
CMD ["gunicorn", "-k", "uvicorn.workers.UvicornWorker",
     "-w", "4",
     "--bind", "0.0.0.0:8000",
     "--timeout", "120",
     "--graceful-timeout", "30",
     "--access-logfile", "-",
     "app.main:app"]
```

### Workers — формула

```python
workers = CPU_cores * 2 + 1

# 2 CPU  ->  5 workers
# 4 CPU  ->  9 workers
# 8 CPU  -> 17 workers  (но обычно ограничивают 8–12)
```

> [!tip] Для IO-heavy приложений (FastAPI с async) можно взять меньше воркеров — async хорошо справляется с конкурентностью внутри одного воркера.

---

## Multi-stage build

> [!warning] Распространённая ошибка
> `pip install --user` кладёт пакеты в `/root/.local`. При переключении на non-root пользователя путь ломается. Используй `--prefix=/install`.

```dockerfile
FROM python:3.11-slim AS builder

WORKDIR /app
COPY requirements.txt .

# --prefix=/install кладёт всё в /install — не зависит от пользователя
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# --- Production stage ---
FROM python:3.11-slim

WORKDIR /app

# Копируем только установленные пакеты, без pip и сборочных инструментов
COPY --from=builder /install /usr/local
COPY . .

# Non-root user (безопасность)
RUN useradd -m appuser && chown -R appuser:appuser /app
USER appuser

EXPOSE 8000

CMD ["gunicorn", "-k", "uvicorn.workers.UvicornWorker",
     "-w", "4", "--bind", "0.0.0.0:8000",
     "--timeout", "120", "--access-logfile", "-",
     "app.main:app"]
```

> [!tip] Multi-stage убирает из финального образа: `pip`, `setuptools`, `wheel`, `gcc`, `build-essential`. Экономия обычно 100–300 MB.

---

## Healthcheck — обязательно для production

Без healthcheck оркестраторы (Docker Compose, Kubernetes) не знают, жив ли контейнер. Трафик может идти на «мёртвый» контейнер.

```dockerfile
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:8000/health || exit 1
```

Эндпоинт в FastAPI:

```python
@app.get("/health")
async def health_check():
    return {"status": "ok"}

# Расширенный вариант (проверяет DB)
@app.get("/health")
async def health_check(db: AsyncSession = Depends(get_db)):
    try:
        await db.execute(text("SELECT 1"))
        return {"status": "ok", "db": "connected"}
    except Exception:
        raise HTTPException(status_code=503, detail="DB unavailable")
```

---

## ENV переменные: ARG vs ENV

| Параметр | Область действия                 | Виден в образе?    | Использование             |
| -------- | -------------------------------- | ------------------ | ------------------------- |
| `ARG`    | Только во время сборки           | Нет                | версии, теги, build-флаги |
| `ENV`    | В контейнере во время выполнения | Да (в метаданных!) | конфиг приложения         |

```dockerfile
# Build-time: не попадают в финальный образ
ARG BUILD_ENV=production
ARG APP_VERSION=1.0.0

# Runtime: нужны приложению, но НЕ секреты
ENV PYTHONUNBUFFERED=1          # корректный вывод логов
ENV PYTHONDONTWRITEBYTECODE=1   # не создавать .pyc файлы
ENV PYTHONPATH=/app

# НИКОГДА не делать так:
# ENV SECRET_KEY=mysecretkey123  <- секрет виден через docker inspect!

# Секреты — только через docker run -e или docker-compose secrets
```

---

## Graceful Shutdown и сигналы

Docker при остановке контейнера посылает `SIGTERM`, затем через 10 сек — `SIGKILL`. Gunicorn обрабатывает `SIGTERM` корректно, uvicorn — нет.

```bash
# Gunicorn обрабатывает сигналы:
# SIGTERM  -> graceful shutdown (ждёт --graceful-timeout секунд)
# SIGQUIT  -> graceful shutdown
# SIGHUP   -> reload конфига без остановки (zero-downtime reload)
# SIGUSR2  -> upgrade без downtime
```

В `docker-compose.yml` увеличить таймаут остановки:

```yaml
stop_grace_period: 30s
```

---

## Docker Compose для local dev

```yaml
version: "3.9"

services:
  api:
    build: .
    ports:
      - "8000:8000"
    env_file:
      - .env            # секреты из файла, не в docker-compose.yml
    environment:
      - PYTHONUNBUFFERED=1
    volumes:
      - .:/app          # hot reload для разработки
    depends_on:
      db:
        condition: service_healthy    # ждём пока DB готова
      redis:
        condition: service_started
    stop_grace_period: 30s
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user -d myapp"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    command: redis-server --maxmemory 256mb --maxmemory-policy allkeys-lru

volumes:
  postgres_data:
```

---

## .dockerignore

```
__pycache__/
*.pyc
*.pyo
.git/
.gitignore
.env
.env.*
venv/
.venv/
*.egg-info/
dist/
build/
.pytest_cache/
.mypy_cache/
htmlcov/
*.log
docker-compose*.yml
README.md
tests/
```

---

## Логирование в JSON для production

```bash
pip install python-json-logger
```

```python
import logging
from pythonjsonlogger import jsonlogger

def setup_logging():
    logger = logging.getLogger()
    handler = logging.StreamHandler()  # stdout -> Docker подхватит
    formatter = jsonlogger.JsonFormatter(
        fmt="%(asctime)s %(name)s %(levelname)s %(message)s"
    )
    handler.setFormatter(formatter)
    logger.addHandler(handler)
    logger.setLevel(logging.INFO)

# Вывод: {"asctime": "...", "name": "...", "levelname": "INFO", ...}
# Легко парсится в Grafana Loki, CloudWatch, ELK
```

---

## Best Practices

### Безопасность
- Не запускать от root — использовать `useradd` + `USER`
- Не хранить секреты в `ENV` в Dockerfile — видны через `docker inspect`
- Не использовать `latest` тег — фиксировать: `python:3.11.9-slim`
- Сканировать образ: `docker scout cves` или `trivy image myapp`

### Производительность
- `python:slim` вместо full образа (сокращает ~500 MB)
- Multi-stage build — убирает build-time зависимости
- Минимизировать слои — объединять `RUN` команды через `&&`
- `--no-cache-dir` в pip — не хранить кеш пакетов в образе

### Наблюдаемость
- Логи в `stdout/stderr` — Docker автоматически их собирает
- JSON-логи для prod — легче парсить в Loki / CloudWatch
- `HEALTHCHECK` — обязателен для оркестраторов
- `EXPOSE` — документирует порт (не публикует его)

---

## Частые ошибки

- ❌ Использовать `latest` тег — версия может сломать сборку в любой момент
- ❌ `COPY . .` до `pip install` — инвалидирует кеш при любом изменении кода
- ❌ Запускать `uvicorn` в проде — нет управления воркерами, нет graceful shutdown
- ❌ Хранить секреты в `ENV` в Dockerfile — видны через `docker inspect`
- ❌ `--user` при multi-stage build — путь `/root/.local` ломается при `USER appuser`
- ❌ Нет `healthcheck` — оркестратор не знает, жив ли контейнер
- ❌ Огромные образы 1GB+ — включать всё подряд вместо multi-stage
- ❌ Не использовать `.dockerignore` — `.git` и `venv` попадают в образ

---

## Итог

| Компонент | Ключевое решение |
|-----------|-----------------|
| Base image | `python:3.11-slim` (не `latest`, не full) |
| Process manager | Gunicorn + UvicornWorker (не просто uvicorn) |
| Workers | `CPU * 2 + 1` (с учётом async-нагрузки) |
| Build | Multi-stage с `--prefix=/install` |
| Security | Non-root user + секреты не в образе |
| Observability | Healthcheck + JSON-логи в stdout |
| Local dev | docker-compose + `depends_on` + healthcheck |

> [!success] Docker = стандарт для production FastAPI приложений
> Правильный `Dockerfile` = стабильность + безопасность + скорость деплоя
