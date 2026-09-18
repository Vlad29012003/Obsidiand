
## 7. `model_config` — настройка поведения модели

В Pydantic v2 конфигурация задаётся через `model_config` с объектом `ConfigDict` (в v1 был внутренний класс `Config`).

```python
from pydantic import BaseModel, ConfigDict

class User(BaseModel):
    model_config = ConfigDict(
        str_strip_whitespace=True,   # обрезать пробелы у строк
        str_to_lower=True,            # строки → нижний регистр
        populate_by_name=True,        # принимать и по алиасу, и по имени поля
        frozen=True,                  # объект иммутабельный (как dataclass frozen)
        extra="forbid",               # запретить лишние поля (по умолчанию игнорируются)
    )

    name: str
    email: str
```

**Популярные опции:**

| Параметр                    | Что делает                         |
| --------------------------- | ---------------------------------- |
| `extra="forbid"`            | Ошибка при лишних полях            |
| `extra="ignore"`            | Игнорировать лишние (дефолт)       |
| `frozen=True`               | Запретить изменение после создания |
| `populate_by_name=True`     | Принимать и алиас, и имя поля      |
| `str_strip_whitespace=True` | Автообрезка пробелов               |
