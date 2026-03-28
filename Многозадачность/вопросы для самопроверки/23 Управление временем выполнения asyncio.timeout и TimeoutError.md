
**`asyncio.wait_for()`** — отменяет задачу если не завершилась за timeout:

```python
import asyncio

async def slow():
    await asyncio.sleep(10)
    return "готово"

async def main():
    try:
        result = await asyncio.wait_for(slow(), timeout=3.0)
    except asyncio.TimeoutError:
        print("Превышен таймаут — задача отменена")
```

При таймауте задача **автоматически отменяется** через `task.cancel()` — внутри корутины в точке `await` поднимается `CancelledError`.

**`asyncio.timeout()`** (Python 3.11+) — контекстный менеджер, более гибкий:

```python
async def main():
    try:
        async with asyncio.timeout(3.0):
            result = await slow()
            await another_slow()   # таймаут распространяется на весь блок
    except TimeoutError:
        print("Блок превысил 3 секунды")
```

**Динамическое управление таймаутом:**

```python
async def main():
    async with asyncio.timeout(10.0) as cm:
        await first_operation()
        # продлить таймаут на лету
        cm.reschedule(asyncio.get_event_loop().time() + 5.0)
        await second_operation()
```

**Важно:** `TimeoutError` и `asyncio.TimeoutError` — одно и то же начиная с Python 3.11. Раньше `asyncio.TimeoutError` был отдельным классом.