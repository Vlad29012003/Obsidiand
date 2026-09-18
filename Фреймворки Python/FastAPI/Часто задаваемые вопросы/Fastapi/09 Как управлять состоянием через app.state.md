
`app.state` — место для хранения глобальных объектов приложения (подключения к БД, кэш, конфиг).

```python
from fastapi import FastAPI, Request

app = FastAPI()

@app.on_event("startup")
async def startup():
    # Сохраняем подключение к БД в state
    app.state.db_pool = await create_db_pool()
    app.state.config = {"debug": True}

@app.get("/users")
async def get_users(request: Request):
    # Получаем из state в роуте
    db = request.app.state.db_pool
    # ... делаем запрос
    return {"debug": request.app.state.config["debug"]}
```

> `app.state` — удобно для singleton-объектов. Не используй глобальные переменные — это усложняет тестирование.