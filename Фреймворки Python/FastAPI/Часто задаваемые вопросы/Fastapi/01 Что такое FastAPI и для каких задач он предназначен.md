
**FastAPI** — современный веб-фреймворк для создания API на Python, построенный на **Starlette** (ASGI) и **Pydantic**.
	
**Ключевые особенности:**

- Асинхронный из коробки (`async/await`)
- Автоматическая валидация через Pydantic
- Автогенерация документации (Swagger UI, ReDoc)
- Один из самых быстрых Python-фреймворков

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/users/{user_id}")
async def get_user(user_id: int):
    return {"user_id": user_id}
```
**Для каких задач:**

- REST API и микросервисы
- ML-сервисы (обёртка над моделями)
- Backend для SPA/мобильных приложений
- Прототипирование и продакшн одновременно

