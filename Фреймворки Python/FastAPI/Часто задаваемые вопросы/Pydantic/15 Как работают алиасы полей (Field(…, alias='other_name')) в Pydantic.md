
## 6. Алиасы полей `Field(alias=...)`

Алиас позволяет принимать данные под одним именем, а внутри модели использовать другое. Актуально когда внешний API присылает `camelCase` или зарезервированные слова.

```python
from pydantic import BaseModel, Field

class Product(BaseModel):
    product_id: int = Field(alias="productId")
    product_name: str = Field(alias="productName")

# Принимаем данные по алиасу
p = Product(**{"productId": 1, "productName": "Laptop"})
print(p.product_id)    # 1  ← внутри используем snake_case

# При сериализации — по умолчанию возвращает имена полей модели
print(p.model_dump())
# {'product_id': 1, 'product_name': 'Laptop'}

# Вернуть по алиасам
print(p.model_dump(by_alias=True))
# {'productId': 1, 'productName': 'Laptop'}
```

Если хочешь принимать **и** по алиасу, **и** по имени поля — в `model_config` добавляют `populate_by_name=True`.

---
