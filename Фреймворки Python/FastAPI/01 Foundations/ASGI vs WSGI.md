# 1. Главная идея

> **Веб-сервер принимает HTTP-соединения, парсит протокол, управляет worker-процессами/потоками/event loop и передаёт запрос в Python-приложение через стандартизированный интерфейс (WSGI/ASGI).**


Для FastAPI важно понимать:

- **FastAPI = ASGI-приложение**
- **Uvicorn / Granian / Hypercorn = ASGI-сервер**
- **Gunicorn = process manager + WSGI-сервер, который может запускать ASGI через worker-класс**


# 2. Где заканчивается сервер и начинается приложение

## Веб-сервер отвечает за:

- приём TCP/HTTP соединений
- keep-alive
- таймауты
- SSL/TLS (иногда через reverse proxy)
- управление воркерами
- graceful restart
- backpressure / limits
- HTTP parsing
- WebSocket upgrade
- lifecycle процессов


## Приложение отвечает за:

- роутинг
- бизнес-логику
- валидацию
- работу с БД
- формирование response

👉 **Middle+ insight:**  
Когда API “тормозит”, проблема может быть **не в FastAPI**, а:

- в количестве workers
- в блокирующем коде
- в event loop starvation
- в long-running sync code
- в плохом reverse proxy config
- в DB pool saturation


# 3. Worker, process, thread — не путать

## Process

Отдельный процесс ОС:

- своя память
- свой GIL
- свой event loop (если async)
- crash одного процесса не валит остальные

## Thread

Поток внутри процесса:

- общая память процесса
- в CPython упирается в **GIL** для CPU-bound Python-кода
- полезен для I/O или offloading sync code 


## Worker

**Worker = единица обработки запросов**, но в разных серверах это может быть:

- отдельный **process**
- отдельный **thread**
- async worker с **event loop**

👉 Поэтому **worker ≠ всегда process**.  
Но в контексте Gunicorn/Uvicorn чаще всего под worker имеют в виду **process worker**.



# WSGI — что это на самом деле

> **WSGI — это синхронный Python-интерфейс между сервером и приложением.**


### Ключевая мысль:

WSGI не означает “сервер обрабатывает только один запрос вообще”.  
WSGI означает:

- **приложение вызывается синхронно**
- request/response lifecycle — blocking style

### Примерно так:

```python
response = app(environ, start_response)
```


### Ограничения WSGI:

- request-response модель
- плохо подходит для:
    - WebSocket
    - long-lived connections
    - bidirectional streaming
    - современного async I/O

### Где используется:

- Flask
- классический Django
- старые Python API


# ASGI — почему FastAPI на нём

> **ASGI — это асинхронный протокол взаимодействия между сервером и приложением, который поддерживает не только HTTP, но и long-lived connections (WebSocket), lifespan events и async I/O.**

### Что даёт ASGI:

- async request handling
- WebSocket
- lifespan startup/shutdown
- better concurrency on I/O-bound workloads
- streaming responses
- SSE (через app logic)


### Важно:

ASGI поддерживает **и sync, и async endpoints**:

- `async def` → выполняется в event loop
- `def` → FastAPI/Starlette отправляет в threadpool


# 6. Почему async не равно “быстрее всегда”

## Async помогает, когда:

- запрос ждёт БД
- ждёт Redis
- ждёт внешний API
- держит WebSocket
- стримит ответ

## Async НЕ помогает, когда:

- JSON очень тяжёлый
- CPU-heavy сериализация
- image/pdf processing
- шифрование/сжатие на Python уровне
- ML inference в том же процессе
  
**Async = better concurrency for I/O-bound, not automatic speed for CPU-bound.**


# Gunicorn vs Uvicorn — правильное понимание

## Uvicorn

- **ASGI server**
- запускает FastAPI напрямую
- работает с event loop
- поддерживает WebSocket
- хорош для контейнеров и простых production setup

## Gunicorn

- исторически **WSGI server**
- **pre-fork process manager**
- master process + worker processes
- очень силён в:
    - graceful reload
    - process supervision
    - signal handling
    - multi-worker management

Gunicorn официально описывает себя как **WSGI HTTP Server** и использует **pre-fork worker model**.

## Связка для FastAPI:

- `gunicorn + uvicorn worker`

Uvicorn docs рекомендуют production deployment через Gunicorn, но отмечают, что `uvicorn.workers` deprecated и лучше использовать пакет `uvicorn-worker`


# 8. Production mental model для FastAPI

## Типичный production stack:

- **Nginx / Traefik / Caddy** (reverse proxy)
- **Gunicorn + UvicornWorker** или просто **Uvicorn**
- **FastAPI app**
- **PostgreSQL / Redis**
- отдельные background workers

## Почему reverse proxy спереди:

- TLS termination
- buffering
- static files
- request size limits
- rate limiting
- headers / forwarding
- better edge behavior


# 9. Сколько workers ставить

### Для Gunicorn часто стартуют с:

```bash
(2 * CPU) + 1
```


### Почему `async def` endpoint может всё равно тормозить?

Потому что внутри может быть:

- sync DB driver
- blocking `requests`
- `time.sleep`
- тяжёлая CPU-логика

### 2. Почему `def` endpoint иногда норм?

Потому что FastAPI вынесет его в threadpool, и для некоторых sync SDK это ок.

### 3. Почему “увеличили workers, а стало хуже”?

Потому что:

- memory pressure
- DB pool exhausted
- context switching
- too many connections
- CPU contention

### 4. Почему WebSocket нельзя нормально на WSGI?

Потому что WSGI заточен под **request-response**, а не под **долгоживущий двусторонний канал**