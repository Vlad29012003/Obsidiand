
Middleware образует **стек** — каждый слой оборачивает следующий. Порядок добавления важен.

```python
@app.middleware("http")
async def auth_middleware(request: Request, call_next):
    # ДО роута — проверяем токен
    token = request.headers.get("Authorization")
    if not token:
        return JSONResponse({"error": "No token"}, status_code=401)

    # Передаём запрос дальше
    response = await call_next(request)

    # ПОСЛЕ роута — модифицируем ответ
    response.headers["X-Served-By"] = "MyAPI"
    return response
```

**Что можно делать в middleware:**

- Аутентификация и авторизация
- Логирование запросов
- Добавление заголовков в ответ
- Rate limiting
- Трассировка (добавить request-id)
- Ранний возврат ответа без вызова роута