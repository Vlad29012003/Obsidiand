# 🔧 Mapping

> [!abstract] Кратко
> **Mapping** — преобразование каждого события потока в другую форму (изменение структуры, обогащение данными, вычисление нового значения), через `.map(fn)` на `Stream` или прямое преобразование внутри `async for`.

---

## 🎯 Зачем нужен

Событие, пришедшее в топик, редко в точности та форма, что нужна для дальнейшей обработки. Mapping — способ привести событие к нужному виду: извлечь поле, обогатить данными из другого источника, переименовать структуру перед отправкой дальше.

---

## 🧠 Основная идея

```text
[ClickEvent(page='/home', user_id=1)]
              │
              ▼  .map(lambda c: c.page)
        ['/home']
```


значение (в отличие от `.filter()`, где событие либо проходит целиком, либо нет).

---

## 🔧 Базовый пример

**Через `.map()`:**
```python
@app.agent(clicks_topic)
async def process(clicks):
    pages = clicks.map(lambda c: c.page)
    async for page in pages:
        print(page)   # просто строка, а не весь ClickEvent
```

**Императивно (чаще встречается на практике для сложной логики):**
```python
@app.agent(clicks_topic)
async def process(clicks):
    async for click in clicks:
        enriched = {
            'page': click.page,
            'user_id': click.user_id,
            'is_product_page': click.page.startswith('/product'),   # обогащение
        }
        await enriched_topic.send(value=enriched)
```

На практике для нетривиальной трансформации (особенно с async-вызовами, например обогащение из БД) императивный стиль внутри `async for` читается яснее, чем цепочка `.map()`.

---

## 🔍 Mapping как трансформация pipeline

```python
result_topic = app.topic('page-view-summary')

@app.agent(clicks_topic, sink=[result_topic])
async def summarize(clicks):
    async for click in clicks:
        yield {'page': click.page, 'ts': click.timestamp}
        # каждое yield-значение отправляется в result_topic (sink)
```

Это паттерн "**map + sink**" — агент читает из одного топика, трансформирует, пишет результат в другой. По сути — Faust-эквивалент `map()` в классическом ETL-pipeline.

---

## ⚙️ Обогащение из внешних источников

Частый кейс mapping'а — не просто переформатировать поля, а **дополнить событие данными извне**:

```python
@app.agent(clicks_topic)
async def process(clicks):
    async for click in clicks:
        user = await get_user_from_cache(click.user_id)   # async-обогащение
        enriched_click = {'page': click.page, 'user_name': user.name}
        await enriched_topic.send(value=enriched_click)
```

Здесь важно, чтобы `get_user_from_cache` была **неблокирующей** (async) — иначе это станет узким местом (см. [[04 Blocking Operations]]).

---

## ⚠️ Типичные ошибки

- Делать в mapping-функции блокирующий синхронный вызов (обычный `requests`, синхронный SQL-драйвер) — блокирует event loop worker'а на время каждого вызова.
- Терять важные поля исходного события при трансформации, которые понадобятся дальше по pipeline (например, `subscriber_id` для трассировки).
- Злоупотреблять цепочками `.map()` там, где линейный код внутри `async for` был бы понятнее — особенно при async-обогащении из внешних источников.

---

## 🚀 Production

- Обогащение из внешних источников (БД, кэш, другой сервис) стоит кэшировать локально, где возможно — иначе каждое событие потока порождает внешний запрос, что резко ограничивает throughput.
- При сложных многошаговых трансформациях полезно разбивать pipeline на несколько агентов через промежуточные топики — легче мониторить и дебажить, где именно происходит трансформация.

---

## 🔗 Связанные концепции
- [[02 Streams]]
- [[04 Filtering]]
- [[01 Agents]]
- [[04 Blocking Operations]]

---

## 💡 Главное

Mapping превращает одно событие в другую форму — переформатирование, извлечение поля или обогащение внешними данными. Для простых случаев удобен `.map()`, для сложных (особенно с async-вызовами) — обычный `async for` с явной трансформацией внутри.
