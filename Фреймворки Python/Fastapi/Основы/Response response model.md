
Response модели в FastAPI — это способ определить структуру данных, которые возвращает ваш API endpoint. Они используются для валидации и автоматической генерации документации.

## Основные концепции

**Параметр `response_model`** — указываете Pydantic модель, которая описывает формат ответа:

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class UserResponse(BaseModel):
    id: int
    username: str
    email: str

@app.get("/users/{user_id}", response_model=UserResponse)
async def get_user(user_id: int):
    # Возвращаемые данные будут автоматически валидированы
    return {"id": user_id, "username": "john", "email": "john@example.com"}
```

## Зачем это нужно

Response модели дают несколько важных преимуществ: FastAPI автоматически валидирует выходные данные, фильтрует лишние поля (если они есть в словаре, но нет в модели), конвертирует данные в нужный формат, генерирует OpenAPI схему и интерактивную документацию, а также предоставляет автодополнение в IDE.


## Полезные параметры

**`response_model_exclude_unset=True`** — исключает поля со значениями по умолчанию, которые не были явно установлены.

**`response_model_exclude_none=True`** — исключает поля со значением None.

**`response_model_include/exclude`** — позволяет включить или исключить конкретные поля.

```python
@app.get("/users/{user_id}", 
         response_model=UserResponse,
         response_model_exclude_none=True)
async def get_user(user_id: int):
    return {"id": user_id, "username": "john", "email": None}
    # email не будет в ответе
```

## Множественные модели ответа

Можно использовать `Union` для разных типов ответов:

```python
from typing import Union

@app.get("/item/{item_id}", response_model=Union[ItemFull, ItemShort])
async def get_item(item_id: int, full: bool = False):
    if full:
        return ItemFull(...)
    return ItemShort(...)
```