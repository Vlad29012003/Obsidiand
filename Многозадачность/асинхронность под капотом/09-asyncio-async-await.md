# 09 — Asyncio и async/await: финальная картина

> Как всё собирается вместе — Task, event loop, реальный пример

🔗 Связанные темы:
- [[08-корутины-и-yield-from]] ← откуда пришли
- [[03-event-loop]] ← устройство event loop
- [[04-async-await-и-корутины]] ← синтаксис

---

## Класс Task — контейнер для корутины

Корутина сама по себе не выполняется. Чтобы event loop знал о ней и мог ею управлять — она оборачивается в **Task**.

```python
async def my_coroutine():
    await asyncio.sleep(1)

# просто создать корутину — ничего не происходит
coro = my_coroutine()

# обернуть в Task — event loop начинает выполнение
task = asyncio.create_task(coro)
```

Task — это одновременно:
- **обёртка** над корутиной (запускает её в event loop)
- **Future** (хранит результат когда корутина завершится)
- аналог **Promise** в JavaScript

### Схема: корутина → Task → event loop

```
async def foo():          корутина — просто объект
      │
      ▼
create_task(foo())        Task — зарегистрирован в event loop
      │
      ▼
event loop                берёт Task из очереди
      │  next() / send()
      ▼
корутина выполняется      до первого await
      │
      ▼
await something           Task приостановлен, loop берёт следующий
      │
      ▼
событие пришло            loop возобновляет Task
```

---

## Задачи при работе с asyncio

Когда пишешь асинхронный код — всегда происходит одно и то же:

```
1. описать корутины       async def ...
2. обернуть в Task        create_task() / gather()
3. поставить в очередь    loop сам управляет
4. запустить loop         asyncio.run()
5. дождаться результата   await
```

---

## История синтаксиса — как менялось

```python
# Python 3.4 — через декоратор и yield from
@asyncio.coroutine
def old_coroutine():
    yield from asyncio.sleep(1)

loop = asyncio.get_event_loop()
loop.run_until_complete(asyncio.gather(old_coroutine()))
loop.close()

# Python 3.5 — появился async/await
async def coroutine():
    await asyncio.sleep(1)

# Python 3.6 — появился create_task (вместо ensure_future)
task = asyncio.create_task(coroutine())

# Python 3.7 — появился asyncio.run (вместо ручного loop)
asyncio.run(coroutine())
```

Каждая версия убирала по одному "ручному" шагу. В 3.7 стало просто `asyncio.run()` — и всё.

---

## gather vs wait

Два способа запустить несколько задач и дождаться результата:

```python
# gather — запускает все, возвращает список результатов по порядку
results = await asyncio.gather(task1(), task2(), task3())

# wait — больше контроля: можно получить выполненные и невыполненные
done, pending = await asyncio.wait({task1(), task2()})
```

|                    | `gather`          | `wait`                                  |
| ------------------ | ----------------- | --------------------------------------- |
| Результат          | список по порядку | два множества: done / pending           |
| Исключения         | бросает сразу     | можно обработать по одному              |
| Когда использовать | обычно            | когда нужен контроль над каждой задачей |

---

## Реальный пример — загрузка изображений

Самый наглядный способ понять зачем нужен asyncio — сравнить синхронную и асинхронную загрузку файлов.

### Синхронно — 9-12 секунд

```python
import requests

def download_image(url):
    response = requests.get(url)
    filename = url.split("/")[-1]
    with open(filename, "wb") as f:
        f.write(response.content)

urls = [f"https://example.com/image_{i}.jpg" for i in range(10)]

for url in urls:
    download_image(url)  # каждый запрос ждёт предыдущего
```

```
запрос 1: [====ждём сеть====][запись]
запрос 2:                             [====ждём сеть====][запись]
запрос 3:                                                         [====ждём сеть====]
...
итого: сумма всех запросов
```

### Асинхронно — 1-2 секунды

```python
import asyncio
import aiohttp

async def fetch_content(url, session):
    async with session.get(url) as response:
        return await response.read()

def write_image(data, filename):
    with open(filename, "wb") as f:
        f.write(data)

async def main():
    urls = [f"https://example.com/image_{i}.jpg" for i in range(10)]

    async with aiohttp.ClientSession() as session:
        tasks = [asyncio.create_task(fetch_content(url, session)) for url in urls]
        results = await asyncio.gather(*tasks)

    for i, data in enumerate(results):
        write_image(data, f"image_{i}.jpg")  # запись синхронная — это ок

asyncio.run(main())
```

```
запрос 1: [====ждём сеть====]
запрос 2: [====ждём сеть====]   ← все летят одновременно
запрос 3: [====ждём сеть====]
...
итого: время самого медленного запроса
```

### Почему запись файлов синхронная — и это нормально

`write_image` — синхронная функция внутри асинхронного кода. Это допустимо когда операция **быстрая**. Запись файла на диск занимает миллисекунды — event loop не заметит.

Блокировать loop опасно только когда операция **медленная** (сеть, тяжёлые вычисления).

---

## Итого — полная картина

```
async def          →  объявить корутину
await              →  приостановить и отдать управление loop'у
create_task()      →  зарегистрировать корутину в event loop
gather()           →  запустить несколько задач параллельно
asyncio.run()      →  создать loop, запустить, закрыть

под капотом:
  asyncio.run()    →  loop.run_until_complete() + loop.close()
  await            →  yield from
  Task             →  обёртка над корутиной + Future
  event loop       →  while True: select() + next(task)
```

> Асинхронный код выглядит почти как синхронный.
> Разница только в `async`, `await` — и в том, что под капотом
> один поток обслуживает тысячи задач одновременно.

🔗 Связанные темы:
- [[03-event-loop]] — как loop работает изнутри
- [[07-асинхронность-на-генераторах]] — event loop своими руками
- [[08-корутины-и-yield-from]] — yield from как основа await
