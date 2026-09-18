---
tags:
  - fastapi
  - observability
  - logging
  - metrics
  - tracing
  - production
  - lvl/middle+
date: {{date}}
---

# Observability — Logs, Metrics, Tracing

## Что это и зачем

Observability — способность понять что происходит внутри системы по её внешним сигналам.

| Столп       | Вопрос                           | Инструменты                         |
| ----------- | -------------------------------- | ----------------------------------- |
| **Logs**    | Что произошло?                   | structlog, python-json-logger, Loki |
| **Metrics** | Как часто? Как быстро?           | Prometheus + Grafana                |
| **Tracing** | Как запрос прошёл через систему? | OpenTelemetry, Jaeger, Tempo        |

> [!success] Вместе дают полную картину — без одного из трёх картина неполная

---

## 1. Logs — структурированные логи

### Почему не `print` и не обычный `logging`

```python
# ❌ print — нет уровней, нет контекста, нельзя парсить
print(f"User {user_id} created")

# ❌ Обычный logging — текст сложно парсить в Loki / ELK
logging.info(f"User {user_id} created")
# -> "2024-01-01 INFO User 123 created"

# ✅ JSON-лог — машиночитаем, легко фильтровать
# -> {"timestamp": "...", "level": "info", "event": "user_created", "user_id": 123}
```

### Настройка structlog (рекомендуется)

```bash
pip install structlog
```

```python
# app/core/logging.py
import logging
import structlog

def setup_logging(log_level: str = "INFO") -> None:
    shared_processors = [
        structlog.contextvars.merge_contextvars,   # добавляет request_id из контекста
        structlog.processors.add_log_level,
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.StackInfoRenderer(),
    ]

    structlog.configure(
        processors=shared_processors + [
            structlog.processors.JSONRenderer()    # JSON в production
        ],
        wrapper_class=structlog.make_filtering_bound_logger(
            logging.getLevelName(log_level)
        ),
        context_class=dict,
        logger_factory=structlog.PrintLoggerFactory(),
    )

# В main.py
from app.core.logging import setup_logging

setup_logging(log_level=settings.LOG_LEVEL)
logger = structlog.get_logger()
```

```python
# Использование — kwargs становятся полями JSON
logger.info("user_created", user_id=123, email="user@example.com")
logger.error("payment_failed", order_id=456, reason="insufficient_funds", exc_info=True)
logger.warning("rate_limit_exceeded", ip="1.2.3.4", endpoint="/api/users")

# Вывод:
# {"timestamp": "2024-01-01T12:00:00Z", "level": "info",
#  "event": "user_created", "user_id": 123, "request_id": "abc-123"}
```

### Альтернатива — python-json-logger

```bash
pip install python-json-logger
```

```python
import logging
from pythonjsonlogger import jsonlogger

def setup_logging():
    logger = logging.getLogger()
    handler = logging.StreamHandler()
    formatter = jsonlogger.JsonFormatter(
        fmt="%(asctime)s %(name)s %(levelname)s %(message)s"
    )
    handler.setFormatter(formatter)
    logger.addHandler(handler)
    logger.setLevel(logging.INFO)
```

---

## 2. Request ID + contextvars — корреляция логов

> [!warning] Критичный нюанс
> Если просто добавить `request_id` в заголовок ответа — в логах он не появится.
> Нужен `contextvars` чтобы пробросить ID во все логи запроса.

```python
# app/middleware/logging.py
import time
import uuid
import structlog
from contextvars import ContextVar
from starlette.middleware.base import BaseHTTPMiddleware

logger = structlog.get_logger()
request_id_var: ContextVar[str] = ContextVar("request_id", default="")

class LoggingMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        # Берём из заголовка или генерируем новый
        request_id = request.headers.get("X-Request-ID", str(uuid.uuid4()))

        # Кладём в contextvars — structlog автоматически добавит в каждый лог
        structlog.contextvars.clear_contextvars()
        structlog.contextvars.bind_contextvars(
            request_id=request_id,
            method=request.method,
            path=request.url.path,
        )

        start_time = time.perf_counter()

        logger.info("request_started")

        response = await call_next(request)

        duration_ms = round((time.perf_counter() - start_time) * 1000, 2)

        logger.info(
            "request_finished",
            status_code=response.status_code,
            duration_ms=duration_ms,
        )

        response.headers["X-Request-ID"] = request_id
        return response
```

```python
# main.py
from app.middleware.logging import LoggingMiddleware

app.add_middleware(LoggingMiddleware)
```

```python
# В любом месте приложения — request_id появится автоматически
async def create_user(user_data: UserCreate, db: AsyncSession):
    logger.info("creating_user", email=user_data.email)
    # -> {"event": "creating_user", "email": "...", "request_id": "abc-123", ...}
    user = User(**user_data.dict())
    db.add(user)
    await db.commit()
    logger.info("user_created", user_id=user.id)
    # -> {"event": "user_created", "user_id": 5, "request_id": "abc-123", ...}
```

---

## 3. Metrics — Prometheus

```bash
pip install prometheus-fastapi-instrumentator
```

```python
# main.py
from prometheus_fastapi_instrumentator import Instrumentator

instrumentator = Instrumentator(
    should_group_status_codes=True,
    should_ignore_untemplated=True,
    should_respect_env_var=True,
    should_instrument_requests_inprogress=True,
    excluded_handlers=["/health", "/metrics"],
)

instrumentator.instrument(app).expose(app, endpoint="/metrics")
```

Автоматически даёт метрики:

```
http_requests_total{method, handler, status}        # количество запросов
http_request_duration_seconds{method, handler}      # latency (гистограмма)
http_requests_inprogress{method, handler}           # активные запросы
```

### Кастомные метрики

```python
from prometheus_client import Counter, Histogram, Gauge

# Счётчик бизнес-событий
users_created = Counter(
    "users_created_total",
    "Total number of created users",
    ["plan"]  # label
)

# Время выполнения внешних запросов
external_api_duration = Histogram(
    "external_api_duration_seconds",
    "Duration of external API calls",
    ["service", "endpoint"],
    buckets=[0.01, 0.05, 0.1, 0.5, 1.0, 5.0]
)

# Текущее состояние
active_connections = Gauge(
    "active_db_connections",
    "Number of active DB connections"
)

# Использование:
users_created.labels(plan="free").inc()

with external_api_duration.labels(service="stripe", endpoint="charge").time():
    await stripe_client.charge(amount)
```

### Ключевые метрики для FastAPI

| Метрика                         | Тип       | Что показывает                  |
| ------------------------------- | --------- | ------------------------------- |
| `http_request_duration_seconds` | Histogram | Latency по эндпоинтам           |
| `http_requests_total`           | Counter   | RPS, error rate                 |
| `http_requests_inprogress`      | Gauge     | Текущая нагрузка                |
| DB query time                   | Histogram | Медленные запросы               |
| External API calls              | Histogram | Зависимость от внешних сервисов |

---

## 4. Tracing — OpenTelemetry

> [!tip] OpenTelemetry — стандарт индустрии. Один SDK, разные backends: Jaeger, Tempo, Datadog, AWS X-Ray.

```bash
pip install opentelemetry-api opentelemetry-sdk \
            opentelemetry-instrumentation-fastapi \
            opentelemetry-instrumentation-sqlalchemy \
            opentelemetry-instrumentation-httpx \
            opentelemetry-exporter-otlp
```

```python
# app/core/tracing.py
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor
from opentelemetry.instrumentation.sqlalchemy import SQLAlchemyInstrumentor
from opentelemetry.instrumentation.httpx import HTTPXClientInstrumentor

def setup_tracing(app, service_name: str, otlp_endpoint: str) -> None:
    provider = TracerProvider()

    exporter = OTLPSpanExporter(endpoint=otlp_endpoint)
    provider.add_span_processor(BatchSpanProcessor(exporter))

    trace.set_tracer_provider(provider)

    # Автоинструментация — spans создаются автоматически
    FastAPIInstrumentor.instrument_app(app)
    SQLAlchemyInstrumentor().instrument()     # каждый SQL запрос — span
    HTTPXClientInstrumentor().instrument()   # каждый HTTP запрос — span
```

```python
# main.py
from app.core.tracing import setup_tracing

setup_tracing(
    app,
    service_name="fastapi-app",
    otlp_endpoint="http://jaeger:4317"
)
```

```python
# Ручные spans для бизнес-логики
from opentelemetry import trace

tracer = trace.get_tracer(__name__)

async def process_payment(order_id: int, amount: float):
    with tracer.start_as_current_span("process_payment") as span:
        span.set_attribute("order.id", order_id)
        span.set_attribute("payment.amount", amount)

        try:
            result = await stripe_client.charge(amount)
            span.set_attribute("payment.status", "success")
            return result
        except Exception as e:
            span.record_exception(e)
            span.set_status(trace.StatusCode.ERROR)
            raise
```

---

## 5. Health endpoints

```python
# app/api/health.py
from fastapi import APIRouter, Depends
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import text
import redis.asyncio as aioredis

router = APIRouter()

@router.get("/health")
async def health():
    """Liveness — сервис жив (для k8s livenessProbe)"""
    return {"status": "ok"}

@router.get("/ready")
async def ready(db: AsyncSession = Depends(get_db)):
    """Readiness — готов принимать трафик (для k8s readinessProbe)"""
    checks = {}

    # Проверяем DB
    try:
        await db.execute(text("SELECT 1"))
        checks["db"] = "ok"
    except Exception as e:
        checks["db"] = f"error: {e}"

    # Проверяем Redis
    try:
        r = aioredis.from_url(settings.REDIS_URL)
        await r.ping()
        checks["redis"] = "ok"
    except Exception as e:
        checks["redis"] = f"error: {e}"

    all_ok = all(v == "ok" for v in checks.values())
    status_code = 200 if all_ok else 503

    return JSONResponse(
        content={"status": "ready" if all_ok else "not_ready", "checks": checks},
        status_code=status_code
    )
```

> [!tip] `/health` vs `/ready`
> - `/health` — liveness: сервис не завис? Если нет — k8s перезапускает pod
> - `/ready` — readiness: можно слать трафик? Если нет — k8s убирает из балансировки

---

## 6. Grafana + Loki + Prometheus — стек

```yaml
# docker-compose.observability.yml
services:
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./observability/prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"

  loki:
    image: grafana/loki:latest
    ports:
      - "3100:3100"

  promtail:
    image: grafana/promtail:latest
    volumes:
      - /var/log:/var/log
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - ./observability/promtail.yml:/etc/promtail/config.yml

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana_data:/var/lib/grafana

  jaeger:
    image: jaegertracing/all-in-one:latest
    ports:
      - "16686:16686"  # UI
      - "4317:4317"    # OTLP gRPC

volumes:
  grafana_data:
```

```yaml
# observability/prometheus.yml
scrape_configs:
  - job_name: fastapi
    static_configs:
      - targets: ["app:8000"]
    metrics_path: /metrics
    scrape_interval: 15s
```

---

## Итоговая схема — как всё связано

```
Request
  │
  ▼
LoggingMiddleware
  ├── генерирует request_id
  ├── пишет лог request_started (JSON → Loki)
  └── пишет лог request_finished (duration_ms, status_code)
  │
  ▼
OpenTelemetry (автоматически)
  ├── создаёт trace span для каждого запроса
  ├── дочерние spans для SQL и HTTP запросов
  └── отправляет в Jaeger / Tempo
  │
  ▼
Prometheus Instrumentator
  ├── http_requests_total++
  ├── http_request_duration_seconds.observe(duration)
  └── /metrics эндпоинт для Prometheus
  │
  ▼
Grafana
  ├── Logs из Loki (поиск по request_id)
  ├── Метрики из Prometheus (latency, RPS, errors)
  └── Traces из Jaeger (путь запроса)
```

---

## Анти-паттерны

- ❌ `print` вместо логов — нет уровней, нельзя парсить, нельзя фильтровать
- ❌ Неструктурированные логи — текст нельзя агрегировать в Loki / ELK
- ❌ `request_id` только в заголовке ответа — в логах его нет без `contextvars`
- ❌ Нет метрик — не знаешь о деградации пока не упало
- ❌ Логировать пароли и токены — утечка секретов в логи
- ❌ Нет `/ready` — k8s шлёт трафик до готовности DB
- ❌ Логировать каждый SQL запрос в prod — огромный объём, деградация производительности
- ❌ Нет алертов на метриках — смотришь дашборды только когда уже горит

---

## Итог

| Компонент  | Решение                                                           |
| ---------- | ----------------------------------------------------------------- |
| Логи       | `structlog` + JSON + `contextvars` для request_id                 |
| Метрики    | `prometheus-fastapi-instrumentator` + кастомные Counter/Histogram |
| Трейсинг   | `opentelemetry` с автоинструментацией FastAPI + SQLAlchemy        |
| Корреляция | `request_id` через `contextvars` → во всех логах и трейсах        |
| Health     | `/health` (liveness) + `/ready` (readiness с проверкой DB/Redis)  |
| Стек       | Prometheus + Loki + Jaeger → Grafana                              |

> [!success] Observability = уверенность в production
> `request_id` в каждом логе + метрики latency/errors + traces — это минимум для middle+.
