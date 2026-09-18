\# 🧱 Docker Compose — Итоговый пример (FastAPI + Postgres + Redis)

Связано: [[00 MOC-Docker]] · [[01 Docker-Compose]] · [[08-Cheat-Sheet]] · [[02-Compose-File-Structure]] · [[03-Services-Volumes-Networks-Top-Level]] · [[04-Image-Build-ContainerName]] · [[05-Ports-Expose-Networks-Service]] · [[06-Volumes-Environment-EnvFile-Service]] · [[07-DependsOn-Restart-Command]]

Собираем всё пройденное в один рабочий проект: своё приложение (`build`), готовые сервисы (`image`), сети, тома, healthcheck-зависимости, секреты.

---

## 📖 Определение

Мини-проект из трёх сервисов:
- **`fastapi`** — своё приложение, собирается из `Dockerfile`.
- **`db`** — Postgres, готовый образ, с постоянным хранилищем.
- **`redis`** — Redis, готовый образ, для кэша.

`fastapi` стартует только после того, как `db` и `redis` реально готовы принимать соединения (не просто "контейнер запустился").

---

## 💡 Итоговый `docker-compose.yml`

```yaml
services:
  fastapi:
    build: .
    ports:
      - "8000:8000"
    env_file:
      - .env
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    restart: unless-stopped
    networks:
      - backend

  db:
    image: postgres:16
    restart: unless-stopped
    environment:
      - POSTGRES_DB=postgres
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 3s
      retries: 3
      start_period: 2s
    networks:
      - backend

  redis:
    image: redis:alpine
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 10s
      retries: 3
      start_period: 5s
    networks:
      - backend

volumes:
  postgres_data:

networks:
  backend:
```

**Рядом — `Dockerfile` (для `fastapi`):**

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["gunicorn", "app:app", "--bind", "0.0.0.0:8000"]
```

**И `.env` (секреты, не в git):**
```
DATABASE_URL=postgresql://postgres:postgres@db:5432/postgres
REDIS_URL=redis://redis:6379/0
```

---

## 🧩 Разбор решений (почему именно так)

| Решение                                                                  | Почему                                                                                                                                                                            |
| ------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `fastapi` — `build: .`, не `image`                                       | своего готового образа нет — собираем из своего Dockerfile ([[04-Image-Build-ContainerName]])                                                                                     |
| `db`/`redis` порты **не проброшены наружу** (`ports` только у `fastapi`) | им не нужен доступ снаружи Docker, только от `fastapi` — доступ идёт через общую сеть `backend` ([[05-Ports-Expose-Networks-Service]])                                            |
| `depends_on` с `condition: service_healthy`                              | без этого `fastapi` мог бы стартовать раньше, чем Postgres реально готов принимать запросы, и упасть на первом подключении ([[07-DependsOn-Restart-Command]])                     |
| `env_file` у `fastapi`, `environment` у `db`                             | у `db` — не секретные дефолтные значения для локальной разработки; в реальном проекте и `db`, и `fastapi` стоило бы держать в `.env` ([[06-Volumes-Environment-EnvFile-Service]]) |
| `postgres_data` — named volume                                           | данные Postgres должны пережить пересборку контейнера ([[06-Volumes-Environment-EnvFile-Service]])                                                                                |
| Единая сеть `backend` для всех трёх                                      | они и так должны видеть друг друга по имени сервиса (`db`, `redis` в connection string) ([[05-Ports-Expose-Networks-Service]])                                                    |
| `restart: unless-stopped` везде                                          | все три — долгоживущие сервисы, должны переживать падения и перезагрузку хоста ([[07-DependsOn-Restart-Command]])                                                                 |
| Без `version:` в начале файла                                            | поле устарело (obsolete), современный Compose сам определяет формат по установленной версии Docker                                                                                |

---

## ❌ Ошибки из твоей первой попытки (для памяти)

1. `ports`, `command`, `depends_on` стояли не внутри `fastapi:`, а на одном уровне с ним → Compose воспринял их как отдельные (невалидные) сервисы.
2. `depends_on` с `condition` писался через дефис (`- db:`) — это синтаксис списка, а расширенная форма требует словаря без дефисов.
3. `environment` смешивал стиль словаря (`KEY: value`) и списка (`- KEY: value`) в одной строке — нужно выбрать один стиль.
4. `volumes: /var/lib/postgres_data` — строка вместо списка, плюс неверный путь (нужно `/var/lib/postgresql/data`) и не был объявлен volume наверху.
5. `image: fastapi` — такого образа не существует, для своего приложения нужен `build`, а не `image`.

---

## 🖥️ Команды для запуска и проверки

```bash
docker compose up --build          # собрать fastapi и поднять весь стек
docker compose ps                   # проверить, что все сервисы healthy
docker compose logs -f fastapi       # смотреть логи приложения
docker compose exec db psql -U postgres   # зайти в БД руками
docker compose down                  # остановить (volume останется)
docker compose down -v                # остановить и удалить данные тоже
```

---

## 📌 Summary

Итоговый файл объединяет всё пройденное: `build` для своего кода, `image` для готовых сервисов, `ports` только там, где нужен внешний доступ, изоляцию через общую `networks`, `depends_on` + `healthcheck` для настоящей готовности (а не просто порядка старта), `env_file`/`environment` для конфигурации, `volumes` для постоянных данных БД, и `restart: unless-stopped` для устойчивости всех долгоживущих сервисов.
