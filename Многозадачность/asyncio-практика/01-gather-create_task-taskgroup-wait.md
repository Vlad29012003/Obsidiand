# 01 — Способы запуска и ожидания асинхронного кода

> gather, create_task, TaskGroup, wait, wait_for, ручной event loop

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

Когда задачи появляются **динамически** или нужно продолжать работу, пока задача выполняется в фоне:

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

## wait — низкоуровневое ожидание набора задач

В отличие от `gather`, `asyncio.wait` не возвращает результаты напрямую —
он возвращает два множества тасок: `done` и `pending`.

```python
import asyncio

async def worker(name, delay):
    await asyncio.sleep(delay)
    return name

async def main():
    tasks = [
        asyncio.create_task(worker("A", 2)),
        asyncio.create_task(worker("B", 1)),
        asyncio.create_task(worker("C", 3)),
    ]

    done, pending = await asyncio.wait(tasks)

    for task in done:
        print(task.result())

asyncio.run(main())
```

> Важно: `wait` принимает **Task-объекты**, не голые корутины
> (с Python 3.8+ передача корутин напрямую — deprecated / убрана).
> Поэтому задачи всегда оборачивают в `create_task` заранее.

### return_when — гибкое условие завершения

Главное отличие от `gather` — можно не ждать вообще все задачи:

```python
done, pending = await asyncio.wait(
    tasks,
    timeout=5,
    return_when=asyncio.FIRST_COMPLETED,   # вернуться после первой готовой
)
```

Варианты `return_when`:
- `ALL_COMPLETED` — ждать все (по умолчанию, как gather)
- `FIRST_COMPLETED` — вернуться, как только готова хотя бы одна
- `FIRST_EXCEPTION` — вернуться, как только одна упала с исключением

`pending` — задачи, которые ещё не завершились. Их надо либо дождаться,
либо отменить вручную:

```python
for task in pending:
    task.cancel()
```

### wait vs gather

|                    | `gather`                           | `wait`                                         |
| ------------------ | ---------------------------------- | ---------------------------------------------- |
| Возврат            | список результатов                 | `(done, pending)` — множества тасок            |
| Результат таски    | напрямую в списке                  | вручную через `task.result()`                  |
| Частичное ожидание | нет                                | да, через `return_when`                        |
| Исключения         | пробрасывает / `return_exceptions` | не бросает — исключение внутри `task.result()` |
| Принимает          | корутины и таски                   | только таски                                   |

На практике `wait` используют реже — в основном когда нужен именно
`FIRST_COMPLETED` / `FIRST_EXCEPTION` или частичный контроль над pending-задачами.
Для обычного "запустить всё и подождать" хватает `gather` или `TaskGroup`.

---

## wait_for — таймаут на одну корутину/таску

Оборачивает одну корутину/таску лимитом по времени:

```python
async def slow_operation():
    await asyncio.sleep(10)
    return "готово"

async def main():
    try:
        result = await asyncio.wait_for(slow_operation(), timeout=3)
        print(result)
    except TimeoutError:   # asyncio.TimeoutError в старых версиях
        print("не успели за 3 секунды")

asyncio.run(main())
```

Что происходит при таймауте:
- корутина/таска **отменяется** (`cancel()`) изнутри `wait_for`
- наружу летит `TimeoutError`

```
слишком долгая операция ──wait_for(timeout=3)──► TimeoutError, задача отменена
```

Частый паттерн — таймаут на сетевой запрос:

```python
try:
    data = await asyncio.wait_for(fetch_from_api(), timeout=5)
except TimeoutError:
    data = None  # fallback
```

---

## Ручной event loop

До `asyncio.run()` (появился в 3.7) это был стандартный способ запуска:

```python
loop = asyncio.get_event_loop()      # или asyncio.new_event_loop()
try:
    result = loop.run_until_complete(main())
finally:
    loop.close()
```

`asyncio.run()` — просто обёртка над этим же кодом (+ отмена оставшихся
тасок и закрытие loop по всем правилам).

### Методы loop, которые не доступны через asyncio.run()

```python
loop = asyncio.new_event_loop()

# запустить callback как можно скорее, с аргументами
loop.call_soon(callback, arg1, arg2)

# запустить callback через N секунд
loop.call_later(5, callback, arg1)

# запустить callback в конкретный момент времени
loop.call_at(loop.time() + 5, callback)

# создать задачу напрямую через loop (аналог create_task)
loop.create_task(some_coro())

loop.run_forever()   # крутится, пока не вызовут loop.stop()
```

> Аргументы в `call_soon` / `call_later` передаются **позиционно, отдельными
> параметрами** — не как `callback(arg1, arg2)`, а `call_soon(callback, arg1, arg2)`.
> Если нужны keyword-аргументы — оборачивать в `functools.partial`.

### Зачем это может понадобиться

- встроить asyncio в приложение, где уже крутится свой sync event loop (интеграция)
- нужен прямой доступ к методам loop: `call_later`, `call_soon`, `run_forever` / `run_until_complete`
- старый код / библиотеки, написанные до `asyncio.run()`
- тесты, где нужен контроль над жизненным циклом loop (создать — прогнать — закрыть вручную)

На практике сейчас это редкость — почти всегда достаточно `asyncio.run(main())`.

---

## Сравнение всех подходов

|                     | `create_task`              | `gather`                     | `TaskGroup`                                   | `wait`                                  | `wait_for`                            |
| ------------------- | -------------------------- | ---------------------------- | --------------------------------------------- | --------------------------------------- | ------------------------------------- |
| Python версия       | 3.7+                       | 3.4+                         | 3.11+                                         | 3.4+                                    | 3.4+                                  |
| Назначение          | запуск одной задачи в фоне | запуск нескольких, ждать все | запуск нескольких, структурная конкурентность | ожидание набора тасок с гибким условием | таймаут на одну корутину/таску        |
| Запуск задач        | по одной                   | все сразу                    | в блоке `async with`                          | ожидание уже созданных тасок            | одна корутина/таска                   |
| Результат           | через `await task`         | список по порядку            | через `task.result()`                         | через `task.result()` из `done`         | результат корутины или `TimeoutError` |
| Ошибки              | нужно ловить вручную       | `return_exceptions`          | `ExceptionGroup` + `except*`                  | не бросает — внутри `task.result()`     | `TimeoutError` при истечении          |
| Частичное ожидание  | —                          | ❌                            | ❌                                             | ✅ (`return_when`)                       | —                                     |
| Динамические задачи | ✅                          | ❌                            | ✅                                             | —                                       | —                                     |
| Читаемость          | средняя                    | хорошая                      | отличная                                      | низкая (низкоуровневый API)             | хорошая (узкая задача)                |

### Когда что выбирать

```
create_task  →  задачи появляются динамически
               нужно продолжать работу пока задача в фоне

gather       →  знаешь все задачи заранее
               нужна совместимость с Python < 3.11

TaskGroup    →  Python 3.11+
               нужна надёжная обработка ошибок
               предпочтительный современный подход

wait         →  нужен FIRST_COMPLETED / FIRST_EXCEPTION
               или ручной контроль над pending-задачами

wait_for     →  нужен таймаут на одну операцию (запрос, файл и т.п.)
```

### Ручной event loop — отдельная категория

Это не про "запуск нескольких корутин", а про низкоуровневый контроль
над самим циклом событий. Нужен редко — в основном при интеграции asyncio
в существующий sync-код или при работе с методами loop напрямую
(`call_soon`, `call_later`, `run_forever`).

→ Следующий шаг: [[02-примитивы-синхронизации]] — как синхронизировать корутины
