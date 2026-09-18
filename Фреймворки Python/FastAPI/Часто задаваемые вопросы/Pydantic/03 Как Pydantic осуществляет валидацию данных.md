
При создании объекта Pydantic автоматически:

1. **Проверяет типы** — если тип не совпадает, пробует привести (coerce)
2. **Выбрасывает `ValidationError`** — если привести невозможно
3. **Собирает все ошибки сразу** — не останавливается на первой

```python
from pydantic import BaseModel, ValidationError

class User(BaseModel):
    id: int
    age: int

try:
    user = User(id="not_a_number", age=-5)
except ValidationError as e:
    print(e)
# id: value is not a valid integer
```

Важно: `"42"` → `42` Pydantic примет (coercion), а `"abc"` → `int` — упадёт с ошибкой.