## 📌 Индексы

Индексы ускоряют поиск и фильтрацию в таблицах. В SQLAlchemy их можно задавать прямо в модели:

```python
from sqlalchemy import Index

class User(Base):
    __tablename__ = "users"
    id = Column(Integer, primary_key=True)
    name = Column(String, index=True)   # простой индекс
    email = Column(String, unique=True) # уникальный индекс

# Составной индекс
Index("ix_user_name_email", User.name, User.email)
```

- `index=True` → создаёт индекс на колонку.
- `unique=True` → уникальный индекс.
- `Index()` → кастомные и составные индексы.


## 🔒 Транзакции

SQLAlchemy работает через сессии, которые сами управляют транзакциями.

```python
session = Session()

try:
    user = User(name="Bob", email="bob@example.com")
    session.add(user)
    session.commit()  # фиксируем транзакцию
except:
    session.rollback()  # откат
finally:
    session.close()

```

- `commit()` → фиксирует изменения.
- `rollback()` → откатывает транзакцию.
- Можно использовать контекстный менеджер:

```python
with Session() as session:
    with session.begin():
        session.add(User(name="Charlie"))
```
