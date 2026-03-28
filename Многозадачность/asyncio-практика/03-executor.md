# 03 — Executor

> Как запускать синхронный блокирующий код внутри asyncio

← [[02-примитивы-синхронизации]] | [[Многозадачность/asyncio-практика/00-индекс]] →

---

## Проблема — не весь код можно await-ить

Asyncio эффективен только с **неблокирующим кодом**. Но в реальных проектах всегда есть синхронные библиотеки:

```python
import asyncio
import time

async def main():
    print("старт")
    time.sleep(3)        # ❌ блокирует весь event loop на 3 секунды!
    print("конец")       # все другие корутины тоже заморожены
```

Синхронный `time.sleep()` внутри async функции **замораживает event loop** — никакие другие корутины не выполняются.

---

## Решение — Executor

**Executor** — запускает блокирующий код в отдельном потоке или процессе, не блокируя event loop:

```python
import asyncio
import time

def blocking_task():
    time.sleep(3)           # выполняется в отдельном потоке
    return "готово"

async def main():
    loop = asyncio.get_event_loop()

    # запускаем блокирующую функцию в executor
    result = await loop.run_in_executor(None, blocking_task)
    # None = использовать дефолтный ThreadPoolExecutor

    print(result)           # "готово"

asyncio.run(main())
```

Пока `blocking_task` работает в потоке — event loop **свободен** и выполняет другие корутины.

---

## Два вида Executor

### ThreadPoolExecutor — для IO-bound синхронного кода

```python
import asyncio
from concurrent.futures import ThreadPoolExecutor

def read_file(path):
    with open(path) as f:
        return f.read()

async def main():
    executor = ThreadPoolExecutor(max_workers=4)
    loop = asyncio.get_event_loop()

    # несколько файлов одновременно
    results = await asyncio.gather(
        loop.run_in_executor(executor, read_file, "file1.txt"),
        loop.run_in_executor(executor, read_file, "file2.txt"),
        loop.run_in_executor(executor, read_file, "file3.txt"),
    )
```

### ProcessPoolExecutor — для CPU-bound кода

```python
import asyncio
from concurrent.futures import ProcessPoolExecutor

def heavy_computation(n):
    return sum(i ** 2 for i in range(n))

async def main():
    loop = asyncio.get_event_loop()

    with ProcessPoolExecutor(max_workers=4) as executor:
        # тяжёлые вычисления в отдельных процессах
        results = await asyncio.gather(
            loop.run_in_executor(executor, heavy_computation, 10_000_000),
            loop.run_in_executor(executor, heavy_computation, 10_000_000),
            loop.run_in_executor(executor, heavy_computation, 10_000_000),
        )
    print(results)
```

---

## asyncio.to_thread — удобная обёртка (Python 3.9+)

Более современный и читаемый способ запустить синхронную функцию в потоке:

```python
import asyncio
import requests   # синхронная библиотека

def fetch_sync(url):
    return requests.get(url).text

async def main():
    # вместо loop.run_in_executor(None, fetch_sync, url)
    result = await asyncio.to_thread(fetch_sync, "https://example.com")
    print(result)
```

---

## Когда что использовать

| Ситуация                                   | Решение                                        |
| ------------------------------------------ | ---------------------------------------------- |
| Синхронная библиотека без async версии     | `asyncio.to_thread()` или `ThreadPoolExecutor` |
| Блокирующий IO (файлы, старые драйверы БД) | `ThreadPoolExecutor`                           |
| Тяжёлые CPU вычисления внутри asyncio      | `ProcessPoolExecutor`                          |
| Есть async версия библиотеки               | просто `await` — не нужен executor             |

---

## Реальный пример — смешиваем sync и async

```python
import asyncio
import aiohttp       # async HTTP
import aiofiles      # async файлы
from concurrent.futures import ThreadPoolExecutor

def process_image(data: bytes) -> bytes:
    """Синхронная CPU-bound обработка изображения"""
    # PIL, OpenCV и т.д. — нет async версий
    import time
    time.sleep(0.1)   # имитация обработки
    return data

async def download_and_process(session, url, executor):
    loop = asyncio.get_event_loop()

    # async скачиваем
    async with session.get(url) as resp:
        data = await resp.read()

    # sync обрабатываем в executor (не блокируем loop)
    processed = await loop.run_in_executor(executor, process_image, data)

    # async сохраняем
    async with aiofiles.open(f"output_{url[-5:]}.jpg", "wb") as f:
        await f.write(processed)

async def main():
    urls = [f"https://example.com/img/{i}" for i in range(10)]

    with ProcessPoolExecutor(max_workers=4) as executor:
        async with aiohttp.ClientSession() as session:
            await asyncio.gather(
                *[download_and_process(session, url, executor) for url in urls]
            )
```

---

## Итого

```
Синхронный код внутри async  →  блокирует event loop  →  плохо

Решение — executor:
  ThreadPoolExecutor  →  синхронный IO-bound код
  ProcessPoolExecutor →  CPU-bound вычисления
  asyncio.to_thread   →  удобная обёртка (Python 3.9+)

event loop остаётся свободным пока executor работает в фоне
```

← [[02-примитивы-синхронизации]] | [[Многозадачность/asyncio-практика/00-индекс]] →
