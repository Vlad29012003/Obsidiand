
`model_dump()` — сериализует модель в словарь Python. Замена `.dict()` из Pydantic v1.

```python
from pydantic import BaseModel, Field

class User(BaseModel):
    id: int
    name: str
    password: str
    role: str = "user"

user = User(id=1, name="Alex", password="secret")

# Базовый вызов
user.model_dump()
# {'id': 1, 'name': 'Alex', 'password': 'secret', 'role': 'user'}

# Только нужные поля
user.model_dump(include={"id", "name"})
# {'id': 1, 'name': 'Alex'}

# Исключить поля
user.model_dump(exclude={"password"})
# {'id': 1, 'name': 'Alex', 'role': 'user'}

# Только поля с непустыми значениями (не None)
user.model_dump(exclude_none=True)

# Исключить поля со значением по умолчанию
user.model_dump(exclude_defaults=True)
# {'id': 1, 'name': 'Alex', 'password': 'secret'}  ← role="user" исключён

# Вернуть по алиасам
user.model_dump(by_alias=True)

# Вложенные модели → тоже словари (дефолт)
# mode="json" → всё приводится к JSON-совместимым типам
user.model_dump(mode="json")
```