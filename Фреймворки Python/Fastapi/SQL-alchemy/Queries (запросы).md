
```python
from sqlalchemy import create_engine, Column, Integer, String, ForeignKey, func
from sqlalchemy.orm import declarative_base, sessionmaker, relationship

Base = declarative_base()
engine = create_engine("sqlite:///example.db", echo=True)
Session = sessionmaker(bind=engine)
session = Session()

class User(Base):
    __tablename__ = "users"
    id = Column(Integer, primary_key=True)
    name = Column(String)
    email = Column(String)

    orders = relationship("Order", back_populates="user")

class Order(Base):
    __tablename__ = "orders"
    id = Column(Integer, primary_key=True)
    product = Column(String)
    amount = Column(Integer)
    user_id = Column(Integer, ForeignKey("users.id"))

    user = relationship("User", back_populates="orders")

Base.metadata.create_all(engine)

```

## 🔎 Фильтрация (WHERE)

```python
# Найти всех пользователей с именем Alice
users = session.query(User).filter(User.name == "Alice").all()

# Сложные условия
users = session.query(User).filter(User.id > 5, User.email.like("%example.com")).all()

```

## 📑 Сортировка (ORDER BY)

```python
# Сортировка по имени
users = session.query(User).order_by(User.name).all()

# Сортировка по убыванию
users = session.query(User).order_by(User.id.desc()).all()

```

## 📄 Пагинация (LIMIT / OFFSET)

```python
# Первые 5 пользователей
users = session.query(User).limit(5).all()

# Пропустить первых 5 и взять следующие 5
users = session.query(User).offset(5).limit(5).all()

```

## 🔗 Join'ы

```python
# Получить все заказы вместе с пользователями
orders = session.query(Order).join(User).all()

# Выборка с полями из обеих таблиц
results = session.query(User.name, Order.product).join(Order).all()

```

## 📊 Агрегация (COUNT, SUM и т.д.)

```python
# Количество пользователей
count_users = session.query(func.count(User.id)).scalar()

# Сумма всех заказов
total_amount = session.query(func.sum(Order.amount)).scalar()

# Среднее значение
avg_amount = session.query(func.avg(Order.amount)).scalar()

```


## 📦 Группировка (GROUP BY)

```python
# Сумма заказов по каждому пользователю
results = (
    session.query(User.name, func.sum(Order.amount))
    .join(Order)
    .group_by(User.name)
    .all()
)

for name, total in results:
    print(f"{name}: {total}")

```

## 📝 Итог

- `filter()` → WHERE
- `order_by()` → ORDER BY
- `limit()` **/** `offset()` → LIMIT / OFFSET (пагинация)
- `join()` → JOIN
- `func.count()`**,** `func.sum()` → агрегаты
- `group_by()` → группировка