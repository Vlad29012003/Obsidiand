
`Depends` — механизм DI (Dependency Injection) в FastAPI. Позволяет выносить общую логику из роутов и переиспользовать её.

```python
from fastapi import FastAPI, Depends

app = FastAPI()

# Зависимость — обычная функция
def get_current_user(token: str):
    if token != "secret":
        raise HTTPException(status_code=401, detail="Unauthorized")
    return {"user": "Alex"}

@app.get("/profile")
async def profile(user=Depends(get_current_user)):
    return {"hello": user["user"]}
```

**Что умеет `Depends`:**

- Цепочки зависимостей (зависимость от зависимости)
- Автоматическое внедрение в роут
- Переиспользование кода (авторизация, БД-сессия, пагинация)