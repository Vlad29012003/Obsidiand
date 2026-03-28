
# Query-параметры[¶](https://fastapi.tiangolo.com/ru/tutorial/query-params/#query-parameters)

**Query параметры** — это параметры, которые идут в URL после знака `?` и разделяются `&`.

Например, в URL:

```
https://api.example.com/items?skip=0&limit=10&search=laptop&sort=price
```
Query параметры:
- `skip=0`
- `limit=10`
- `search=laptop`
- `sort=price`
## Пример использования Query в FastAPI

```python

from fastapi import FastAPI, Query
from typing import Optional

app = FastAPI()

@app.get("/items")
async def get_items(
    # Обязательный параметр
    category: str = Query(..., description="Категория товаров"),
    
    # Опциональный параметр с значением по умолчанию
    skip: int = Query(0, ge=0, description="Сколько пропустить"),
    limit: int = Query(10, ge=1, le=100, description="Максимум результатов"),
    
    # Опциональный параметр (может отсутствовать)
    search: Optional[str] = Query(None, max_length=50),
    
    # Список значений (например: ?tags=electronics&tags=sale)
    tags: list[str] = Query(default=[]),
):
    return {
        "category": category,
        "skip": skip,
        "limit": limit,
        "search": search,
        "tags": tags
    }

```

## Примеры запросов

```python
# Минимальный запрос (только обязательные параметры)
GET /items?category=electronics

# С опциональными параметрами
GET /items?category=electronics&skip=20&limit=50&search=laptop

# С множественными значениями
GET /items?category=electronics&tags=sale&tags=new&tags=featured
```


## Валидация с Query

```python
@app.get("/products")
async def get_products(
    # Число от 1 до 1000
    price_min: int = Query(0, ge=0, le=1000000),
    
    # Строка с регулярным выражением
    email: str = Query(..., pattern=r'^[\w\.-]+@[\w\.-]+\.\w+$'),
    
    # Строка определённой длины
    code: str = Query(..., min_length=3, max_length=10),
    
    # Enum значения
    sort_by: str = Query("name", regex="^(name|price|date)$"),
):
    return {"filters": "applied"}
```



# Path-параметры[¶](https://fastapi.tiangolo.com/ru/tutorial/query-params/#query-parameters)

**Path** — это параметры, которые являются **частью самого URL-пути**, они встроены в маршрут и обозначаются фигурными скобками `{}`.

```python
https://api.example.com/users/123              # user_id = 123
https://api.example.com/posts/456/comments/789 # post_id = 456, comment_id = 789
https://api.example.com/products/laptop        # product_name = "laptop"
```


```python
from fastapi import FastAPI, Path

app = FastAPI()

@app.get("/users/{user_id}")
async def get_user(
    user_id: int = Path(..., description="ID пользователя")
):
    return {"user_id": user_id, "name": "Иван"}

# Запрос: GET /users/42
# Результат: {"user_id": 42, "name": "Иван"}
```


# Path-с валидацией[¶](https://fastapi.tiangolo.com/ru/tutorial/query-params/#query-parameters)

```python
@app.get("/users/{user_id}")
async def get_user(
    user_id: int = Path(
        ...,                    # обязательный параметр
        gt=0,                   # больше 0
        le=1000000,            # меньше или равно 1000000
        description="ID пользователя"
    )
):
    return {"user_id": user_id}

# GET /users/42    ✅ OK
# GET /users/0     ❌ Ошибка: должно быть > 0
# GET /users/-5    ❌ Ошибка: должно быть > 0
# GET /users/abc   ❌ Ошибка: должно быть число
```


# Несколько Path параметров[¶](https://fastapi.tiangolo.com/ru/tutorial/query-params/#query-parameters)

```python
@app.get("/users/{user_id}/posts/{post_id}")
async def get_user_post(
    user_id: int = Path(gt=0),
    post_id: int = Path(gt=0)
):
    return {
        "user_id": user_id,
        "post_id": post_id
    }

# GET /users/123/posts/456
# Результат: {"user_id": 123, "post_id": 456}
```


# Path со строками[¶](https://fastapi.tiangolo.com/ru/tutorial/query-params/#query-parameters)

```python
@app.get("/categories/{category_name}/products/{product_slug}")
async def get_product(
    category_name: str = Path(min_length=2, max_length=50),
    product_slug: str = Path(pattern="^[a-z0-9-]+$")  # только буквы, цифры, дефисы
):
    return {
        "category": category_name,
        "product": product_slug
    }

# GET /categories/electronics/products/macbook-pro-2024
```



# **Body**[¶](https://fastapi.tiangolo.com/ru/tutorial/query-params/#query-parameters)

**Body** — это данные, которые отправляются в **теле HTTP-запроса** (обычно в формате JSON). Используется для методов POST, PUT, PATCH, DELETE.

```python
from fastapi import FastAPI, Body

app = FastAPI()

@app.post("/users")
async def create_user(
    name: str = Body(...),
    email: str = Body(...),
    age: int = Body(...)
):
    return {
        "name": name,
        "email": email,
        "age": age
    }
```

```python
POST /users 
Content-Type: application/json 

{ 
    "name": "Иван", 
    "email": "ivan@example.com", 
    "age": 25 
}

```



# **Form File**-[¶](https://fastapi.tiangolo.com/ru/tutorial/query-params/#query-parameters)

### **Form** - данные HTML-формы

**Определение**: `Form` используется для получения данных из HTML-форм, отправленных с типом `application/x-www-form-urlencoded` или `multipart/form-data`.


**Зачем нужен**:
- Работа с обычными HTML-формами (логин, регистрация)
- Совместимость с традиционными веб-приложениями
- Отправка данных из браузера без JavaScript

```python
from fastapi import FastAPI, Form, HTTPException

app = FastAPI()

@app.post("/login")
async def login(
    username: str = Form(...),
    password: str = Form(...)
):
    # Проверка учетных данных
    if username == "admin" and password == "secret":
        return {"message": "Login successful", "username": username}
    else:
        raise HTTPException(status_code=401, detail="Invalid credentials")
```


###  **File** - загрузка файлов

**Определение**: `File` используется для получения файлов, загруженных через `multipart/form-data`.

**Зачем нужен**:

- Загрузка изображений (аватары, фото)
- Загрузка документов (PDF, Word, Excel)
- Импорт данных (CSV, JSON)
- Любая работа с файлами пользователя

Пример - загрузка аватара:

```python

from fastapi import File, UploadFile
from pathlib import Path
import shutil

@app.post("/upload-avatar")
async def upload_avatar(
    avatar: UploadFile = File(...)
):
    # Проверка типа файла
    allowed_types = ["image/jpeg", "image/png", "image/gif"]
    if avatar.content_type not in allowed_types:
        raise HTTPException(
            status_code=400, 
            detail=f"File type {avatar.content_type} not allowed"
        )
    
    # Проверка размера (макс 5MB)
    contents = await avatar.read()
    if len(contents) > 5 * 1024 * 1024:
        raise HTTPException(status_code=400, detail="File too large")
    
    # Сохранение файла
    upload_dir = Path("uploads/avatars")
    upload_dir.mkdir(parents=True, exist_ok=True)
    
    file_path = upload_dir / avatar.filename
    
    # Запись файла на диск
    with file_path.open("wb") as buffer:
        buffer.write(contents)
    
    return {
        "filename": avatar.filename,
        "content_type": avatar.content_type,
        "size": len(contents),
        "saved_to": str(file_path)
    }
```