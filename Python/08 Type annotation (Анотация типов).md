
Аннотации типов — это способ **явно указать, какие типы данных ожидаются** в переменных, аргументах функций и возвращаемых значениях.

Важно:  
👉 **Аннотации не влияют на выполнение программы**  
👉 Python остаётся **динамически типизированным языком**  
👉 Типы используются **для анализа кода**, а не для его исполнения

## Типизация в Python: базовая идея

В Python тип данных присваивается **во время выполнения**, а не заранее, как в C++ или Java.  
Но начиная с Python 3.5 появилась возможность **подсказывать типы** — для:

- читаемости кода
- поиска ошибок
- автодополнения в IDE
- статического анализа (`mypy`, `pyright`)

## Базовые типы

Для аннотаций используются **сами встроенные типы Python**:

- `int`
- `float`
- `str`
- `bool`
- `complex`
- `bytes`
- и др.

### Пример

```python
def func(a: int, b: float) -> str:
    result: str = f"{a}, {b}"
    return result
```

Здесь:

- `a` — ожидается `int`
- `b` — ожидается `float`
- `-> str` — функция должна вернуть строку

⚠️ Python **не проверит это сам**, но IDE и линтеры — проверят.


## Параметризованные (Generic) типы

Для сложных структур данных используются **обобщённые типы (Generic)** — они позволяют указать, **из каких элементов состоит контейнер**.

### Пример: список чисел

```python
from typing import List

def func(n: int) -> List[int]:
    return list(range(n))
```
`List[int]` означает:  
➡ список, содержащий **только `int`**


## Основные Generic-типы из `typing`

Контейнеры:

- `List[T]`
- `Set[T]`
- `FrozenSet[T]`
- `Deque[T]`
- `Dict[K, V]`
- `DefaultDict[K, V]`
- `OrderedDict[K, V]`
- `ChainMap[K, V]`
- `Counter[T]`

Пример:

`Dict[str, int]`

➡ словарь, где:

- ключи — `str`
- значения — `int`

## Абстрактные типы (Protocols по смыслу)

Иногда нам **не важно, что за объект**, важно — **что он умеет**.

### Примеры:

- `Iterable[T]` — объект можно перебирать (`__iter__`)
- `Mapping[K, V]` — объект ведёт себя как словарь
- `Sequence[T]` — упорядоченная коллекция

```python
from typing import Iterable

def print_all(items: Iterable[str]) -> None:
    for item in items:
        print(item)

```

Здесь `items` может быть:

- `list`
- `tuple`
- `set`
- генератор

## Собственные Generic-типы

Можно создавать **свои обобщённые классы** с помощью `TypeVar`.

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

```

Использование:

```python
s = Stack[int]()
s.push(10)
s.push(20)
```

Теперь `Stack[int]`:

- принимает **только `int`**
- возвращает `int`

## Generic + абстрактные классы

Можно комбинировать `Generic` с абстрактными типами:

```python
from typing import TypeVar, Mapping, Iterator

K = TypeVar("K")
V = TypeVar("V")

class MyMap(Mapping[K, V]):
    def __getitem__(self, key: K) -> V:
        ...

    def __iter__(self) -> Iterator[K]:
        ...

    def __len__(self) -> int:
        ...

```


## Зачем вообще нужна типизация

### Основные цели:

1. Подсказать разработчику ожидаемые типы
2. Найти ошибки **до запуска программы**
3. Улучшить автодополнение
4. Упростить рефакторинг
5. Сделать код самодокументируемым


## Pydantic и типизация

`Pydantic` использует аннотации типов **для валидации данных во время выполнения**.

## Опасность мутации типов в Pydantic

```python
from pydantic import BaseModel, validator

class User(BaseModel):
    name: str
    age: int

    @validator("age")
    def validate_age(cls, value):
        return str(value)

```

```python
User(name="Brian", age=33)
# age = "33" (str)
```

❌ Нарушается контракт типов  
❌ Возможны скрытые баги  
✔ Лучше **не менять тип данных при валидации**

## Нововведения Python 3.9+

Начиная с Python 3.9 можно **не использовать `typing.List` и `typing.Dict`**.

```python
def func(data: dict[str, list[int]]) -> None:
    ...
```

Раньше:

```python
from typing import Dict, List
Dict[str, List[int]]
```

Теперь:

`dict[str, list[int]]`

✔ Короче  
✔ Читаемее  
✔ Рекомендуется