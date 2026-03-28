
Асинхронный контекстный менеджер реализует два метода:

- `__aenter__()` — вызывается при входе в `async with`, может быть корутиной
- `__aexit__()` — вызывается при выходе, может быть корутиной

```python
class AsyncDBConnection:
    async def __aenter__(self):
        self.conn = await db.connect()   # async операция при входе
        return self.conn

    async def __aexit__(self, exc_type, exc_val, exc_tb):
        await self.conn.close()          # async операция при выходе
        return False   # False = не подавлять исключения

# использование
async def main():
    async with AsyncDBConnection() as conn:
        result = await conn.query("SELECT * FROM users")
    # __aexit__ вызван автоматически, соединение закрыто
```

**Что происходит под капотом:**

```python
# async with obj: эквивалентно:
conn = await obj.__aenter__()
try:
    # тело блока
except Exception as e:
    await obj.__aexit__(type(e), e, e.__traceback__)
else:
    await obj.__aexit__(None, None, None)
```

**`@asynccontextmanager`** — создать async контекстный менеджер через генератор:

```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def managed_resource():
    resource = await acquire()   # __aenter__
    try:
        yield resource
    finally:
        await release(resource)  # __aexit__

async with managed_resource() as r:
    await r.use()
```