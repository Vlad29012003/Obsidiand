
## 3. `mode='plain'` — полная замена стандартной валидации

`plain` **полностью заменяет** встроенную валидацию Pydantic. Handler не вызывается вообще. Только твоя логика — и ничего больше.

```python
from pydantic import BaseModel, field_validator
from typing import Any

class Report(BaseModel):
    score: float

    @field_validator("score", mode="plain")
    @classmethod
    def custom_score(cls, v: Any):
        # Pydantic вообще не трогает это поле — только наш код
        if isinstance(v, str):
            return float(v.replace(",", "."))
        if isinstance(v, (int, float)):
            return float(v)
        raise ValueError(f"Неподдерживаемый тип: {type(v)}")
```

**Сравнение режимов:**

| mode     | Когда срабатывает | Вызывает стандартную валидацию |
| -------- | ----------------- | ------------------------------ |
| `before` | до Pydantic       | ✅ да                           |
| `after`  | после Pydantic    | ✅ да                           |
| `wrap`   | вокруг Pydantic   | ✅ по желанию                   |
| `plain`  | вместо Pydantic   | ❌ нет                          |

---
