 # 04 — async/await и корутины

> Синтаксис поверх всего — как писать асинхронный код по-человечески

← [[03-event-loop]] | [[Многозадачность/асинхронность под капотом/00-индекс]] →

---

## Что такое корутина

**Корутина** — функция, которую можно **приостановить** и **продолжить**. В отличие от обычной функции, которая запускается и работает до конца.

```python
# Обычная функция — запускается, работает, возвращает результат
def обычная():
    return 42

# Корутина — может приостанавливаться в точках await
async def корутина():
    await asyncio.sleep(1)  # ← точка паузы
    return 42
```

### Как выглядит выполнение

```
Обычная функция:
  вызов ──► [работа до конца] ──► возврат
  
Корутина:
  вызов ──► [работа] ──pause──► [работа] ──pause──► [работа] ──► возврат
                         ▲                    ▲
                    await точки — управление отдаётся event loop'у
```

---

## async def — объявление корутины

```python
async def fetch_user(user_id: int) -> dict:
    # это корутина
    data = await database.get(user_id)
    return data

# ВАЖНО: вызов корутины НЕ запускает её сразу
coro = fetch_user(42)   # создаёт объект корутины
result = await coro     # вот теперь запускает
```

---

## await — точка передачи управления

`await` делает две вещи:
1. Ждёт результата от другой корутины / Future
2. **Отдаёт управление event loop'у** пока ждёт

```python
async def main():
    print("до await")
    
    result = await asyncio.sleep(1)
    #               ▲
    #  event loop: "ок, пока он ждёт — займусь другими задачами"
    
    print("после await — прошла 1 секунда")
```

### Что можно передавать в await

```python
await корутина()           # другая async-функция
await asyncio.sleep(1)    # таймер
await asyncio.gather(...) # несколько задач сразу
await task                # объект Task
await future              # объект Future
```

---

## asyncio.gather — параллельное ожидание

```python
import asyncio
import aiohttp

async def fetch(session, url):
    async with session.get(url) as response:
        return await response.text()

async def main():
    urls = [
        "https://example.com/api/1",
        "https://example.com/api/2",
        "https://example.com/api/3",
    ]

    async with aiohttp.ClientSession() as session:
        # все три запроса летят одновременно
        results = await asyncio.gather(
            *[fetch(session, url) for url in urls]
        )
        # время = время самого медленного запроса, не сумма

    return results
```

### gather vs create_task

```python
# gather — удобно когда знаешь все задачи заранее
results = await asyncio.gather(task1(), task2(), task3())

# create_task — когда задачи появляются динамически
task = asyncio.create_task(some_coroutine())
# ... задача уже выполняется в фоне ...
result = await task  # ждём результат
```

---

## async with и async for

Для ресурсов, открытие/закрытие которых асинхронно:

```python
# async with — асинхронный контекстный менеджер
async with aiohttp.ClientSession() as session:
    response = await session.get(url)
    # session закроется асинхронно при выходе из блока

# async for — асинхронный итератор
async for message in websocket:
    print(message)  # ждём каждое сообщение асинхронно
```

---

## asyncio.run vs loop.run_until_complete

```python
# Современный способ (Python 3.7+) — всегда используй его
asyncio.run(main())

# Старый способ — только если нужен доступ к loop
loop = asyncio.get_event_loop()
loop.run_until_complete(main())
loop.close()
```

---

## Типичные ошибки

### 1. Забыть await

```python
# ❌ — корутина создана, но не выполнена
async def bad():
    result = fetch_data()  # вернёт объект корутины, не данные!

# ✅
async def good():
    result = await fetch_data()
```

### 2. Использовать синхронные библиотеки

```python
# ❌ — requests блокирует event loop
async def bad():
    import requests
    response = requests.get(url)  # блокировка!

# ✅ — aiohttp работает асинхронно
async def good():
    import aiohttp
    async with aiohttp.ClientSession() as s:
        response = await s.get(url)
```

### 3. Смешивать sync и async

```python
# ❌ — нельзя await в обычной функции
def sync_function():
    result = await coroutine()  # SyntaxError!

# ✅ — если нужно вызвать async из sync
def sync_function():
    result = asyncio.run(coroutine())
```

---

## Полный пример — асинхронный сервер

```python
import asyncio

async def handle_client(reader, writer):
    addr = writer.get_extra_info('peername')
    print(f"Подключился {addr}")

    while True:
        data = await reader.read(1024)  # ждём данные
        if not data:
            break

        message = data.decode()
        response = f"Получил: {message}"
        
        writer.write(response.encode())
        await writer.drain()  # ждём пока буфер отправится

    writer.close()
    print(f"Отключился {addr}")

async def main():
    server = await asyncio.start_server(
        handle_client,
        'localhost', 8080
    )
    print("Сервер запущен на localhost:8080")
    await server.serve_forever()

asyncio.run(main())
```

---

## Итоговый стек

```
твой код
async def, await, asyncio.gather
        │
        ▼
asyncio (event loop, Task, Future)
        │
        ▼
selectors (DefaultSelector)
        │
        ▼
epoll (Linux) / kqueue (macOS) / select (везде)
        │
        ▼
файловые дескрипторы (сокеты, файлы, пайпы)
        │
        ▼
операционная система
```

> `async/await` — это красивый синтаксис поверх `epoll`, который позволяет одному потоку обслуживать тысячи соединений, переключаясь между ними в точках `await`.

← [[03-event-loop]] | [[Многозадачность/асинхронность под капотом/00-индекс]] →
