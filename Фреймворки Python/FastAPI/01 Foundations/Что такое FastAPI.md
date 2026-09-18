	
# Что такое FastAPI

Теги: #fastapi #concept  #lvl/middle

## Главная идея

> **FastAPI — это ASGI framework для API и backend-сервисов на Python, который превращает обычные Python-функции в HTTP endpoint’ы на основе type hints.**

Он использует:

- **аннотации типов** как **runtime-контракт**
- **Pydantic** для валидации и сериализации
- **Starlette** для HTTP/ASGI-уровня
- **OpenAPI** для автоматической документации

📌 **FastAPI — это не просто “async-фреймворк”, а декларативный слой над Starlette + Pydantic**



## Из чего состоит FastAPI

### 1) [[ASGI vs WSGI]]

FastAPI работает поверх **ASGI**, а не WSGI.

Это значит:

- поддерживает **асинхронные endpoint’ы**
- умеет эффективно работать с **I/O-bound** нагрузкой
- поддерживает:
    - HTTP
    - WebSocket
    - long-polling
    - lifespan events

📌 **ASGI — это фундамент, который делает async-модель возможной.**


### 2) Starlette

**Starlette** — это низкоуровневая база FastAPI.

От Starlette FastAPI получает:

- ASGI-приложение
- routing
- middleware
- request / response abstractions
- background tasks
- lifespan
- WebSocket support

📌 Упрощённо:

> **Starlette = HTTP/ASGI фундамент**  
> **FastAPI = типизированный API-слой поверх него**


### 3) Pydantic

**Pydantic** отвечает за:

- валидацию входных данных
- преобразование типов
- сериализацию ответа
- описание схем для OpenAPI

Примеры:

- `"123"` → `int`, если это допустимо
- неправильная структура → `422 Unprocessable Entity`
- `BaseModel` → JSON schema в документации

📌 **Pydantic = контракт данных API.**

### 4) Type hints (аннотации типов)

В FastAPI type hints — это **не просто подсказки для IDE**.

Они используются для:

- определения источника данных:
    - path params
    - query params
    - headers
    - cookies
    - body
- валидации
- сериализации
- dependency injection
- генерации OpenAPI


Пример:

```python
from fastapi import FastAPI, Header

app = FastAPI()

@app.get("/items/{item_id}")
async def get_item(
    item_id: int,
    q: str | None = None,
    user_agent: str | None = Header(default=None),
):
    return {"item_id": item_id, "q": q, "user_agent": user_agent}
```

FastAPI сам понимает:

- `item_id` → path parameter
- `q` → query parameter
- `user_agent` → header

💥 **Сигнатура функции = часть HTTP-контракта**


## Что FastAPI делает “под капотом”

Когда приходит HTTP-запрос, FastAPI обычно делает примерно следующее:

1. Матчит route
2. Собирает данные из:
    - path
    - query
    - headers
    - cookies
    - body
3. Разрешает dependency graph (`Depends`)
4. Валидирует входные данные
5. Вызывает endpoint
6. Сериализует результат
7. Применяет `response_model` (если задан)
8. Формирует HTTP response
9. Завершает `yield`-dependencies

📌 **FastAPI — это не просто декораторы, а request pipeline с DI, validation и serialization.**


## Почему FastAPI “быстрый”

### 1) Быстрый в разработке

Это одна из главных причин популярности.

FastAPI ускоряет разработку за счёт:

- меньше boilerplate
- типы = контракт
- меньше ручной валидации
- OpenAPI из коробки
- Swagger UI / ReDoc
- меньше glue-кода между HTTP и бизнес-логикой

📌 Во многих проектах **скорость разработки важнее, чем разница в raw R**


### 2) Быстрый на I/O-bound нагрузке

FastAPI особенно хорош там, где приложение часто:

- ждёт БД
- ждёт Redis
- ждёт внешний HTTP API
- ждёт файловую систему
- ждёт брокер / очередь / сеть

Потому что:

- работает поверх ASGI
- поддерживает `async def`
- хорошо сочетается с неблокирующим I/O

📌 **FastAPI силён там, где много ожидания, а не вычислений.**

### 3) Но FastAPI не ускоряет CPU-bound код

Важно не путать:

- `async` ≠ “быстрее всегда”
- тяжёлые вычисления внутри `async def` всё равно блокируют event loop
- CPU-heavy задачи лучше выносить:
    - в worker
    - в process pool
    - в отдельный сервис

📌 **FastAPI не делает Python “магически быстрым”.**

## `def` и `async def`

FastAPI поддерживает оба варианта.

### `async def`

Используй, если внутри есть:

- `await` к БД
- `await` к Redis
- `await` к внешнему API
- любой неблокирующий I/O

```python
@app.get("/users/{user_id}")
async def get_user(user_id: int):
    ...
```

### `def`

Подходит для:

- простого sync-кода
- синхронных библиотек
- health-check
- legacy-интеграций


```python
@app.get("/health")
def health():
    return {"ok": True}
```
📌 Sync endpoint’ы обычно выполняются через threadpool, чтобы не блокировать event loop.


## гда использовать

FastAPI особенно хорошо подходит для:

- **API-first backend**
- **микросервисов**
- **backend для SPA / mobile**
- **BFF (Backend for Frontend)**
- **CRUD + интеграции**
- **I/O-bound сервисов**
- internal platform services
- сервисов, где важны:
    - типизированный контракт
    - автодокументация
    - предсказуемая валидация
    - понятный request lifecycle

## Когда FastAPI — не лучший выбор

### 1) Если сервис CPU-heavy

Например:

- тяжёлая аналитика
- ML inference прямо в request path
- большие вычисления в endpoint’ах

Тогда:

- async почти не помогает
- лучше выносить в:
    - worker
    - process pool
    - отдельный сервис

### ) Если нужны тяжёлые фоновые задачи

`BackgroundTasks` в FastAPI:

- **не очередь задач**
- **не Celery**
- **не отдельный worker**
- **не гарантированный distributed background processing**

Для серьёзной фоновой обработки чаще нужны:

- Celery
- Dramatiq
- RQ
- Arq
- Kafka consumers
- RabbitMQ workers

📌 **FastAPI — это web framework, а не background job platform.**


### 3) Если нужен full-stack monolith “всё из коробки”

Если проекту важнее:

- admin panel
- ORM-first подход
- template rendering как основной режим
- много встроенных “батареек”

Иногда **Django** может быть удобнее.

📌 **FastAPI силён именно как API / service framework.**


## что FastAPI НЕ делает автоматически

Важно не переоценивать фреймворк.

FastAPI **не решает за тебя**:

- архитектуру приложения
- границы слоёв (`router / service / repository`)
- доменную модель
- выбор ORM
- стратегию транзакций
- тяжёлые фоновые задачи
- rate limiting (из коробки)
- retries / circuit breaker
- observability:
    - logging
    - tracing
    - metrics
- security design “автоматом”

💥 **FastAPI даёт сильный HTTP/API фундамент, но не заменяет инженерные решения.**

---

## Чем FastAPI отличается от Flask

Упрощённо:

### Flask

- минималистичный WSGI framework
- больше ручной работы
- валидация и типизация обычно не ядро
- async исторически не основная модель

### FastAPI

- ASGI-first
- type hints как часть runtime-контракта
- Pydantic-based validation
- DI через `Depends`
- OpenAPI из коробки
- удобнее для современного API-first backend

📌 **FastAPI — это не “Flask, но быстрее”.**  
Это **другая модель разработки API**.