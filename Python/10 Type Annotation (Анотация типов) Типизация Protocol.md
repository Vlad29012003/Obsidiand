# 09 🏷️ Type Annotation (Аннотация типов)

Аннотации типов — это способ **явно указать, какие типы данных ожидаются** в переменных, аргументах функций и возвращаемых значениях.

👉 **Аннотации не влияют на выполнение программы**
👉 Python остаётся **динамически типизированным языком**
👉 Типы используются **для анализа кода**, а не для его исполнения

---

## Типизация в Python: базовая идея

В Python тип данных присваивается **во время выполнения**, а не заранее, как в C++ или Java.
Но начиная с Python 3.5 появилась возможность **подсказывать типы** — для:

- читаемости кода
- поиска ошибок
- автодополнения в IDE
- статического анализа (`mypy`, `pyright`)

---

## Базовые типы

Для аннотаций используются **сами встроенные типы Python**:

- `int`
- `float`
- `str`
- `bool`
- `complex`
- `bytes`

```python
def func(a: int, b: float) -> str:
    result: str = f"{a}, {b}"
    return result
```

- `a` — ожидается `int`
- `b` — ожидается `float`
- `-> str` — функция должна вернуть строку

⚠️ Python **не проверит это сам**, но IDE и линтеры — проверят.

---

## Параметризованные (Generic) типы

Для сложных структур данных используются **обобщённые типы (Generic)** — они позволяют указать, **из каких элементов состоит контейнер**.

```python
from typing import List

def func(n: int) -> List[int]:
    return list(range(n))
```

`List[int]` означает: список, содержащий **только `int`**

### Основные Generic-типы из `typing`

| Тип                 | Описание               |
| ------------------- | ---------------------- |
| `List[T]`           | список                 |
| `Set[T]`            | множество              |
| `FrozenSet[T]`      | неизменяемое множество |
| `Deque[T]`          | двусторонняя очередь   |
| `Dict[K, V]`        | словарь                |
| `DefaultDict[K, V]` | словарь с дефолтом     |
| `OrderedDict[K, V]` | упорядоченный словарь  |
| `Counter[T]`        | счётчик                |

`Dict[str, int]` — словарь, где ключи `str`, значения `int`

---

## Абстрактные типы

Иногда нам **не важно, что за объект**, важно — **что он умеет**:

- `Iterable[T]` — объект можно перебирать (`__iter__`)
- `Mapping[K, V]` — объект ведёт себя как словарь
- `Sequence[T]` — упорядоченная коллекция

```python
from typing import Iterable

def print_all(items: Iterable[str]) -> None:
    for item in items:
        print(item)

# items может быть list, tuple, set, генератор
```

---

## Собственные Generic-типы (TypeVar)

```python
from typing import TypeVar, Generic, List

T = TypeVar("T")

class Stack(Generic[T]):
    def __init__(self) -> None:
        self.items: List[T] = []

    def push(self, item: T) -> None:
        self.items.append(item)

    def pop(self) -> T:
        return self.items.pop()

    def empty(self) -> bool:
        return not self.items

s = Stack[int]()
s.push(10)   # ✅
s.push("x")  # ❌ mypy ругается
```

---

## Нововведения Python 3.9+

Начиная с Python 3.9 можно **не импортировать из `typing`**:

```python
# Раньше (до 3.9)
from typing import Dict, List
def func(data: Dict[str, List[int]]) -> None: ...

# Теперь (3.9+)
def func(data: dict[str, list[int]]) -> None: ...
```

✔ Короче, читаемее, рекомендуется

---

## Duck Typing vs Static Typing

### Duck Typing — как Python думает по умолчанию

Название пришло от фразы:
> "Если оно ходит как утка и крякает как утка — это утка"

Python не спрашивает **что это за объект**. Он спрашивает **умеет ли объект делать то, что нужно**:

```python
def make_sound(animal):
    animal.speak()  # нам всё равно кто это

class Dog:
    def speak(self): print("Woof")

class Cat:
    def speak(self): print("Meow")

class Robot:
    def speak(self): print("Beep")

make_sound(Dog())    # Woof
make_sound(Cat())    # Meow
make_sound(Robot())  # Beep — хотя Robot не животное!
```

> Python не проверяет тип — он просто вызывает `.speak()`. Если метод есть — работает. Если нет — `AttributeError` в рантайме.

**Проблема:** ошибки обнаруживаются только во время выполнения:

```python
def process(items):
    for item in items:   # а вдруг items — не итерируемый?
        print(item)

process(42)  # TypeError — но только когда запустишь
```

---

### Static Typing — типизация через аннотации

Ты явно говоришь что ожидаешь — `mypy`/`pyright` находят ошибки **до запуска**:

```python
def process(items: list[str]) -> None:
    for item in items:
        print(item)

process(42)  # mypy сразу: Argument 1 has incompatible type "int"
```

> Python **всё равно не проверяет это в рантайме**. Аннотации — подсказки для инструментов, не для интерпретатора.

---

### Protocol — лучшее из двух миров

`Protocol` позволяет совместить duck typing и статическую типизацию. Описываешь **не класс, а то что объект умеет делать**:

```python
from typing import Protocol

class Speakable(Protocol):
    def speak(self) -> str: ...

def make_sound(animal: Speakable) -> None:
    print(animal.speak())

class Dog:
    def speak(self) -> str:
        return "Woof"

# Dog нигде не наследует Speakable — но mypy доволен ✅
make_sound(Dog())
```

> Это называется **structural subtyping** — тип проверяется по структуре (что умеет), а не по наследованию (кто такой).

### Сравнение подходов

|                      | Duck Typing        | Static Typing   | Protocol   |
| -------------------- | ------------------ | --------------- | ---------- |
| **Проверка**         | В рантайме         | До запуска      | До запуска |
| **Гибкость**         | Максимальная       | Жёсткая         | Гибкая     |
| **Ошибки**           | Поздно             | Рано            | Рано       |
| **Наследование**     | Не нужно           | Нужно           | Не нужно   |
| **Где используется** | Скрипты, прототипы | Большие проекты | Библиотеки |

### Простое правило

```
Маленький скрипт / прототип   →  duck typing, без аннотаций
Командный проект / библиотека  →  аннотации + mypy
Пишешь интерфейс для других   →  Protocol
```

---

## Pydantic и типизация

`Pydantic` использует аннотации типов **для валидации данных во время выполнения**.

```python
from pydantic import BaseModel, validator

class User(BaseModel):
    name: str
    age: int

    @validator("age")
    def validate_age(cls, value):
        return str(value)  # ❌ возвращаем str вместо int!

User(name="Brian", age=33)
# age = "33" (str) — нарушен контракт типов
```

❌ Нарушается контракт типов
❌ Возможны скрытые баги
✔ Лучше **не менять тип данных при валидации**

---

## Зачем вообще нужна типизация

1. Подсказать разработчику ожидаемые типы
2. Найти ошибки **до запуска программы**
3. Улучшить автодополнение в IDE
4. Упростить рефакторинг
5. Сделать код самодокументируемым
