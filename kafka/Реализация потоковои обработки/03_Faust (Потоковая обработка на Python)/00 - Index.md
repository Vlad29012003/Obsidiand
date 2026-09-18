# 🌊 Faust

> [!abstract] Кратко
> **Faust** — Python-фреймворк для построения распределённых stream-processing приложений поверх **Kafka**.
> Позволяет писать обработку потоков событий в стиле обычного асинхронного Python-кода — без Java/Scala и без Kafka Streams.

---

## 🧭 Как устроена карта

```text
┌─────────────────────────────────────────────┐
│                    Kafka                    │
│                                              │
│   Topic → Partition → Consumer Group        │
└──────────────────────┬───────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────┐
│                   Faust                     │
│                                              │
│   App → Agent → Stream → Table              │
└──────────────────────┬───────────────────────┘
                        │
                        ▼
                  Python logic
```

Faust даёт Python-обёртку над Kafka-примитивами: **Agent** читает **Topic**, гоняет через **Stream**, копит состояние в **Table**, а под капотом — обычный **Consumer Group** с партициями и офсетами.

См. также отдельную заметку [[Faust Concept Map]] — вся система на одной картинке.

---

## 🗺️ Learning Path

### 01. Fundamentals
- [[Stream Processing]]
- [[Event Driven Architecture]]
- [[Faust vs Kafka Consumer]]
- [[Faust vs Celery]]

### 02. Application
- [[App]]
- [[Configuration]]
- [[Lifecycle]]
- [[Worker]]

### 03. Kafka
- [[Topic]]
- [[Partition]]
- [[Consumer Group]]
- [[Producer]]
- [[Serialization]]

### 04. Models
- [[Record]]
- [[Codecs]]
- [[Schema Evolution]]

### 05. Processing
- [[01 Agents]]
- [[02 Streams]]
- [[03 Channels]]
- [[04 Filtering]]
- [[05 Mapping]]
- [[06 Grouping]]

### 06. State
- [[01 Tables]]
- [[02 Changelog]]
- [[03 State Recovery]]
- [[04 Standby Replicas]]

### 07. Windowing
- [[01 Windowing]]
- [[02 Tumbling Windows]]
- [[03 Hopping Windows]]
- [[04 Sliding Windows]]

### 08. Async
- [[01 Asyncio]]
- [[02 Concurrency]]
- [[03 Backpressure]]
- [[04 Blocking Operations]]

### 09. Reliability
- [[01 Delivery Semantics]]
- [[02 Offsets]]
- [[03 Retries]]
- [[04 Error Handling]]
- [[05 Recovery]]

### 10. Production
- [[01 Scaling]]
- [[02 Partitioning Strategy]]
- [[03 Monitoring]]
- [[04 Logging]]
- [[Docker]]
- [[06 Troubleshooting]]

### 11. Project
- [[Architecture]]
- [[Requirements]]
- [[Kafka Topics]]
- [[Faust Agents]]
- [[State]]
- [[Lessons Learned]]

---

## 💡 Главное

Faust = **Kafka Consumer Group + асинхронный Python + встроенное состояние (Tables)**, упакованные в декларативный API (`@app.agent`, `@app.timer`, `app.Table`).

Изучаем снизу вверх: сначала фундамент (зачем вообще stream processing), потом Kafka-примитивы, потом сам Faust API, потом state/windowing, потом production-эксплуатация.
