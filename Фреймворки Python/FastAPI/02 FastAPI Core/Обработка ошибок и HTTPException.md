
## Что такое HTTPException

`HTTPException` — это встроенное исключение FastAPI для возврата HTTP-ошибок клиенту. Это удобный способ прервать выполнение запроса и вернуть код ошибки с деталями.

```python
from fastapi import HTTPException

raise HTTPException(status_code=404, detail="Пользователь не найден")
```

## Зачем это нужно

В реальных приложениях постоянно возникают ситуации: данные не найдены, нет прав доступа, невалидные параметры. Вместо возврата успешного ответа с ошибкой внутри, правильнее использовать HTTP-статусы — так клиент сразу понимает, что пошло не так


## Основные способы обработки

**1. Прямой raise HTTPException**

```python
@app.get("/users/{user_id}")
async def get_user(user_id: int):
    user = db.get_user(user_id)
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    return user
```


**2. Кастомные exception handlers**

```python

from fastapi import Request
from fastapi.responses import JSONResponse

class UserNotFoundException(Exception):
    def __init__(self, user_id: int):
        self.user_id = user_id

@app.exception_handler(UserNotFoundException)
async def user_not_found_handler(request: Request, exc: UserNotFoundException):
    return JSONResponse(
        status_code=404,
        content={"message": f"Пользователь {exc.user_id} не найден"}
    )
```

**3. Глобальный обработчик всех ошибок**

```python
@app.exception_handler(Exception)
async def global_exception_handler(request: Request, exc: Exception):
    # Логирование ошибки
    logger.error(f"Unexpected error: {exc}")
    return JSONResponse(
        status_code=500,
        content={"message": "Internal server error"}
    )
```

## Лучшие практики

**Используйте правильные HTTP-статусы:** 400 для невалидных данных, 401 для неавторизованных, 403 для запрещенных, 404 для не найденных, 500 для серверных ошибок.


**Не раскрывайте внутренние детали** в production — трейсбеки и технические подробности показывайте только в dev-режиме.


**Создавайте кастомные исключения** для бизнес-логики вместо использования HTTPException напрямую по всему коду — так легче поддерживать.

**Логируйте ошибки** особенно 5xx, чтобы отслеживать проблемы на сервере.

**Структурируйте ответы с ошибками** в едином формате, например всегда возвращайте `{"detail": "...", "error_code": "..."}`.