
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



## Primary Key best practice

- `int` → проще, быстрее
- `UUID` → лучше для распределённых систем


# ❌ Анти-паттерны — почему это плохо

## 1. Бизнес-логика в моделях

```python
class User(Base):
    ...

    def create_order(self):
        # логика создания заказа
```
### Почему плохо:

👉 ORM-модель = слой хранения (data layer)  
👉 бизнес-логика = слой сервиса (service layer)


Проблемы:

- нарушается **разделение ответственности (SRP)**
- модель начинает зависеть от других моделей / сервисов
- сложно тестировать (нужна БД)
- трудно переиспользовать

💥 Итог:  
модель превращается в “god object”


## 2. Использование ORM как DTO

### ❌ Пример

```python
@app.get("/users")
def get_users():
    return session.query(User).all()
```

### Почему плохо:

👉 ORM содержит:

- внутренние поля (password, flags)
- lazy relationships
- состояние session

Проблемы:

- утечка данных 
- случайные запросы (lazy loading → N+1)
- API ломается при изменении БД
- tight coupling API ↔ DB

💥 Итог:  
ты теряешь контроль над контрактом API

---

## 3. Отсутствие явных связей

```python
class Order(Base):
    user_id = Column(Integer)
```

### Почему плохо:

👉 ORM не знает, что есть связь

Проблемы:

- нельзя использовать `selectinload / joinedload`
- больше ручного кода
- выше шанс N+1
- теряется читаемость

💥 Итог:  
ты используешь ORM как “сырой SQL”, теряя его преимущества

---

## 4. Игнорирование loading strategy

### ❌ Пример

```python
users = session.execute(select(User)).scalars().all()

for user in users:
    print(user.orders)  # 💥 N+1
```

### Почему плохо:

👉 по умолчанию — lazy loading

Проблемы:

- много запросов
- деградация производительности
- сложно заметить (скрытая проблема)

💥 Итог:  
приложение работает “нормально”… пока не приходит нагрузка


# ✅ Best practice — почему это правильно

## 1. Модели = только структура данных

### Почему:

👉 модель должна:

- описывать таблицу
- хранить данные
- описывать связи

👉 и НЕ должна:

- решать бизнес-задачи

Плюсы:

- простота
- предсказуемость
- лёгкое тестирование

---

## 2. Связи объявлять явно

```python
orders: Mapped[list["Order"]] = relationship(...)
```

### Почему:

👉 ORM начинает “понимать граф данных”

Плюсы:

- можно использовать eager loading
- меньше ручного SQL
- код читается как доменная модель

---

## 3. Использовать SQLAlchemy 2.0 стиль (Mapped)

```python
id: Mapped[int]
```

### Почему:

- строгая типизация
- поддержка mypy / IDE
- современный API (старый постепенно устаревает)

👉 это важно для:

- поддержки проекта
- командной разработки