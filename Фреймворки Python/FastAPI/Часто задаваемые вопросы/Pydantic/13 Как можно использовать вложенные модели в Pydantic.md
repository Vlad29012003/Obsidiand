
Просто используешь одну модель как тип поля в другой — Pydantic рекурсивно валидирует вложенные объекты

```python
from pydantic import BaseModel
from typing import List

class Address(BaseModel):
    city: str
    street: str

class Order(BaseModel):
    id: int
    product: str

class User(BaseModel):
    name: str
    address: Address        # вложенная модель
    orders: List[Order]     # список вложенных моделей

user = User(
    name="Alex",
    address={"city": "Bishkek", "street": "Manas 5"},  # dict автоматически → Address
    orders=[{"id": 1, "product": "Laptop"}]
)

print(user.address.city)   # Bishkek
print(user.orders[0].product)  # Laptop
```

Pydantic принимает как словари, так и уже готовые объекты — это удобно при работе с JSON.

---
