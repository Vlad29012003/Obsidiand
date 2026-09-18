
```python
from fastapi import FastAPI
from pydantic import BaseModel, EmailStr

app = FastAPI()

# Модель запроса
class UserCreate(BaseModel):
    name: str
    email: EmailStr
    age: int

# Модель ответа
class UserResponse(BaseModel):
    id: int
    name: str
    email: EmailStr
    # пароль сюда не попадёт — его нет в модели ответа

@app.post("/users", response_model=UserResponse)
async def create_user(user: UserCreate):  # FastAPI автоматически валидирует тело запроса
    # ... сохраняем в БД
    return {"id": 1, "name": user.name, "email": user.email}
```

**Что даёт `response_model`:**

- Фильтрует лишние поля (например, пароль не утечёт в ответ)
- Генерирует схему ответа в Swagger
- Валидирует то, что возвращает роут