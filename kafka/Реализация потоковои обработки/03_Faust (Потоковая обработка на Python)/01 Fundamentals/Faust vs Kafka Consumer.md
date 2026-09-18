# ⚔️ Faust vs Kafka Consumer

> [!abstract] Кратко
> Обычный **Kafka Consumer** (например `AIOKafkaConsumer`) — это низкоуровневый инструмент "читать сообщения из топика". **Faust** — фреймворк поверх такого consumer'а, который добавляет декларативный API, встроенное состояние (Tables) и удобства stream processing "из коробки".

---

## 🎯 Зачем это разделять

Ты уже писал consumer'ы напрямую на `AIOKafkaConsumer` (single/batch) в своём Kafka pet-проекте. Это работает, но каждый раз вручную приходится решать одни и те же задачи:

- Как хранить промежуточное состояние (счётчики, агрегаты)?
- Как пережить рестарт, не потеряв это состояние?
- Как красиво объявить "обработчик для этого топика" вместо ручного `while True: poll()`?

Faust берёт эти повторяющиеся задачи на себя, оставляя тебе только бизнес-логику.

---

## 🧠 Основная идея

```python
Raw Kafka Consumer (AIOKafkaConsumer):
  while True:
      msg = await consumer.getone()
      # ты сам: парсинг, состояние, коммит офсетов, retries...

Faust:
  @app.agent(topic)
  async def process(stream):
      async for event in stream:
          # состояние (Table), сериализация, коммиты — уже под капотом
          ...
```

Faust не заменяет Kafka Consumer — он **построен поверх него** (по сути, `aiokafka`/`confluent-kafka` под капотом) и добавляет слой абстракции.

---

## 🔧 Сравнение на примере

**AIOKafkaConsumer (низкий уровень):**
```python
consumer = AIOKafkaConsumer('clicks', bootstrap_servers='localhost:9092')
await consumer.start()
counts = {}
try:
    async for msg in consumer:
        page = msg.value.decode()
        counts[page] = counts.get(page, 0) + 1   # состояние в памяти — пропадёт при рестарте
finally:
    await consumer.stop()
```

**Faust (высокий уровень):**
```python
app = faust.App('clicks-app', broker='kafka://localhost:9092')
clicks_topic = app.topic('clicks', value_type=str)
click_counts = app.Table('click_counts', default=int)   # переживает рестарт

@app.agent(clicks_topic)
async def count_clicks(clicks):
    async for page in clicks:
        click_counts[page] += 1
```

Разница не в "что делает", а в том, что Faust даёт **персистентное состояние**, **автоматический коммит офсетов**, **rebalancing** и **CLI/worker** из коробки.

---

## 🔍 Где что удобнее

| Задача                                                     | Raw Consumer                            | Faust                          |
| ---------------------------------------------------------- | --------------------------------------- | ------------------------------ |
| Простое чтение и логирование сообщений                     | ✅ проще, меньше зависимостей            | избыточно                      |
| Нужна агрегация с состоянием (счётчики, join'ы)            | нужно писать вручную (Redis/БД)         | ✅ `app.Table` из коробки       |
| Нужен полный контроль над коммитами/партициями             | ✅ полный контроль                       | Faust абстрагирует это от тебя |
| Нужен быстрый прототип stream processing                   | долго                                   | ✅ быстро, декларативно         |
| Проект уже большой, много кастомной логики поверх consumer | может стать сложнее интегрировать Faust | если логика простая — Faust ок |

---

## ⚠️ Типичные ошибки

- Думать, что Faust — это "замена Kafka", хотя это надстройка **над клиентом Kafka**, а не над самим брокером.
- Использовать Faust там, где реально нужен просто примитивный consumer — Faust добавляет накладные расходы (RocksDB для state, свой event loop management).
- Недооценивать, что Faust **менее популярен и менее активно поддерживается**, чем `aiokafka`/`confluent-kafka-python` напрямую — стоит проверять актуальность перед продакшн-решением.

---

## 🚀 Production

На практике выбор часто такой:
- **Simple fan-out / logging / простая трансформация** → голый consumer.
- **Stateful агрегации, windowing, join между топиками** → Faust (или Kafka Streams, если экосистема Java/Scala).

---

## 🔗 Связанные концепции
- [[Stream Processing]]
- [[Consumer Group]]
- [[01 Tables]]
- [[01 Agents]]

---

## 💡 Главное

Kafka Consumer — низкоуровневый строительный блок. Faust — фреймворк, который берёт этот блок и достраивает вокруг него декларативный API + state management, чтобы не писать одно и то же вручную в каждом проекте.
