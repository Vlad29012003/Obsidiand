
## Главная идея (самое важное)

> **`OAuth2PasswordBearer` — это НЕ аутентификация и НЕ безопасность сама по себе.  
> Это dependency, которая извлекает Bearer-токен из запроса.**

Она:

- читает заголовок `Authorization: Bearer <token>`
- возвращает **строку токена**
- автоматически отдаёт **401**, если токена нет или схема неверная
- интегрируется в OpenAPI (Swagger)

❗ **Она НЕ проверяет токен и НЕ знает, кто пользователь**

## Как работает OAuth2PasswordBearer (пошагово)

```
HTTP Request
 └── Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
        │
        ▼
OAuth2PasswordBearer
        │
        ▼
token: str
        │
        ▼
Твоя зависимость (decode JWT, получить user)

```

## Базовый пример

```python
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

@app.get("/protected")
async def protected(token: str = Depends(oauth2_scheme)):
    return {"token": token}
```

Что делает FastAPI:

- ✅ проверяет наличие заголовка
- ✅ проверяет, что схема `Bearer`
- ✅ извлекает токен
- ❌ **не валидирует**

## Зачем нужен `tokenUrl`
```python
OAuth2PasswordBearer(tokenUrl="token")
```

📌 Это **только для OpenAPI / Swagger**

- Swagger знает, куда отправлять логин/пароль
- появляется кнопка **Authorize**
- FastAPI **не связывает** `tokenUrl` с логикой

> `tokenUrl` — это документация, а не магия

## Правильная архитектура (как делают всегда)

### 1️⃣ `/token` — выдача токена

```python
@app.post("/token")
async def login(form: OAuth2PasswordRequestForm = Depends()):
    user = authenticate(form.username, form.password)
    if not user:
        raise HTTPException(status_code=400)
    token = create_access_token({"sub": user.username})
    return {"access_token": token, "token_type": "bearer"}
```
- принимает `username` / `password`
- возвращает токен
- обычно JWT

### 2️⃣ `get_current_user` — настоящая безопасность
```python

def get_current_user(
    token: str = Depends(oauth2_scheme)
):
    payload = decode_jwt(token)
    user = get_user(payload["sub"])
    if not user:
        raise HTTPException(status_code=401)
    return user

```
📌 **Вот здесь происходит вся реальная защита**

### 3️⃣ Защищённые эндпоинты

```python
@app.get("/users/me")
async def me(user: User = Depends(get_current_user)):
    return user
```


## Сравнение с другими схемами (коротко)

| Метод        | Когда использовать           |
| ------------ | ---------------------------- |
| OAuth2 + JWT | пользователи, роли, прод     |
| API Key      | сервис ↔ сервис              |
| HTTP Basic   | внутренние сервисы / CLI     |
| HTTPBearer   | кастомная логика, без OAuth2 |
