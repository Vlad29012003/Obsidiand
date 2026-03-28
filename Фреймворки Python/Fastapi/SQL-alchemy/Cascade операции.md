Каскад управляет тем, что происходит с зависимыми объектами при изменении родителя.

```python
class User(Base):
    __tablename__ = "users"
    id = Column(Integer, primary_key=True)
    name = Column(String)

    orders = relationship(
        "Order",
        back_populates="user",
        cascade="all, delete-orphan"
    )

class Order(Base):
    __tablename__ = "orders"
    id = Column(Integer, primary_key=True)
    product = Column(String)
    user_id = Column(Integer, ForeignKey("users.id"))

    user = relationship("User", back_populates="orders")

```

- `cascade="all"` → все операции (add, delete, merge) применяются к дочерним объектам.
    
- `delete-orphan` → удаляет дочерние записи, если они потеряли связь с родителем.

Пример:

```python
user = User(name="Alice", orders=[Order(product="Book")])
session.add(user)
session.commit()

session.delete(user)  # удалит и связанные заказы
session.commit()

```