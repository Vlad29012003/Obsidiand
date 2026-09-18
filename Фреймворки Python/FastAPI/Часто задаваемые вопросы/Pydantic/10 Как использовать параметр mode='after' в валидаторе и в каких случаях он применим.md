

Срабатывает **после** того, как Pydantic уже разобрал и привёл данные к нужному типу. Это дефолтный режим.

Ты получаешь уже "чистое" значение нужного типа — можно сразу работать с ним по бизнес-логике.

```python
from pydantic import BaseModel, field_validator

class User(BaseModel):
    age: int

    @field_validator("age", mode="after")
    @classmethod
    def check_adult(cls, v):
        # v — уже int, Pydantic уже привёл тип
        if v < 18:
            raise ValueError("Пользователь должен быть совершеннолетним")
        return v
```

**Когда применять:** когда логика валидации работает с уже корректным типом — проверка диапазонов, бизнес-правила, форматные проверки.

