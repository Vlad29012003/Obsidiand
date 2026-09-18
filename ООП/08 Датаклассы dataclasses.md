# 🧠 Датаклассы (`dataclass`)

**Основная цель** — убрать шаблонный код для классов, которые просто хранят данные.

## Немного контекста

- Добавлены в Python 3.7 как часть стандартной библиотеки (PEP 557)
- Созданы для удобного моделирования данных без шаблонного кода
- В продакшне для сложных данных чаще используют `pydantic` (валидация + сериализация)
  или `pandas` (табличные данные) — но dataclass остаётся базой для простых структур



Без dataclass:
```python
class User:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def __repr__(self):
        return f"User(name={self.name}, age={self.age})"

    def __eq__(self, other): #нужен чтобы сравнивать объекты по значению полей
        return self.name == other.name and self.age == other.age
```

С dataclass:
```python
from dataclasses import dataclass

@dataclass
class User:
    name: str
    age: int
```

📌 `__init__`, `__repr__`, `__eq__` генерируются автоматически.

---

## Основные параметры `@dataclass`

```python
@dataclass(order=True, frozen=True)
class Point:
    x: float
    y: float
```

| Параметр      | Что делает                                       |
| ------------- | ------------------------------------------------ |
| `order=True`  | Добавляет `__lt__`, `__gt__` — можно сортировать |
| `frozen=True` | Объект неизменяемый, как `namedtuple`            |
| `eq=True`     | По умолчанию включён, генерирует `__eq__`        |

---

## Значения по умолчанию

```python
@dataclass
class User:
    name: str
    age: int = 18
    tags: list = field(default_factory=list)  # ← для мутабельных типов
```

📌 Нельзя писать `tags: list = []` — это общий объект для всех экземпляров.  
📌 Для мутабельных defaults всегда используй `field(default_factory=...)`.

---

## `field()` — тонкая настройка полей

```python
from dataclasses import dataclass, field

@dataclass
class User:
    name: str
    _id: int = field(default=0, repr=False, compare=False)
```

| Параметр        | Что делает                       |
| --------------- | -------------------------------- |
| `repr=False`    | Поле не попадёт в `__repr__`     |
| `compare=False` | Поле игнорируется в `__eq__`     |
| `init=False`    | Поле не принимается в `__init__` |

---

## `__post_init__` — логика после инициализации

```python
@dataclass
class User:
    name: str
    age: int

    def __post_init__(self):
        if self.age < 0:
            raise ValueError("age не может быть отрицательным")
```

📌 Аналог валидации в `__init__`, но не ломает автогенерацию.

---

## Практический паттерн — абстракция запросов/фильтров

```python
@dataclass
class FilterRequest:
    field: str
    value: str
    filter_type: str = "eq"  # eq, gt, lt, like

@dataclass
class SearchRequest:
    filters: list[FilterRequest] = field(default_factory=list)
    limit: int = 20
    offset: int = 0
```

📌 Вместо передачи кучи аргументов — передаёшь один объект.  
📌 Легко сериализовать, логировать, тестировать.

---

## dataclass vs namedtuple vs обычный класс

|                       | `dataclass`           | `namedtuple` | класс        |
| --------------------- | --------------------- | ------------ | ------------ |
| Мутабельность         | ✅ (или `frozen`)      | ❌            | ✅            |
| Автогенерация методов | ✅                     | ✅            | ❌            |
| Наследование          | ✅                     | ⚠️           | ✅            |
| Типизация             | ✅                     | ✅            | опционально  |
| Валидация             | через `__post_init__` | ❌            | в `__init__` |

---

## Когда использовать dataclass

✅ Простая структура данных без сложной логики  
✅ Нужна читаемость и типизация  
✅ Абстракция запросов/фильтров/конфигов  
✅ Хочешь структуру независимую от фреймворка — легко мигрировать  

❌ Нужна валидация и сериализация → `pydantic`  
❌ Табличные данные → `pandas`  
❌ Сложная бизнес-логика → обычный класс  



## Частые вопросы на собеседовании

**Q: Чем dataclass отличается от обычного класса?**  
A: Автоматически генерирует `__init__`, `__repr__`, `__eq__`. Меньше шаблонного кода.

**Q: Зачем `field(default_factory=list)` вместо `= []`?**  
A: `[]` — это один объект на все экземпляры. `default_factory` создаёт новый список для каждого.

**Q: Как добавить валидацию в dataclass?**  
A: Через `__post_init__` — вызывается автоматически после `__init__`.

**Q: Как сделать dataclass неизменяемым?**  
A: `@dataclass(frozen=True)` — попытка изменить поле вызовет `FrozenInstanceError`.
