
##  `mode='wrap'` — полный контроль над процессом валидации

`wrap` даёт тебе доступ к **handler** — функции, которая запускает стандартную валидацию Pydantic. Ты сам решаешь: вызвать её, обернуть в try/except, подменить результат или вообще пропустить.

```python
from pydantic import BaseModel, field_validator
from typing import Any

class Order(BaseModel):
    amount: float

    @field_validator("amount", mode="wrap")
    @classmethod
    def handle_amount(cls, v: Any, handler):
        # Делаем что-то ДО стандартной валидации
        if isinstance(v, str) and v == "free":
            return 0.0  # перехватываем, не вызываем handler

        try:
            result = handler(v)  # запускаем стандартную валидацию
        except Exception:
            return 0.0  # при ошибке — дефолт вместо исключения

        # Делаем что-то ПОСЛЕ
        return max(result, 0.0)
```

**Когда применять:**

- Нужно перехватить ошибку валидации и вернуть дефолт вместо исключения
- Нужна логика и до, и после стандартной валидации
- Сложные сценарии трансформации данных