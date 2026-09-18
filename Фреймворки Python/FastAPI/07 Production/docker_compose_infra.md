---
tags:
  - fastapi
  - docker
  - docker-compose
  - infra
  - lvl/middle+
date: {{date}}
---
# Docker Compose для локальной инфраструктуры

## Зачем нужен

Docker Compose позволяет поднять всю инфраструктуру одной командой:

- FastAPI приложение
- PostgreSQL
- Redis
- Celery worker, Nginx, и другие сервисы

> [!success] Один файл → вся система воспроизводима на любой машине
> Решает проблему "works on my machine"

---

## Базовая структура

```yaml
version: "3.9"

services:
  app:
    build: .
    ports:
      - "8000:8000"
    depends_on:
      - db
      - redis
    env_file:
      - .env

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine

volumes:
  postgres_data:
```

---

## Networking

Все сервисы в одной сети по умолчанию — обращаться по имени сервиса:

```bash
# В .env файле
DATABASE_URL=postgresql://user:password@db:5432/app
REDIS_URL=redis://redis:6379
```

> [!danger] Никогда не использовать `localhost` внутри контейнера
> `localhost` — это сам контейнер, а не хост-машина и не другой сервис.

### Явные сети (изоляция)

Для middle+ важно уметь изолировать сервисы через явные сети:

```yaml
services:
  app:
    networks:
      - frontend   # доступен снаружи
      - backend    # видит db и redis

  db:
    networks:
      - backend    # недоступен снаружи напрямую

  redis:
    networks:
      - backend

networks:
  frontend:
  backend:
```

> [!tip] Изоляция через сети — хорошая практика даже в dev. DB и Redis не должны быть доступны снаружи compose-стека.

---

## depends_on ≠ готовность

> [!warning] Критичный нюанс
> `depends_on` гарантирует только **порядок запуска**, а не готовность сервиса.

```yaml
# ❌ Только порядок запуска — DB может ещё инициализироваться
depends_on:
  - db

# ✅ Ждём реальной готовности через healthcheck
depends_on:
  db:
    condition: service_healthy
  redis:
    condition: service_healthy
```

Без `condition: service_healthy` healthcheck на сервисе бесполезен для `depends_on`.

---

## Healthcheck — правильная настройка

```yaml
services:
  app:
    build: .
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s   # время на старт до первой проверки

  db:
    image: postgres:15-alpine
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user -d app"]
      interval: 5s
      timeout: 5s
      retries: 5
      start_period: 10s

  redis:
    image: redis:7-alpine
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
```

| Параметр       | Описание                      |
| -------------- | ----------------------------- |
| `interval`     | Как часто проверять           |
| `timeout`      | Таймаут одной проверки        |
| `retries`      | Сколько неудач до `unhealthy` |
| `start_period` | Льготное время на старт       |

---

## Dev vs Prod конфиги

> [!warning] Не смешивать dev и prod в одном файле
> Разделяй через override-файлы — это стандартный подход.

### Структура файлов

```
docker-compose.yml          # базовый (общие сервисы)
docker-compose.override.yml # dev (применяется автоматически)
docker-compose.prod.yml     # prod (указывается явно)
```

### docker-compose.yml — базовый

```yaml
version: "3.9"

services:
  app:
    image: myapp:${APP_VERSION:-latest}
    env_file:
      - .env
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      retries: 5

volumes:
  postgres_data:
```

### docker-compose.override.yml — dev (автоматически)

```yaml
version: "3.9"

services:
  app:
    build: .           # собираем локально
    volumes:
      - .:/app         # hot reload — изменения кода без пересборки
    command: uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
    ports:
      - "8000:8000"
    environment:
      - DEBUG=true

  db:
    ports:
      - "5432:5432"    # доступ к DB напрямую из IDE/psql

  redis:
    ports:
      - "6379:6379"    # доступ к Redis напрямую
```

### docker-compose.prod.yml — prod (явно)

```yaml
version: "3.9"

services:
  app:
    restart: always
    command: gunicorn -k uvicorn.workers.UvicornWorker -w 4 --bind 0.0.0.0:8000 app.main:app
    ports:
      - "8000:8000"
    deploy:
      resources:
        limits:
          memory: 512m
          cpus: "1.0"

  db:
    restart: always
    deploy:
      resources:
        limits:
          memory: 1g
```

```bash
# Dev (override применяется автоматически):
docker compose up --build

# Prod:
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

---

## Resource Limits

> [!tip] Ограничивай ресурсы даже в dev — иначе один контейнер может съесть всю память.

```yaml
services:
  app:
    deploy:
      resources:
        limits:
          memory: 512m     # жёсткий лимит
          cpus: "1.0"
        reservations:
          memory: 256m     # гарантированный минимум
          cpus: "0.5"
```

---

## Volumes — типы

```yaml
services:
  app:
    volumes:
      - postgres_data:/var/lib/postgresql/data  # named volume — данные сохраняются
      - .:/app                                   # bind mount — для hot reload в dev
      - /app/__pycache__                         # анонимный — не монтировать кеш с хоста

  db:
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
    driver: local
```

| Тип          | Синтаксис                    | Использование              |
| ------------ | ---------------------------- | -------------------------- |
| Named volume | `postgres_data:/var/lib/...` | Данные БД, персистентность |
| Bind mount   | `.:/app`                     | Hot reload в dev           |
| Анонимный    | `/app/__pycache__`           | Изолировать папку от хоста |

---

## Полезные команды

```bash
# Запуск
docker compose up --build           # собрать и запустить
docker compose up -d --build        # в фоне
docker compose up --scale worker=3  # запустить 3 воркера

# Остановка
docker compose down                  # остановить
docker compose down -v               # остановить + удалить volumes (осторожно!)
docker compose down --remove-orphans # убрать устаревшие контейнеры

# Отладка
docker compose logs -f               # все логи
docker compose logs -f app           # логи одного сервиса
docker compose exec app bash         # зайти в контейнер
docker compose exec db psql -U user -d app  # psql напрямую

# Одноразовые команды (не запускает сервис, удаляет контейнер после)
docker compose run --rm app alembic upgrade head
docker compose run --rm app pytest

# Статус
docker compose ps                    # статус всех сервисов
docker compose top                   # процессы внутри контейнеров
```

---

## .env файл и безопасность

```bash
# .env (не коммитить в git!)
POSTGRES_DB=app
POSTGRES_USER=user
POSTGRES_PASSWORD=supersecretpassword
REDIS_URL=redis://redis:6379
SECRET_KEY=your-secret-key
DEBUG=false
```

```bash
# .env.example (коммитить — шаблон для команды)
POSTGRES_DB=app
POSTGRES_USER=user
POSTGRES_PASSWORD=            # заполнить локально
REDIS_URL=redis://redis:6379
SECRET_KEY=                   # заполнить локально
DEBUG=false
```

```gitignore
# .gitignore
.env
.env.local
.env.*.local
```

> [!danger] Никогда не хардкодить пароли в `docker-compose.yml`
> Файл попадёт в git — и пароли утекут. Всегда через `.env` + `env_file`.

---

## Анти-паттерны

- ❌ Использовать `localhost` вместо имени сервиса — сломается внутри контейнера
- ❌ `depends_on` без `condition: service_healthy` — app стартует раньше DB
- ❌ Нет `healthcheck` — оркестратор не знает о реальной готовности
- ❌ Хранить пароли в `docker-compose.yml` — утечка через git
- ❌ Нет volumes для DB — данные теряются при `docker compose down`
- ❌ Один контейнер на всё (app + db) — нарушает принцип одного процесса
- ❌ Смешивать dev и prod в одном файле — разные команды, порты, ресурсы
- ❌ Монтировать весь проект в prod — bind mount только для dev
- ❌ Нет resource limits — один контейнер может съесть всю память хоста

---

## Итог

| Компонент | Ключевое решение |
|---|---|
| Готовность сервисов | `depends_on` + `condition: service_healthy` |
| Dev/prod разделение | `override.yml` для dev, `prod.yml` явно |
| Hot reload | bind mount `.:/app` + `--reload` только в dev |
| Сети | явные `networks` для изоляции |
| Секреты | `.env` + `env_file`, никогда в `docker-compose.yml` |
| Ресурсы | `deploy.resources.limits` даже в dev |
| Команды | `run --rm` для миграций и тестов |

> [!success] Docker Compose = воспроизводимая локальная инфраструктура
> `depends_on` + `healthcheck` + `override.yml` — это то, что отличает middle от junior.
