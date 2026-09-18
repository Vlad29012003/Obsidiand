# Prometheus и Grafana

#high-load #observability #prometheus #grafana #monitoring

> **Контекст:** [[Мониторинг-и-логирование]] объяснил что мониторить и зачем. Здесь — как это реализовать на практике с помощью RED-метода: Prometheus собирает метрики, Grafana их визуализирует.

---

## Общая архитектура

```
Актор (ты)
    │
    ▼
 Grafana  ◀── query ── Prometheus ◀── pull metrics ── Сервис
                            │                              │
                            │                           Redis
                          Storage
                       (TSDB)
```

**Prometheus** — собирает и хранит метрики по модели **pull** (сам забирает данные с экспортёров).
**Grafana** — визуализирует данные из Prometheus через PromQL запросы.

---

## Prometheus

### Внутренняя архитектура

```
┌─────────────────────────────────────────┐
│              Prometheus Server           │
│                                          │
│  Retrieval ──▶ TSDB ──▶ HTTP Server     │
│  (pull)       (хранилище)  (API + UI)   │
└─────────────────────────────────────────┘
      │                           ▲
      ▼                           │
  Exporter                      User
  (на сервисе)               (Grafana, ты)
```

Компоненты:
- **Retrieval** — забирает метрики с экспортёров по pull-модели
- **TSDB** — Time Series Database, хранилище временных рядов
- **HTTP Server** — API для запросов (PromQL) и веб-интерфейс
- **Exporter** — агент на сервисе, отдаёт метрики в формате Prometheus

### Модель данных: ключ + labels + значение

```
# Простая метрика
ram  14.04

# С метками (labels) — детализация
ram{percent="1", ip="128.0.01"}  14.04

# Фильтрация
ram{percent!~"1"}  14.04
```

Две метки доступны по умолчанию в каждой метрике: `instance` и `job`.
Prometheus добавляет `timestamp` (UNIX) при сборе.

**Формат метрики:**
```
metric_name{label1="value1", label2="value2"} metric_value
up{instance="localhost:8000", job="sample"} 1
```

### Четыре типа метрик

| Тип           | Описание                       | Пример                              |
| ------------- | ------------------------------ | ----------------------------------- |
| **Counter**   | Только растёт, считает события | Общее количество запросов           |
| **Gauge**     | Текущее значение, может падать | Количество активных запросов        |
| **Histogram** | Группирует по бакетам          | Время ответа: <10ms, <100ms, <500ms |
| **Summary**   | % наблюдений ниже значения     | 95% запросов быстрее 200ms          |

---

## Установка (актуальный способ 2025)

### Структура проекта

```
monitoring/
├── docker-compose.yml
├── prometheus.yml
└── app/
    ├── app.py
    ├── Dockerfile
    └── requirements.txt
```

### docker-compose.yml

```yaml
# Docker Compose V2 — поле version больше не нужно
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=15d'

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana_data:/var/lib/grafana
    depends_on:
      - prometheus

  app:
    image: sample-app
    build:
      context: app
      dockerfile: ./Dockerfile
    ports:
      - "8080:8000"

volumes:
  prometheus_data:
  grafana_data:
```

### prometheus.yml

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    scrape_interval: 5s
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "app"
    scrape_interval: 10s
    static_configs:
      - targets: ["app:8000"]
```

### Запуск

```bash
docker compose up -d          # запуск
docker compose down           # остановка
docker compose build          # пересборка образов
docker compose up -d --build  # пересборка + запуск
```

> [!important]
> В Docker Compose V2 команда `docker-compose` (с дефисом) устарела. Используй `docker compose` (без дефиса).

---

## Приложение с метриками (Python/Flask)

### app.py — RED метрики

```python
import random
import time

from flask import Flask, request
from prometheus_client import Histogram, make_wsgi_app
from werkzeug import Response
from werkzeug.middleware.dispatcher import DispatcherMiddleware

app = Flask(__name__)
app.wsgi_app = DispatcherMiddleware(
    app.wsgi_app, {"/metrics": make_wsgi_app()}
)

# Гистограмма — тип метрики для RED
HTTP_REQUEST_DURATION = Histogram(
    "http_request_duration",
    "Requests durations",
    ["method", "url", "code"],
    buckets=[0.01, 0.1, 0.5, 2, float("inf")],  # бакеты: <10ms, <100ms, <500ms, <2s
)

def observe_http(func):
    def wrapper(*args, **kwargs):
        start = time.time()
        response = func(*args, **kwargs)
        end = time.time()
        HTTP_REQUEST_DURATION.labels(
            method=request.method,
            code=response.status_code,
            url=request.url,
        ).observe(end - start)
        return response
    return wrapper

@app.route("/health")
def check_health():
    return "OK"

@app.route("/rand_metrics")
@observe_http
def random_metric():
    time.sleep(random.randint(1, 50) * 0.001)  # случайная задержка
    code = random.choice([200, 200, 200, 200, 200, 400, 401, 500])  # ~17% ошибок
    return Response(str(code), status=code)
```

### requirements.txt

```
flask
prometheus-client
werkzeug
```

Метрики доступны на `http://localhost:8080/metrics` — Prometheus читает именно этот эндпоинт.

---

## Проверка Prometheus

После запуска:

```
http://localhost:9090/targets   → список сервисов и их статус (UP/DOWN)
http://localhost:9090/graph     → PromQL запросы и графики
http://localhost:8080/metrics   → сырые метрики приложения
```

Вызови `/rand_metrics` несколько раз чтобы появились данные:
```bash
for i in {1..20}; do curl http://localhost:8080/rand_metrics; done
```

---

## PromQL — базовые запросы

```promql
# Все запросы
http_request_duration_count

# Только ошибки 500
http_request_duration_count{code="500"}

# Rate запросов за последние 5 минут
rate(http_request_duration_count[5m])

# Среднее время ответа
rate(http_request_duration_sum[5m]) / rate(http_request_duration_count[5m])

# Использование RAM
process_resident_memory_bytes
```

---

## Grafana

### Установка и подключение к Prometheus

1. Открой `http://localhost:3000` → логин `admin` / `admin`
2. **Connections → Add new connection → Prometheus**
3. В настройках укажи URL: `http://prometheus:9090`
4. Сохрани → **Save & Test**

> [!note]
> URL именно `http://prometheus:9090` (имя сервиса из docker-compose), а не `localhost`. Внутри Docker сети сервисы обращаются друг к другу по имени.

### Создание RED дашборда

**Dashboards → New → Create dashboard → Add visualization**

#### R — Requests (количество запросов)

```
Metric: http_request_duration_count
→ Run queries → Title: "Requests" → Apply
```

#### E — Errors (ошибки)

```
Metric: http_request_duration_count
Label filters: code = 500, instance = app:8000
→ Run queries → Title: "Errors" → Apply
```

#### D — Durations (задержки)

```
Metric: http_request_duration_bucket
Avg by: le (время меньше чем — наши бакеты)
→ Run queries → Title: "Durations" → Apply
```

Сохрани дашборд: **Save → название "RED" → Save**

### Элементы интерфейса Grafana

**Panel** — один график или виджет. Настраиваются тип (time series, gauge, table, heatmap), стиль, формат.

**Dashboard** — набор панелей в сетке. Можно фильтровать по переменным (например, имя сервиса).

> [!tip]
> На [grafana.com/grafana/dashboards](https://grafana.com/grafana/dashboards) есть готовые дашборды для популярных стеков — Redis, PostgreSQL, Django, Node.js. Импортируй по ID вместо создания с нуля.

---

## Итог: что мы измеряем RED-методом

| Метрика | Что показывает | PromQL |
|---|---|---|
| **Rate** | Количество запросов | `http_request_duration_count` |
| **Errors** | Ошибки (500, 400) | `http_request_duration_count{code="500"}` |
| **Duration** | Время выполнения запроса | `http_request_duration_bucket` avg by `le` |

> [!important]
> В реальных проектах ошибки считают не только по коду 500 — добавляют бизнес-ошибки: неудачные платежи, пустые корзины, таймауты внешних API.

---

## Ссылки

- [[01 Мониторинг-и-логирование]] — теория мониторинга и методологии
- [[04 Трейсинг]] — третий компонент Observability
- [Prometheus docs](https://prometheus.io/docs/)
- [Grafana docs](https://grafana.com/docs/)
- [Готовые дашборды Grafana](https://grafana.com/grafana/dashboards)
- [Репозиторий примера приложения](https://github.com/db-exp/monitoring/tree/main/app)
