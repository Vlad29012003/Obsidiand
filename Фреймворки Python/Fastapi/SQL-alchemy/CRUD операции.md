
## ⚙️ Настройка окружения

```python
from sqlalchemy import create_engine, Column, Integer, String
from sqlalchemy.orm import declarative_base, sessionmaker

# База и движок
Base = declarative_base()
engine = create_engine("sqlite:///example.db", echo=True)
Session = sessionmaker(bind=engine)
session = Session()

# Модель
class User(Base):
    __tablename__ = "users"

    id = Column(Integer, primary_key=True)
    name = Column(String)
    email = Column(String)

Base.metadata.create_all(engine)
```

## 🟢 Create (Добавление)

```python
# Создание объекта
new_user = User(name="Alice", email="alice@example.com")

# Добавляем в сессию
session.add(new_user)

# flush() — отправляет SQL в БД, но не фиксирует транзакцию
session.flush()

# commit() — фиксирует транзакцию окончательно
session.commit()

```

## 🔵 Read (Чтение)

```python
# Получить всех пользователей
users = session.query(User).all()

# Фильтрация
alice = session.query(User).filter_by(name="Alice").first()
print(alice.email)

```

## 🟠 Update (Обновление)

```python
# Изменение объекта
alice = session.query(User).filter_by(name="Alice").first()
alice.email = "alice_new@example.com"

# flush() применяет изменения в БД, но транзакция ещё откатываема
session.flush()

# commit() фиксирует изменения
session.commit()

```

## 🔴 Delete (Удаление)

```python
alice = session.query(User).filter_by(name="Alice").first()
session.delete(alice)

# flush() отправляет DELETE в БД
session.flush()

# commit() окончательно удаляет
session.commit()

```

## 📌 Разница между flush(), commit(), refresh()

- `flush()`
    
    - Отправляет SQL-запросы в БД.
    - Но транзакция ещё не зафиксирована — можно откатить.
    - Обновляет `id` у новых объектов (например, после `INSERT`).

`commit()`

- Фиксирует транзакцию окончательно.
- После этого изменения нельзя откатить (кроме ручного rollback).

`refresh(obj)`

- Обновляет объект из БД.
- Полезно, если данные изменились вне текущей сессии.

Пример:
```python
session.refresh(alice)
```

👉 Таким образом:

- `flush()` — синхронизация с БД без фиксации.
- `commit()` — окончательная фиксация транзакции.
- `refresh()` — подтягивание актуальных данных из БД.