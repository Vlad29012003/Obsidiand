
| Критерий         | `lifespan`                     | `on_event (startup/shutdown)` |
| ---------------- | ------------------------------ | ----------------------------- |
| Статус           | ✅ Актуально                    | ⚠️ Устарело (deprecated)      |
| Структура        | Один контекстный менеджер      | Два отдельных декоратора      |
| Обработка ошибок | Через `try/finally` — надёжнее | Разнесено по разным функциям  |
| Читаемость       | Логика старта и стопа рядом    | Разделена                     |

```python
# Старый способ (не рекомендуется)
@app.on_event("startup")
async def startup():
    app.state.db = await connect_to_db()

@app.on_event("shutdown")
async def shutdown():
    await app.state.db.close()

# Новый способ — lifespan (рекомендуется)
@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.db = await connect_to_db()
    yield
    await app.state.db.close()
```

