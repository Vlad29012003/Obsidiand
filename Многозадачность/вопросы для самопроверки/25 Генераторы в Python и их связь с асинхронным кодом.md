
**Генератор** — функция с `yield` которая возвращает значения по одному, сохраняя состояние между вызовами:

```python
def counter(n):
    for i in range(n):
        yield i   # приостанавливается, отдаёт значение

g = counter(3)
next(g)   # → 0
next(g)   # → 1
next(g)   # → 2
```

**Связь с асинхронностью — прямая и историческая:**

`async/await` вырос из генераторов. В Python 3.4 корутины писались через `yield from`:

```python
# Python 3.4
@asyncio.coroutine
def old_coroutine():
    result = yield from asyncio.sleep(1)   # yield from = будущий await

# Python 3.5+
async def new_coroutine():
    result = await asyncio.sleep(1)        # то же самое, новый синтаксис
```

**Под капотом `await` — это `yield from`:**

- `yield` передаёт контроль из генератора наружу
- `yield from` создаёт прозрачный канал к подгенератору
- `await` делает то же что `yield from` — передаёт контроль event loop'у

**Генераторы как основа event loop:**

```python
# Round Robin на генераторах — прототип event loop
from collections import deque

def task_a():
    print("A: шаг 1"); yield
    print("A: шаг 2"); yield

def task_b():
    print("B: шаг 1"); yield
    print("B: шаг 2"); yield

queue = deque([task_a(), task_b()])
while queue:
    task = queue.popleft()
    try:
        next(task)        # ← это и есть event loop в 3 строках
        queue.append(task)
    except StopIteration:
        pass
```