

### asyncio.run()

Главная точка входа в асинхронный код. Создаёт новый event loop, запускает корутину, закрывает loop:

```python
async def main():
    await asyncio.sleep(1)
    print("готово")

asyncio.run(main())   # создать loop → запустить main() → закрыть loop
```

**Что делает под капотом:**

```python
# asyncio.run(coro) эквивалентно:
loop = asyncio.new_event_loop()
asyncio.set_event_loop(loop)
try:
    return loop.run_until_complete(coro)
finally:
    loop.close()
```

**Важно:** `asyncio.run()` всегда создаёт **новый** event loop. Нельзя вызвать из уже работающего loop — используй `await` внутри async кода.


### asyncio.run_in_executor()

Запускает синхронную функцию в пуле потоков или процессов, не блокируя event loop:

```python
import asyncio
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor

# ThreadPoolExecutor — для IO-bound синхронного кода
async def read_files():
    loop = asyncio.get_event_loop()
    executor = ThreadPoolExecutor(max_workers=4)

    results = await asyncio.gather(
        loop.run_in_executor(executor, open("f1.txt").read),
        loop.run_in_executor(executor, open("f2.txt").read),
    )
    return results

# ProcessPoolExecutor — для CPU-bound кода
async def compute():
    loop = asyncio.get_event_loop()

    with ProcessPoolExecutor(max_workers=4) as executor:
        result = await loop.run_in_executor(
            executor,
            heavy_computation,   # функция
            data                 # аргумент
        )
    return result

# None = использовать дефолтный ThreadPoolExecutor
async def simple():
    loop = asyncio.get_event_loop()
    result = await loop.run_in_executor(None, blocking_func, arg)
```

**`asyncio.to_thread()`** (Python 3.9+) — более удобная обёртка над `run_in_executor(None, ...)`:

```python
# вместо:
loop = asyncio.get_event_loop()
result = await loop.run_in_executor(None, blocking_func, arg)

# можно:
result = await asyncio.to_thread(blocking_func, arg)
```