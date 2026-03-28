# 01 — gather, create_task, TaskGroup

> Три способа запустить несколько корутин — и когда что использовать

← [[Многозадачность/asyncio-практика/00-индекс]] | Следующий: [[02-примитивы-синхронизации]] →

---

## Корутина vs Task — главное различие

```python
async def fetch():
    await asyncio.sleep(1)
    return "данные"

# Корутина — описание работы, не запущена
coro = fetch()

# Task — уже запущена в event loop, выполняется прямо сейчас
task = asyncio.create_task(fetch())
```

```
Корутина:  [описание]──await──►[запускается]
Task:      [описание]──create_task──►[запущена сразу, в фоне]
```

> Корутина запускается только когда её `await`-ят.
> Task запускается сразу при создании — `await` только ждёт результата.

---

## create_task — запуск в фоне

```python
import asyncio

async def worker(name, delay):
    print(f"{name}: старт")
    await asyncio.sleep(delay)
    print(f"{name}: конец")
    return name

async def main():
    # создаём задачи — они начинают выполняться сразу
    task1 = asyncio.create_task(worker("A", 2))
    task2 = asyncio.create_task(worker("B", 1))
    task3 = asyncio.create_task(worker("C", 3))

    print("Задачи созданы, продолжаем основной код")

    # ждём все три
    r1 = await task1
    r2 = await task2
    r3 = await task3
    print(f"Результаты: {r1}, {r2}, {r3}")

asyncio.run(main())
```

```
Задачи созданы, продолжаем основной код
A: старт
B: старт
C: старт
B: конец   ← через 1 сек
A: конец   ← через 2 сек
C: конец   ← через 3 сек
Результаты: A, B, C
```

### Когда использовать create_task

Когда задачи появляются **динамически** или нужно продолжать работу пока задача выполняется в фоне:

```python
async def main():
    # запустили фоновую задачу
    bg_task = asyncio.create_task(background_job())

    # делаем что-то ещё пока она работает
    await do_other_work()

    # теперь ждём результат
    result = await bg_task
```

---

## gather — запустить все и ждать

```python
import asyncio

async def download(name, delay):
    await asyncio.sleep(delay)
    return f"{name} готов"

async def main():
    # все три запускаются одновременно
    results = await asyncio.gather(
        download("файл1", 2),
        download("файл2", 1),
        download("файл3", 3),
    )
    # результаты В ПОРЯДКЕ ПЕРЕДАЧИ, не завершения
    print(results)  # ["файл1 готов", "файл2 готов", "файл3 готов"]
    # общее время: ~3 сек, не 6 сек

asyncio.run(main())
```

### return_exceptions — не останавливаться при ошибке

```python
async def risky(n):
    if n == 2:
        raise ValueError(f"ошибка в задаче {n}")
    return f"задача {n} готова"

async def main():
    results = await asyncio.gather(
        risky(1),
        risky(2),
        risky(3),
        return_exceptions=True   # ошибки как значения, не исключения
    )
    for r in results:
        if isinstance(r, Exception):
            print(f"Ошибка: {r}")
        else:
            print(f"Успех: {r}")

# Успех: задача 1 готова
# Ошибка: ошибка в задаче 2
# Успех: задача 3 готова
```

По умолчанию без `return_exceptions=True` — первая же ошибка отменяет `gather`.

---

## TaskGroup — gather на стероидах (Python 3.11+)

`TaskGroup` — современная замена `gather`. Более надёжная обработка ошибок, лучшая читаемость:

```python
import asyncio

async def worker(name, delay):
    await asyncio.sleep(delay)
    return name

async def main():
    async with asyncio.TaskGroup() as tg:
        task1 = tg.create_task(worker("A", 2))
        task2 = tg.create_task(worker("B", 1))
        task3 = tg.create_task(worker("C", 3))
    # выход из блока — все задачи завершены

    print(task1.result(), task2.result(), task3.result())

asyncio.run(main())
```

### Обработка исключений в TaskGroup

```python
async def main():
    try:
        async with asyncio.TaskGroup() as tg:
            tg.create_task(good_task())
            tg.create_task(bad_task())    # выбросит ValueError
    except* ValueError as eg:
        print(f"Поймали: {eg.exceptions}")
        # except* — новый синтаксис для ExceptionGroup
```

При ошибке в одной задаче — `TaskGroup` дожидается остальных и собирает **все** ошибки в `ExceptionGroup`.

---

## Сравнение трёх подходов

|                     | `create_task`        | `gather`            | `TaskGroup`                  |
| ------------------- | -------------------- | ------------------- | ---------------------------- |
| Python версия       | 3.7+                 | 3.4+                | 3.11+                        |
| Запуск задач        | по одной             | все сразу           | в блоке `async with`         |
| Результат           | через `await task`   | список по порядку   | через `task.result()`        |
| Ошибки              | нужно ловить вручную | `return_exceptions` | `ExceptionGroup` + `except*` |
| Динамические задачи | ✅                    | ❌                   | ✅                            |
| Читаемость          | средняя              | хорошая             | отличная                     |

### Когда что выбирать

```
create_task  →  задачи появляются динамически
               нужно продолжать работу пока задача в фоне

gather       →  знаешь все задачи заранее
               нужна совместимость с Python < 3.11

TaskGroup    →  Python 3.11+
               нужна надёжная обработка ошибок
               предпочтительный современный подход
```

→ Следующий шаг: [[02-примитивы-синхронизации]] — как синхронизировать корутины
