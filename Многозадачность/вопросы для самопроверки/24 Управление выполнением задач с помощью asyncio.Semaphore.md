
`Semaphore` — счётчик который ограничивает **число корутин** работающих с ресурсом одновременно.

**Как работает:**

```
Semaphore(3) → счётчик = 3

корутина входит (async with sem): счётчик -= 1  →  2
корутина входит:                  счётчик -= 1  →  1
корутина входит:                  счётчик -= 1  →  0
корутина пытается войти:          счётчик = 0   →  ЖДЁТ

корутина выходит:                 счётчик += 1  →  1  →  ожидающая продолжает
```

**Типичный пример — ограничение запросов к API:**

```python
import asyncio
import aiohttp

sem = asyncio.Semaphore(5)   # не более 5 одновременных запросов

async def fetch(session, url):
    async with sem:                        # захватить слот
        async with session.get(url) as r:
            return await r.text()
        # слот освобождается автоматически

async def main():
    urls = [f"https://api.example.com/{i}" for i in range(100)]
    async with aiohttp.ClientSession() as session:
        results = await asyncio.gather(
            *[fetch(session, url) for url in urls]
        )
    # 100 запросов, но не более 5 одновременно
```

**BoundedSemaphore** — то же самое но выбрасывает ошибку если `release()` вызван больше раз чем `acquire()`. Защищает от багов:

```python
sem = asyncio.BoundedSemaphore(5)
```