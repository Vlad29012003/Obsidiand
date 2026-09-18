
## Несколько способов:

```python
from pydantic import BaseModel, Field

class User(BaseModel):
    id: int
    name: str
    password: str = Field(exclude=True)  # всегда исключается при сериализации

user = User(id=1, name="Alex", password="secret")

# Способ 1 — exclude через Field (задаётся на уровне модели)
print(user.model_dump())
# {'id': 1, 'name': 'Alex'}  ← password исключён

# Способ 2 — exclude при вызове model_dump()
print(user.model_dump(exclude={"name"}))
# {'id': 1}

# Способ 3 — include (оставить только нужные поля)
print(user.model_dump(include={"id", "name"}))
# {'id': 1, 'name': 'Alex'}
```