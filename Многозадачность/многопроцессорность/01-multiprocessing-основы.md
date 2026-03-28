# 01 — Многопроцессорность: основы

> Настоящий параллелизм — несколько процессов на разных ядрах CPU

← [[Многозадачность/многопроцессорность/00-индекс]] | Следующий: [[02-race-condition]] →

---

## Что такое процесс

**Процесс** — это отдельный экземпляр программы со своей памятью и своим интерпретатором Python. В отличие от потоков — процессы **полностью изолированы**.

```
Процесс 1 (Django worker)    Процесс 2 (Django worker)
├── своя память              ├── своя память
├── свой GIL                 ├── свой GIL
└── своё CPU ядро            └── своё CPU ядро

→ реальный параллелизм, GIL не мешает
```

---

## Создание процессов

### Базовый пример

```python
from multiprocessing import Process

def worker(name):
    print(f"Процесс {name} работает")

if __name__ == "__main__":      # ← обязательно на Windows!
    p = Process(target=worker, args=("A",))
    p.start()
    p.join()
```

### Несколько процессов

```python
from multiprocessing import Process
import time

def cpu_task(n):
    total = sum(i ** 2 for i in range(n))
    print(f"Готово: {total}")

if __name__ == "__main__":
    processes = [
        Process(target=cpu_task, args=(10_000_000,))
        for _ in range(4)
    ]

    for p in processes:
        p.start()

    for p in processes:
        p.join()
```

---

## Pool — пул процессов

Создавать процесс для каждой задачи дорого. `Pool` создаёт пул заранее и переиспользует процессы:

```python
from multiprocessing import Pool

def square(n):
    return n ** 2

if __name__ == "__main__":
    with Pool(processes=4) as pool:

        # map — применить функцию к каждому элементу
        results = pool.map(square, range(10))
        print(results)  # [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

        # starmap — если функция принимает несколько аргументов
        results = pool.starmap(pow, [(2, 3), (3, 2), (4, 2)])
        print(results)  # [8, 9, 16]
```

---

## Передача данных между процессами

У каждого процесса своя память — данные нельзя просто передать через переменную. Нужны специальные механизмы.

### Queue — очередь

```python
from multiprocessing import Process, Queue

def producer(q):
    for i in range(5):
        q.put(i)
    q.put(None)  # сигнал завершения

def consumer(q):
    while True:
        item = q.get()
        if item is None:
            break
        print(f"Получено: {item}")

if __name__ == "__main__":
    q = Queue()
    p1 = Process(target=producer, args=(q,))
    p2 = Process(target=consumer, args=(q,))
    p1.start(); p2.start()
    p1.join(); p2.join()
```

### Pipe — двунаправленный канал

```python
from multiprocessing import Process, Pipe

def sender(conn):
    conn.send("привет от процесса")
    conn.close()

if __name__ == "__main__":
    parent_conn, child_conn = Pipe()
    p = Process(target=sender, args=(child_conn,))
    p.start()
    print(parent_conn.recv())   # "привет от процесса"
    p.join()
```

### Value и Array — общая память

```python
from multiprocessing import Process, Value, Array

def worker(val, arr):
    val.value = 42
    arr[0] = 100

if __name__ == "__main__":
    val = Value('i', 0)          # целое число
    arr = Array('i', [1, 2, 3])  # массив целых

    p = Process(target=worker, args=(val, arr))
    p.start()
    p.join()

    print(val.value)   # 42
    print(arr[:])      # [100, 2, 3]
```

---

## Когда использовать multiprocessing

```
✅ Подходит:
- CPU-bound задачи (математика, ML, шифрование, обработка изображений)
- нужен настоящий параллелизм на нескольких ядрах
- задачи независимы друг от друга

❌ Не подходит:
- IO-bound задачи → asyncio или threading эффективнее
- задачи с общим состоянием → сложный IPC
- много мелких задач → overhead на создание процессов
```

→ Следующий шаг: [[02-race-condition]] — проблема гонки данных в multiprocessing
