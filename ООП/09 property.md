# `property` — глубокое погружение

**Раздел:** ООП  
**Теги:** #python #ооп #property #дескриптор #senior

---

**`property`**  **делает метод класса доступным как атрибут»** — то есть превращает вызов метода (`obj.method()`) в обращение к атрибуту (`obj.attr`), сохраняя при этом возможность читать, менять и удалять значение через логику внутри.


## Зачем вообще нужен `property`?

Представь: ты написал класс с публичным атрибутом `age`. Всё работает. Потом понадобилась валидация — возраст не может быть отрицательным. Без `property` пришлось бы менять интерфейс (добавлять методы `get_age`, `set_age`), и весь код, который использовал `user.age`, сломается.

С `property` — ты меняешь только **реализацию внутри класса**, а внешний код (`user.age = 25`) остаётся прежним. Это называется принцип **Uniform Access** — клиент не знает и не должен знать, атрибут это или метод под капотом.

```python
# Было — просто атрибут
class User:
    def __init__(self, age):
        self.age = age  # никакой защиты

# Стало — с валидацией, но интерфейс тот же
class User:
    def __init__(self, age):
        self.age = age  # вызывает setter!

    @property
    def age(self):
        return self._age

    @age.setter
    def age(self, value):
        if value < 0:
            raise ValueError("Возраст не может быть отрицательным")
        self._age = value

u = User(25)   # OK
u.age = -1     # ValueError
```

---

## Базовый синтаксис: getter, setter, deleter

```python
class Person:
    def __init__(self, name):
        self._name = name  # _ означает "приватный, не трогай напрямую"

    @property
    def name(self):
        # Getter — срабатывает при чтении: person.name
        return self._name

    @name.setter
    def name(self, value):
        # Setter — срабатывает при записи: person.name = "Влад"
        if not isinstance(value, str):
            raise TypeError("Имя должно быть строкой")
        self._name = value

    @name.deleter
    def name(self):
        # Deleter — срабатывает при del person.name
        del self._name

p = Person("Влад")
print(p.name)   # Getter → "Влад"
p.name = "Max"  # Setter
del p.name      # Deleter
```

---

## Альтернативный синтаксис через `property()`

Декоратор `@property` — это просто удобная обёртка. Под капотом он вызывает встроенную функцию `property()`. Оба варианта делают одно и то же:

```python
class Person:
    def __init__(self, name):
        self._name = name

    def get_name(self):
        return self._name

    def set_name(self, value):
        if not isinstance(value, str):
            raise TypeError("Имя должно быть строкой")
        self._name = value

    def del_name(self):
        del self._name

    # Явный вызов property() — эквивалент декораторам выше
    name = property(get_name, set_name, del_name)
```

Синтаксис с декоратором читается чище, но знать оба варианта важно — иногда встречается в legacy-коде.

---

## Как работает под капотом — дескрипторный протокол

Это самое важное для Senior-уровня. `@property` — **не магия**. Это обычный класс, который реализует дескрипторный протокол: методы `__get__`, `__set__`, `__delete__`.

Дескриптор — это любой объект, у которого есть хотя бы один из этих методов. Когда ты делаешь `person.name`, Python видит, что `name` — это дескриптор, и вызывает его `__get__` вместо обычного возврата значения.

Вот упрощённая реализация `property` вручную — чтобы понять, что происходит:

```python
class MyProperty:
    def __init__(self, fget=None, fset=None, fdel=None):
        self.fget = fget
        self.fset = fset
        self.fdel = fdel

    def __get__(self, obj, objtype=None):
        if obj is None:
            # Обращение через КЛАСС, не через экземпляр: Person.name
            # Возвращаем сам дескриптор, а не значение
            return self
        return self.fget(obj)

    def __set__(self, obj, value):
        if self.fset is None:
            raise AttributeError("Нет setter'а — атрибут только для чтения")
        self.fset(obj, value)

    def __delete__(self, obj):
        if self.fdel is None:
            raise AttributeError("Нет deleter'а")
        self.fdel(obj)
```

**Ключевой момент:** `if obj is None: return self` — это защита от обращения через класс.

```python
p = Person("Влад")
p.name        # obj = p → вызывает fget(p) → возвращает "Влад"
Person.name   # obj = None → возвращает сам дескриптор (объект property)
```

На собеседовании могут спросить: *"Что вернёт `Person.name`?"* — вернёт объект `property`, а не значение.

---

## `cached_property` — вычисли один раз, кэшируй навсегда

Бывают свойства, которые дорого вычислять (запрос в БД, сложные расчёты). Каждый раз пересчитывать их при обращении — расточительно. Для этого есть `cached_property` из стандартной библиотеки.

```python
from functools import cached_property

class Circle:
    def __init__(self, radius):
        self.radius = radius

    @cached_property
    def area(self):
        print("Вычисляем площадь...")
        return 3.14159 * self.radius ** 2

c = Circle(5)
c.area  # → "Вычисляем площадь..." → 78.53...
c.area  # → 78.53... (без вычисления, взято из кэша)
```

**Как это работает:** `cached_property` при первом обращении кладёт результат прямо в `__dict__` экземпляра (`c.__dict__['area'] = 78.53`). При следующем обращении Python сначала смотрит в `__dict__`, находит там значение и возвращает его — до дескриптора даже не доходит.

**Ограничение:** не работает с классами, у которых есть `__slots__` (там нет `__dict__`).

---

## Property в наследовании — подводный камень

Если хочешь переопределить только setter в наследнике, нужно переопределить **весь property**, иначе Python не найдёт getter от родителя.

```python
class Base:
    @property
    def value(self):
        return 42

class Child(Base):
    # НЕПРАВИЛЬНО — только setter без getter приведёт к AttributeError при чтении
    @Base.value.setter
    def value(self, v):
        self._value = v

class Child(Base):
    # ПРАВИЛЬНО — переопределяем полностью, используем super() для getter
    @property
    def value(self):
        return super().value * 2

    @value.setter
    def value(self, v):
        self._value = v
```

---

## Лучшие практики

### 1. Используй `_` для приватных атрибутов

Одно подчёркивание — негласный договор: «не трогай это снаружи». `property` даёт публичный интерфейс, а сами данные лежат в `_атрибут`.

```python
class BankAccount:
    def __init__(self, balance):
        self._balance = balance  # данные — приватно

    @property
    def balance(self):
        return self._balance  # читать можно, писать — нет (нет setter'а)
```

### 2. Документируй property

`property` выглядит как атрибут, но ведёт себя как метод — это неочевидно. Добавь docstring, чтобы коллеги (и ты через полгода) понимали, что происходит.

```python
class Temperature:
    @property
    def celsius(self):
        """Температура в градусах Цельсия. Только для чтения."""
        return self._celsius
```

### 3. Кэшируй дорогие вычисления вручную, если нельзя `cached_property`

Если `cached_property` не подходит (например, нужен setter или используешь `__slots__`), кэшируй через `None`-флаг вручную.

```python
class DataAnalysis:
    def __init__(self, data):
        self._data = data
        self._stats = None  # кэш пустой

    @property
    def statistics(self):
        """Вычисляется один раз, потом берётся из кэша."""
        if self._stats is None:
            self._stats = compute_statistics(self._data)
        return self._stats
```

### 4. Не делай побочных эффектов в getter'е

Getter должен **только возвращать значение** — без логирования, без изменения состояния, без сетевых запросов. Иначе простое чтение `obj.value` будет делать что-то неожиданное.

```python
# ❌ Плохо — чтение атрибута пишет в лог, это сюрприз для пользователя класса
class Cache:
    @property
    def value(self):
        logger.info("Getting value")  # побочный эффект
        return self._value

# ✅ Хорошо — getter просто возвращает данные
class Cache:
    @property
    def value(self):
        return self._value
```

Если нужно логирование — делай это в методе с явным именем: `get_value_with_logging()`.

---

## Когда использовать `property`, а когда нет

**Используй `property` если:**
- нужна валидация при записи значения
- атрибут вычисляется на лету из других атрибутов
- нужна ленивая загрузка (вычисли только когда попросят)
- хочешь изменить реализацию без изменения публичного API
- нужен атрибут только для чтения (readonly)

**Не используй `property` если:**
- это простой атрибут без какой-либо логики — просто `self.name = name`
- getter делает дорогую операцию (запрос в БД, HTTP-запрос) — лучше явный метод `fetch_data()`, чтобы было понятно, что это не бесплатно
- в getter'е нужны побочные эффекты — используй обычный метод

| Ситуация                                     | Решение                   |
| -------------------------------------------- | ------------------------- |
| Валидация при записи                         | `@setter` с проверками    |
| Вычисляемый атрибут                          | `@property` без setter    |
| Дорогое вычисление, результат стабилен       | `@cached_property`        |
| Дорогое вычисление, нужен setter             | кэш через `None`-флаг     |
| Полный контроль (чтение + запись + удаление) | getter + setter + deleter |
| Простое поле без логики                      | обычный атрибут           |
| Дорогая операция с побочными эффектами       | обычный метод             |

---

## Вопросы с собеседований

**Q: Чем отличается `@property` от обычного метода?**  
A: Вызывается без скобок, как атрибут. Клиент не знает, что внутри есть логика.

**Q: Что вернёт `MyClass.some_property`?**  
A: Сам объект `property` (дескриптор), потому что `obj is None` и `__get__` возвращает `self`.

**Q: Можно ли сделать атрибут только для чтения?**  
A: Да — определить только getter без setter. При попытке записи — `AttributeError`.

**Q: Как `cached_property` хранит кэш?**  
A: Кладёт значение прямо в `__dict__` экземпляра. Дескриптор при следующем обращении вообще не вызывается.
