

Наследуешься от `BaseModel` и описываешь поля через аннотации типов.

```python
from pydantic import BaseModel

class Product(BaseModel):
    id: int
    name: str
    price: float
    in_stock: bool = True  # поле с дефолтным значением

product = Product(id=1, name="Laptop", price=999.99)
print(product.name)      # Laptop
print(product.model_dump())  # {'id': 1, 'name': 'Laptop', 'price': 999.99, 'in_stock': True}
```

