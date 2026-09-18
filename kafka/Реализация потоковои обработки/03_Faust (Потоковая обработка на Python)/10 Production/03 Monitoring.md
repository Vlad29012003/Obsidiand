# 📊 Monitoring

> [!abstract] Кратко
> **Monitoring** Faust-приложения — отслеживание метрик здоровья consumer group (лаг, rebalance), состояния приложения (recovery, ошибки агентов) и ресурсов (память RocksDB, CPU event loop). Faust предоставляет встроенные **Sensors** и веб-эндпоинты для интеграции с системами мониторинга.

---

## 🎯 Зачем нужен

Без мониторинга backpressure, ошибки агентов и долгий recovery обнаруживаются только когда бизнес уже заметил проблему (устаревшие данные, пропущенные уведомления). Faust — асинхронная, распределённая система с множеством скрытых состояний (rebalancing, recovery), которые невозможно "просто посмотреть глазами" без метрик.

---

## 🧠 Основная идея

```text
Faust App
    │
    ├── Sensors (встроенный механизм для метрик)
    │     ├── on_message_in / on_message_out
    │     ├── on_stream_event_in / on_stream_event_out
    │     └── on_table_get / on_table_set
    │
    ├── Web endpoints (/health, статистика)
    │
    └── Consumer Group метрики (через Kafka JMX / стандартные инструменты)
              │
              ▼
     Prometheus / Grafana / другая система мониторинга
```

---

## 🔧 Базовый пример: кастомный Sensor

```python
from faust import Sensor
import time

class LatencySensor(Sensor):
    async def on_stream_event_in(self, tp, offset, stream, event):
        event.__latency_start__ = time.monotonic()

    async def on_stream_event_out(self, tp, offset, stream, event=None, state=None):
        if event and hasattr(event, '__latency_start__'):
            latency = time.monotonic() - event.__latency_start__
            # отправить latency в Prometheus/StatsD/что угодно
            metrics_client.histogram('faust.event.latency', latency)

app.sensors.add(LatencySensor())
```

Faust также поставляется с готовым `faust.sensors.monitor.Monitor`, который собирает базовые метрики (message counts, latencies) "из коробки" — его можно расширять или интегрировать с существующей системой метрик.

---

## 🔍 Ключевые метрики для отслеживания

| Метрика | Почему важна |
|---|---|
| **Consumer lag** (на партицию/группу) | Главный индикатор backpressure — растёт, если обработка не успевает за входящим потоком |
| **Rebalance frequency** | Частые rebalance снижают throughput и указывают на нестабильность инфраструктуры |
| **Recovery time / progress** | Долгий recovery = простой обработки после рестарта/деплоя |
| **Error rate по агентам** | Рост ошибок сигнализирует о проблемах в бизнес-логике или внешних зависимостях |
| **RocksDB / Table size** | Растущее состояние может указывать на утечку (например, забыли `expires` для windowed table) |
| **Event loop lag** | Индикатор скрытых блокирующих вызовов (см. [[Blocking Operations]]) |

---

## ⚙️ Встроенные веб-эндпоинты

Faust worker по умолчанию поднимает веб-сервер (если не указано `--without-web`) с полезными эндпоинтами:

```text
GET /health          — базовая проверка живости
GET /                — общая информация о приложении
```

Это удобно использовать как readiness/liveness проверку в Docker Swarm/Kubernetes.

---

## ⚠️ Типичные ошибки

- Мониторить только "жив ли процесс", игнорируя consumer lag — процесс может быть технически жив, но полностью отставать от реального потока данных.
- Не разделять метрики по агентам/топикам — сложно понять, какой именно агент является узким местом при общей деградации.
- Не алертить на рост размера Table/state — тихая утечка памяти может привести к OOM в самый неподходящий момент.

---

## 🚀 Production

- Consumer lag — метрика номер один для алертинга на любом Kafka/Faust-сервисе.
- Стандартный стек — Prometheus (сбор метрик через кастомные Sensors или экспортёры) + Grafana (дашборды) + Alertmanager (алерты).
- Полезно иметь отдельный дашборд на recovery-события — резкий рост времени recovery после деплоя часто сигнализирует о проблеме с persistent volume или растущем размере state.

---

## 🔗 Связанные концепции
- [[Backpressure]]
- [[State Recovery]]
- [[04 Logging]]
- [[06 Troubleshooting]]

---

## 💡 Главное

Мониторинг Faust строится вокруг встроенных Sensors (кастомные метрики на уровне событий/таблиц) и стандартных Kafka-метрик consumer group (лаг, rebalance). Consumer lag — главный индикатор здоровья системы, требующий постоянного алертинга.
