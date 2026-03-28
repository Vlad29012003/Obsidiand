
### async with — асинхронный контекстный менеджер

Используется когда **вход и выход** из контекста требуют IO операций:

```python
# обычный with — синхронный
with open("file.txt") as f:
    data = f.read()

# async with — асинхронный
async with aiofiles.open("file.txt") as f:
    data = await f.read()

# HTTP сессия
async with aiohttp.ClientSession() as session:
    async with session.get(url) as response:
        data = await response.json()
```


### async for — асинхронный итератор

Используется когда **каждый следующий элемент** требует IO операции:

```python
# обычный for — синхронный
for line in file:
    process(line)

# async for — асинхронный
async for message in websocket:
    await process(message)   # каждое сообщение ждём асинхронно

# асинхронная пагинация
async for page in api.get_pages():
    await save(page)
```
