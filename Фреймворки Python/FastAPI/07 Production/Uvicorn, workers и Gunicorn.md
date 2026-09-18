---
tags:
  - fastapi
  - deployment
  - asgi
  - gunicorn
  - uvicorn
  - lvl/middle+
date: {{date}}
---

# Uvicorn, Gunicorn и Workers

## Что есть что

|              | Uvicorn                         | Gunicorn                                      |
| ------------ | ------------------------------- | --------------------------------------------- |
| **Роль**     | ASGI сервер — исполняет FastAPI | Process manager — управляет воркерами         |
| **Умеет**    | Обрабатывать async запросы      | Запускать, перезапускать, мониторить процессы |
| **Не умеет** | Управлять процессами            | Исполнять ASGI приложения напрямую            |

```
Gunicorn (master process)
  ├── UvicornWorker #1  →  FastAPI app  →  event loop
  ├── UvicornWorker #2  →  FastAPI app  →  event loop
  ├── UvicornWorker #3  →  FastAPI app  →  event loop
  └── UvicornWorker #4  →  FastAPI app  →  event loop
```

> [!warning] Только Uvicorn в production — не подходит
> Нет управления процессами: упал worker = упало всё приложение. Нет graceful reload, нет мониторинга.

---

## Workers — ключевые свойства

Каждый worker — **отдельный процесс**:

- Своя память (нет shared state между workers)
- Свой event loop
- Свой connection pool к БД
- Свой lifespan (startup/shutdown выполняются в каждом worker)

```
workers = N процессов = N независимых копий приложения
```

> [!danger] Критичный расчёт — DB connections
> ```
> total_db_connections = workers × pool_size
>
> # 4 workers × pool_size=10 = 40 соединений к Postgres
> # 8 workers × pool_size=10 = 80 соединений
> ```
> Postgres по умолчанию: `max_connections = 100`.
> При превышении — новые соединения падают с ошибкой. Всегда считать заранее.

---

## Сколько workers — формула и реальность

```python
# Классическая формула
workers = CPU_cores * 2 + 1

# 2 CPU  →  5 workers
# 4 CPU  →  9 workers
# 8 CPU  → 17 workers  (но обычно ограничивают 8–12)
```

### Формула — не универсальна

| Тип нагрузки                        | Рекомендация             | Почему                                               |
| ----------------------------------- | ------------------------ | ---------------------------------------------------- |
| I/O-heavy (FastAPI + async DB)      | `CPU * 2 + 1` или меньше | async хорошо держит конкурентность внутри worker     |
| CPU-heavy (ML inference, обработка) | = CPU cores              | Больше процессов чем ядер → context switching        |
| Мало RAM                            | Меньше workers           | Каждый worker = отдельный процесс = отдельная память |

> [!tip] Правило: сначала запусти с `CPU * 2 + 1`, потом нагрузочное тестирование (locust), потом подбирай.
> Без измерений — оптимизация вслепую.

### Расчёт памяти

```
memory_per_worker ≈ 200–500 MB  (зависит от приложения)

# 4 workers × 300 MB = 1.2 GB
# 8 workers × 300 MB = 2.4 GB

# Проверить реальное потребление:
docker stats
ps aux --sort=-%mem | grep gunicorn
```

---

## Запуск — CLI параметры

```bash
gunicorn \
  -k uvicorn.workers.UvicornWorker \   # worker class
  -w 4 \                               # количество workers
  --bind 0.0.0.0:8000 \               # адрес и порт
  --timeout 120 \                      # worker убивается если не ответил за N сек
  --graceful-timeout 30 \              # время на завершение текущих запросов при shutdown
  --keep-alive 5 \                     # keep-alive соединения (секунд)
  --max-requests 1000 \               # worker перезапускается после N запросов (против memory leak)
  --max-requests-jitter 100 \          # случайный разброс чтобы workers не рестартили одновременно
  --access-logfile - \                 # логи в stdout (важно для Docker)
  --error-logfile - \
  app.main:app
```

### Параметры — почему каждый важен

| Параметр                | Назначение                               | Если не настроен                               |
| ----------------------- | ---------------------------------------- | ---------------------------------------------- |
| `--timeout`             | Убивает зависший worker                  | Worker может висеть вечно                      |
| `--graceful-timeout`    | Время на завершение запросов при SIGTERM | Запросы могут оборваться                       |
| `--max-requests`        | Перезапуск против memory leak            | Память растёт бесконечно                       |
| `--max-requests-jitter` | Разброс рестартов                        | Все workers рестартуют одновременно → downtime |
| `--access-logfile -`    | Логи в stdout                            | Логи уходят в файл, Docker не видит            |

---

## gunicorn.conf.py — конфиг в файле

В prod лучше не передавать всё через CLI — используй конфиг-файл:

```python
# gunicorn.conf.py
import multiprocessing

# Workers
workers = multiprocessing.cpu_count() * 2 + 1
worker_class = "uvicorn.workers.UvicornWorker"
threads = 1  # для UvicornWorker threads не используются (async)

# Bind
bind = "0.0.0.0:8000"

# Timeouts
timeout = 120
graceful_timeout = 30
keepalive = 5

# Restart workers против memory leak
max_requests = 1000
max_requests_jitter = 100

# Logging
accesslog = "-"   # stdout
errorlog = "-"    # stdout
loglevel = "info"
access_log_format = '%(h)s %(l)s %(u)s %(t)s "%(r)s" %(s)s %(b)s "%(f)s" "%(a)s" %(D)s'

# Preload — загрузить приложение в master process до fork
# Плюс: экономия памяти (copy-on-write), быстрый старт workers
# Минус: lifespan не работает корректно при preload
preload_app = False
```

```dockerfile
# В Dockerfile
CMD ["gunicorn", "--config", "gunicorn.conf.py", "app.main:app"]
```

---

## Worker types — какой выбрать

```bash
# UvicornWorker — стандарт для FastAPI
-k uvicorn.workers.UvicornWorker

# UvicornH11Worker — использует h11 вместо httptools
# Чуть медленнее, но более строгий парсер HTTP
-k uvicorn.workers.UvicornH11Worker

# sync (Gunicorn default) — НЕ использовать с FastAPI
# async def handlers будут работать, но неправильно
-k sync
```

> [!warning] Gunicorn sync worker + FastAPI = проблема
> `async def` работать будет, но весь async код превращается в sync. Никогда не использовать `sync` worker с FastAPI.

---

## Сигналы — управление Gunicorn

```bash
kill -HUP  <master_pid>   # graceful reload — перезапускает workers по одному (zero-downtime)
kill -TERM <master_pid>   # graceful shutdown — ждёт завершения запросов (--graceful-timeout)
kill -QUIT <master_pid>   # graceful shutdown (аналог TERM)
kill -INT  <master_pid>   # быстрая остановка
kill -USR2 <master_pid>   # hot upgrade бинаря без downtime
kill -WINCH <master_pid>  # gracefully убить workers (master остаётся)
kill -TTIN <master_pid>   # добавить один worker
kill -TTOU <master_pid>   # убрать один worker
```

```bash
# Практика — graceful reload при деплое (zero-downtime)
# 1. Получить PID master процесса
cat /var/run/gunicorn.pid
# или
pgrep -f "gunicorn master"

# 2. Отправить SIGHUP
kill -HUP $(cat /var/run/gunicorn.pid)

# Gunicorn:
# - запускает новые workers с новым кодом
# - старые workers доделывают текущие запросы
# - старые workers завершаются
```

---

## lifespan и workers — важный нюанс

```python
# lifespan выполняется в КАЖДОМ worker отдельно
# Не в master process!

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Это выполняется 4 раза при 4 workers
    # Каждый worker создаёт своё соединение к Redis, свой HTTP клиент
    redis = await create_redis_pool()
    app.state.redis = redis

    logger.info("worker_started")  # увидишь 4 раза в логах
    yield

    await redis.close()
    logger.info("worker_stopped")  # увидишь 4 раза при shutdown

app = FastAPI(lifespan=lifespan)
```

> [!tip] Это нормально и правильно — каждый worker независим.
> Но помни: если в lifespan есть дорогие операции (прогрев ML модели) — они выполнятся N раз.
> В таком случае рассмотри `--preload` (загрузка до fork) или вынеси в отдельный процесс.

---

## Kubernetes — другой подход

```
# Bare metal / VM:
# Масштабирование через workers внутри одного пода
Gunicorn с 8 workers на одном сервере

# Kubernetes:
# Масштабирование через replicas — несколько pods
# Каждый pod = 1-2 workers

Pod #1: Gunicorn -w 2
Pod #2: Gunicorn -w 2
Pod #3: Gunicorn -w 2
        ↑
HPA (Horizontal Pod Autoscaler) — добавляет pods под нагрузкой
```

```yaml
# В Kubernetes — меньше workers, больше replicas
# Проще управлять ресурсами и масштабированием

# deployment.yaml
spec:
  replicas: 3
  containers:
    - name: app
      env:
        - name: WORKERS
          value: "2"   # 2 workers на pod, не 8
```

> [!tip] В k8s лучше `workers=2` и `replicas=4` чем `workers=8` и `replicas=1`.
> Так k8s может масштабировать плавно, и при падении пода теряется меньше.

---

## Диагностика — как понять что workers работают правильно

```bash
# Сколько workers запущено
ps aux | grep uvicorn

# Потребление памяти каждого worker
ps aux --sort=-%mem | grep -E "gunicorn|uvicorn"

# Статистика в реальном времени
docker stats <container_name>

# Логи конкретного worker (по PID)
docker logs <container> 2>&1 | grep "worker_id"
```

```python
# Добавить в lifespan для дебага
import os

@asynccontextmanager
async def lifespan(app: FastAPI):
    logger.info("worker_started", pid=os.getpid())
    yield
    logger.info("worker_stopped", pid=os.getpid())
```

---

## Анти-паттерны

- ❌ Только `uvicorn` в prod — нет process management, нет graceful restart
- ❌ Не считать `total_db_connections = workers × pool_size` — перегруз Postgres
- ❌ Workers "на глаз" без нагрузочного тестирования
- ❌ `sync` worker class с FastAPI — async деградирует до sync
- ❌ `--preload` при использовании lifespan — startup не выполняется корректно
- ❌ Игнорировать `--max-requests` — memory leak растёт бесконечно
- ❌ В Kubernetes — много workers вместо replicas — сложнее масштабировать

---

## Итог

| Параметр        | Рекомендация                                                     |
| --------------- | ---------------------------------------------------------------- |
| Worker class    | `uvicorn.workers.UvicornWorker`                                  |
| Количество      | `CPU * 2 + 1` → проверить нагрузочным тестом                     |
| DB connections  | `pool_size = workers * 2`, следить за `max_connections` Postgres |
| Memory          | `~200–500 MB` на worker, считать до деплоя                       |
| Конфиг          | `gunicorn.conf.py` а не длинный CLI                              |
| Graceful reload | `kill -HUP <pid>` — zero-downtime при деплое                     |
| Kubernetes      | Меньше workers, больше replicas                                  |
| Memory leak     | `--max-requests 1000 --max-requests-jitter 100`                  |

> [!success] Gunicorn + UvicornWorker = стандарт для FastAPI в production
> `total_db_connections = workers × pool_size` — считать всегда перед деплоем.
