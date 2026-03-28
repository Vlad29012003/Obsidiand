
## 🚀 1. Declarative Base

В SQLAlchemy 2.0 рекомендуют использовать `declarative_base()` или новый стиль через `DeclarativeBase`.

```python
from sqlalchemy.orm import DeclarativeBase

class Base(DeclarativeBase):
    pass

```

Теперь все модели будут наследоваться от `Base`.


## 🏗️ 2. Создание модели

Пример простой модели `User`:

```python
from sqlalchemy import Integer, String, DateTime, func
from sqlalchemy.orm import Mapped, mapped_column
from datetime import datetime

class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(Integer, primary_key=True, index=True)
    username: Mapped[str] = mapped_column(String(50), unique=True, nullable=False)
    email: Mapped[str] = mapped_column(String(100), nullable=False)
    created_at: Mapped[datetime] = mapped_column(DateTime, default=func.now())
```

## 🔑 3. Основные типы колонок

- `Integer` → целые числа
- `String(length)` → строки фиксированной длины
- `Text` → длинные тексты
- `DateTime` → дата и время
- `Boolean` → логическое значение
- `Float` → числа с плавающей точкой

## ⚙️ 4. Ограничители и параметры колонок

- `primary_key=True` → первичный ключ
- `nullable=False` → поле обязательно
- `default=value` → значение по умолчанию
- `unique=True` → уникальное значение
- `index=True` → создаёт индекс для быстрого поиска


## 🔑 Почему указываем и `Mapped[int]`, и `Integer`?

- `Mapped[int]` → для Python и IDE (type hints, автодополнение, mypy).
- `Integer` → для базы данных (SQL тип).

То есть:

- `Mapped[int]` отвечает за **Python‑уровень** (какой тип данных будет в объекте).
- `mapped_column(Integer)` отвечает за **SQL‑уровень** (какой тип будет в таблице).


**Разница default vs server_default:**

- `default` - Python функция, выполняется на стороне приложения
- `server_default` - SQL функция (func.now()), выполняется на стороне БД