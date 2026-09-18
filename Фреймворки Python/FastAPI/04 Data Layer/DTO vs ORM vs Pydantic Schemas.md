
**DTO (Data Transfer Object)** — это объект **для передачи данных**, а не для работы с БД.

Ключевая идея:

> **ORM-модель ≠ DTO**

- ORM-модель — отражает таблицу БД, связи, lazy loading, session
- DTO — отражает **контракт данных** (что пришло / что отдали)


## Зачем нужны DTO  
- изолируют API от структуры БД  
- дают контроль над тем, что уходит наружу  
- валидируют входные данные  
- защищают от утечек (например, password)


## 2. Где вообще происходит “перевод”

Есть **3 точки**, где данные конвертируются:

HTTP → DTO (input) → ORM → DTO (output) → HTTP

---
## Типы DTO  
  
- **Input DTO**  
- данные от клиента  
- пример: `UserCreate`  
  
- **Output DTO**  
- данные, которые отдаем наружу  
- пример: `UserRead`  
  
- **Partial / Update DTO**  
- частичное обновление  
- пример: `UserUpdate`

---
## Пример

### 1. **Назначение**

- **ORM-модели (например, SQLAlchemy, Django ORM)**
    - Описывают **структуру таблиц** в базе данных.
        
    - Содержат поля, связи, индексы, ограничения.
        
    - Используются для работы с данными на уровне хранения: `INSERT`, `UPDATE`, `SELECT`.
        
    - Это отражение **persisted state** (того, что реально лежит в БД).


- **Pydantic-схемы (DTO, Data Transfer Objects)**
    - Описывают **структуру данных для валидации и передачи**.
        
    - Используются в API (например, FastAPI) для входных/выходных данных.
        
    - Проверяют типы, значения, преобразуют данные (например, `str → datetime`).
        
    - Это отражение **transient state** (того, что приходит/уходит через API, но не обязательно хранится в БД).

```python
# ORM модель (SQLAlchemy)
class User(Base):
    __tablename__ = "users"

    id = Column(Integer, primary_key=True)
    email = Column(String, unique=True, nullable=False)
    hashed_password = Column(String, nullable=False)
    created_at = Column(DateTime, default=datetime.utcnow)

# Pydantic схема (DTO)
from pydantic import BaseModel

class UserCreate(BaseModel):
    email: str
    password: str   # обычный пароль, до хэширования

class UserRead(BaseModel):
    id: int
    email: str
    created_at: datetime

```

- ORM модель знает про **БД и её ограничения**.
- Pydantic схема знает про **валидацию и сериализацию**.
- В API ты принимаешь `UserCreate`, сохраняешь в БД через `User`, а наружу отдаёшь `UserRead`.

### 3. **Ключевые различия**

| Характеристика   | ORM модель                  | Pydantic схема (DTO)        |
| ---------------- | --------------------------- | --------------------------- |
| Основная цель    | Работа с БД                 | Валидация и передача данных |
| Где используется | Внутри репозитория/сервиса  | На границе API (вход/выход) |
| Зависимость      | Привязана к конкретной БД   | Независима от БД            |
| Данные           | Persisted (хранимые)        | Transient (передаваемые)    |
| Логика           | Ограничения, связи, индексы | Валидация, сериализация     |

## Mapping

DTO и ORM **не конвертируются магически**.

```python
user = User(
    email=dto.email,
    hashed_password=hash_password(dto.password)
)
```

👉 Mapping — это отдельная ответственность (service layer)


## Почему нельзя отдавать ORM

❌ Проблемы:

- утечка лишних полей (password, internal data)
- lazy loading может дернуть БД
- ломается контракт API при изменении БД
- tight coupling API ↔ DB


## Best practice

- DTO используются только на границе API
- ORM — только внутри data layer
- mapping — явный
- не смешивать DTO и ORM


## Анти-паттерны

- ❌ Использовать ORM как response model
- ❌ Принимать ORM в request
- ❌ Прокидывать ORM через все слои
- ❌ "магическое" преобразование без контроля