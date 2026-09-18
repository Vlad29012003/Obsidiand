
# **Главная идея**

FastAPI — это не только Python-роуты.  
Это ещё и **HTTP API**, а значит ты обязан правильно работать с:

- **status codes** — что реально произошло
- **headers** — метаданные запроса/ответа
- **cookies** — состояние на стороне браузера
- **CORS** — правила доступа браузера между origin’ами

> 📌 Хороший backend-разработчик не просто “возвращает JSON”,  
> а **корректно использует HTTP semantics**.


# **Что реально важно**

## Обязательно понимать:

- **401 vs 403**
- почему **не надо всегда возвращать 200**
- когда нужен **201 / 204 / 400 / 404 / 409 / 422**
- как читать и выставлять **headers**
- как работать с **cookies** (особенно auth)
- почему **CORS нельзя ставить `*` бездумно**
- почему **`allow_credentials=True` несовместим с `*` origin** (практически важный момент)


# **1. Status Codes — это часть контракта API**

Очень важная мысль:

> **Status code — это не украшение, а часть API-контракта.**

Он сообщает клиенту:

- запрос успешен?
- ресурс создан?
- данных нет?
- ошибка валидации?
- нет авторизации?
- нет прав?
- конфликт состояния?

# **Самые важные status codes для FastAPI**

## **200 OK**

Успешный запрос, обычный ответ с телом.

```python
@app.get("/users/{user_id}")
async def get_user(user_id: int):
    return {"id": user_id}
```

## **201 Created**

Ресурс **создан**.

Очень правильный код для `POST create`.

```python
from fastapi import FastAPI, status

app = FastAPI()

@app.post("/users", status_code=status.HTTP_201_CREATED)
async def create_user():
    return {"id": 123, "name": "Alice"}
```

> 📌 Если реально создаёшь сущность — часто лучше `201`, а не `200`.


## **204 No Content**

Успех, но **без тела ответа**.

Подходит для:

- delete
- idempotent actions
- toggles / acknowledgements
- ping-like operations

```python
from fastapi import Response, status

@app.delete("/users/{user_id}", status_code=status.HTTP_204_NO_CONTENT)
async def delete_user(user_id: int):
    return Response(status_code=status.HTTP_204_NO_CONTENT)
```

⚠️ При `204` **не должно быть body**.


## **400 Bad Request**

Клиент прислал **некорректный запрос по бизнес-смыслу / общему формату**.

Например:

- несовместимые параметры
- invalid state transition
- ручная доменная проверка формата

```python
from fastapi import HTTPException

if start_date > end_date:
    raise HTTPException(status_code=400, detail="start_date must be <= end_date")
```


## **401 Unauthorized**

На самом деле означает:

> **Пользователь НЕ аутентифицирован / нет валидных credentials**

То есть:

- нет токена
- токен битый
- токен просрочен
- нет cookie session

### Правильная ментальная модель:

**401 = “кто ты?”**

```python
raise HTTPException(status_code=401, detail="Not authenticated")
```

⚠️ Для bearer auth часто ещё добавляют:

```python
headers={"WWW-Authenticate": "Bearer"}
```


## **403 Forbidden**

Пользователь **известен**, но **доступ запрещён**.

То есть:

- токен валидный
- пользователь определён
- но прав недостаточно

### Ментальная модель:

**403 = “я знаю кто ты, но нельзя”**

```python
raise HTTPException(status_code=403, detail="Not enough permissions")
```

# **🔥 401 vs 403 — MUST KNOW**

Это один из самых частых собесных вопросов.


## **404 Not Found**

Ресурс не найден.

```python
raise HTTPException(status_code=404, detail="User not found")
```

## **409 Conflict**

Очень недооценённый, но хороший код.

Подходит, когда:

- состояние уже занято
- duplicate email / username
- конфликт версии
- конфликт уникального ограничения
- операция невозможна из-за текущего состояния ресурса

```python
raise HTTPException(status_code=409, detail="Email already exists")
```


## **422 Unprocessable Entity**

Очень важен в FastAPI.

FastAPI автоматически возвращает `422`, если:

- query/path/body не проходят валидацию
- типы не совпали
- обязательное поле не передано

Пример:

- ожидался `int`, пришла строка
- Pydantic schema invalid

```python
@app.get("/items/{item_id}")
async def get_item(item_id: int):
    return {"item_id": item_id}
```

Если вызвать `/items/abc` → FastAPI сам вернёт **422**.

> 📌 В FastAPI `422` — это **автоматическая ошибка валидации входных данных**.



# **Не отвечай всегда 200**

Это прям отдельное правило.

## ❌ Плохо

```python
return {"success": False, "error": "User not found"}
```

с HTTP **200 OK**

### Почему плохо:

- ломает HTTP semantics
- усложняет клиент
- мешает retry logic
- ломает monitoring / metrics
- все ошибки выглядят “успешно”
- API становится менее предсказуемым

## ✅ Лучше

```python
raise HTTPException(status_code=404, detail="User not found")
```


# **Когда использовать `HTTPException`**

Это основной способ вернуть контролируемую HTTP-ошибку в FastAPI.

```python
from fastapi import HTTPException

@app.get("/users/{user_id}")
async def get_user(user_id: int):
    if user_id != 1:
        raise HTTPException(status_code=404, detail="User not found")
    return {"id": 1}
```

# **2. Headers — метаданные HTTP**

Headers — это дополнительные данные о запросе/ответе.

### Частые request headers:

- `Authorization`
- `Content-Type`
- `Accept`
- `User-Agent`
- `X-Request-ID`
- `If-None-Match`
- `X-Forwarded-For` (через proxy)

### Частые response headers:

- `Content-Type`
- `Location`
- `Set-Cookie`
- `Cache-Control`
- `ETag`
- `X-Request-ID`
- `WWW-Authenticate`


# **Как читать header в FastAPI**

Через `Header(...)`:

```python
from fastapi import Header

@app.get("/me")
async def get_me(authorization: str | None = Header(default=None)):
    return {"authorization": authorization}
```

## **Важно: FastAPI преобразует `_` в `-`**

```python
x_request_id: str | None = Header(default=None)
```

будет читать:

```http
X-Request-ID
```

Это очень удобно.

# **Как выставить header в response**

## Вариант 1: через `Response`

```python
from fastapi import Response

@app.get("/ping")
async def ping(response: Response):
    response.headers["X-App-Version"] = "1.0.0"
    return {"ok": True}
```

## Вариант 2: вернуть `JSONResponse`

```python
from fastapi.responses import JSONResponse

@app.get("/custom")
async def custom():
    return JSONResponse(
        content={"ok": True},
        headers={"X-App-Version": "1.0.0"},
    )
```

# **Практически важные headers**

## **Authorization**

Обычно для bearer token:

```http
Authorization: Bearer <token>
```

FastAPI часто использует это через security dependencies (`OAuth2PasswordBearer` и т.д.).

## **WWW-Authenticate**

Очень важен при `401`.

Пример:

```python
raise HTTPException(
    status_code=401,
    detail="Invalid token",
    headers={"WWW-Authenticate": "Bearer"},
)
```

> 📌 Это корректный HTTP-сигнал клиенту, что нужна bearer-аутентификация.

## **Location**

Часто полезен при `201 Created`.

```python
from fastapi.responses import JSONResponse

@app.post("/users")
async def create_user():
    user_id = 123
    return JSONResponse(
        status_code=201,
        content={"id": user_id},
        headers={"Location": f"/users/{user_id}"},
    )
```

> 📌 Не всегда обязателен, но хороший REST-style сигнал.

# **3. Cookies — состояние на стороне браузера**

Cookies чаще используются, когда клиент — **браузер**.

Особенно для:

- session auth
- refresh token
- CSRF token
- remember me
- preferences

# **Как установить cookie**

```python
from fastapi import Response

@app.post("/login")
async def login(response: Response):
    response.set_cookie(
        key="session_id",
        value="abc123",
        httponly=True,
        secure=True,
        samesite="lax",
    )
    return {"ok": True}
```

# **Как читать cookie**

Через `Cookie(...)`:

```python
from fastapi import Cookie

@app.get("/profile")
async def profile(session_id: str | None = Cookie(default=None)):
    return {"session_id": session_id}
```

# **Важные cookie-флаги**

## **HttpOnly**

```python
httponly=True
```

### Что даёт:

- JS в браузере **не может читать cookie**
- снижает риск кражи токена через XSS

> 📌 Для auth-cookie это почти всегда must-have.


## **Secure**

```python
secure=True
```

### Что даёт:

- cookie отправляется **только по HTTPS**

> 📌 В production для auth-cookie — почти всегда must-have.


# **Cookies vs Authorization Header**

Очень хороший архитектурный вопрос.

## **Authorization header (Bearer token)**

Часто используют для:

- SPA + API
- mobile clients
- service-to-service
- public APIs

### Плюсы:

- явный контроль
- хорошо для API-клиентов
- не отправляется браузером автоматически
- проще для non-browser клиентов

### Минусы:

- если хранить токен в `localStorage` → риск при XSS
- надо аккуратно продумывать refresh flow


## **HttpOnly cookies**

Часто используют для:

- browser session auth
- server-driven web apps
- BFF / backend-for-frontend patterns

### Плюсы:

- JS не читает токен (`HttpOnly`)
- удобно для браузерных session flows

### Минусы:

- надо думать про **CSRF**
- CORS + credentials сложнее
- cross-site поведение tricky

# **🔥 Очень важно: cookie auth ≠ автоматическая безопасность**

Если auth в cookies:

- браузер **автоматически** отправляет cookie
- значит появляется риск **CSRF**

Поэтому часто нужны:

- CSRF token
- double submit cookie
- same-site стратегия
- careful CORS config

> 📌 **HttpOnly защищает от XSS-чтения cookie, но НЕ решает CSRF сам по себе.**


# **4. CORS — что это и зачем**

CORS = **Cross-Origin Resource Sharing**

Это механизм браузера, который решает:

> **Можно ли frontend с одного origin обращаться к API на другом origin?**

Например:

- frontend: `https://app.example.com`
- api: `https://api.example.com`

Для браузера это **different origin**.


# **Что такое origin**

Origin = комбинация:

- **scheme** (`http/https`)
- **host**
- **port**

То есть:

- `http://localhost:3000`
- `http://localhost:8000`

— это **разные origin**, даже если хост одинаковый.


# **Как включить CORS в FastAPI**

Через `CORSMiddleware`:

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

origins = [
    "http://localhost:3000",
    "https://app.example.com",
]

app.add_middleware(
    CORSMiddleware,
    allow_origins=origins,
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
)
```

# **Главное правило CORS**

## ❌ Не ставь бездумно:

```python
allow_origins=["*"]
```

если у тебя:

- cookies
- auth
- production frontend
- чувствительные endpoints


# **🔥 Очень важный production-факт**

Если:

```python
allow_credentials=True
```

то **нельзя** нормально использовать:

```python
allow_origins=["*"]
```

### Почему:

Браузер не позволит credentialed requests с wildcard origin.

> 📌 Если используются cookies / credentials → указывай **конкретные origin**.

Это **очень важный собесный момент**.


---

# **Что делает `allow_credentials=True`**

Разрешает браузеру отправлять:

- cookies
- Authorization headers (в контексте CORS)
- TLS client certs (редко)

⚠️ Но на практике чаще думают именно про:

- cookies
- auth-related requests


# **Когда CORS вообще имеет значение**

### CORS — это в первую очередь ограничение **браузера**.

То есть:

- browser frontend → да, важно
- Postman / curl → обычно CORS не мешает
- server-to-server → CORS не играет роли

💥 Это часто спрашивают.

# **6. Минимальные хорошие примеры**

# **Пример: 401 vs 403**

```python
from fastapi import FastAPI, HTTPException

app = FastAPI()

@app.get("/admin")
async def admin_panel(token: str | None = None):
    if token is None:
        raise HTTPException(
            status_code=401,
            detail="Not authenticated",
            headers={"WWW-Authenticate": "Bearer"},
        )

    is_admin = False

    if not is_admin:
        raise HTTPException(
            status_code=403,
            detail="Not enough permissions",
        )

    return {"ok": True}
```

# **Пример: установка cookie**

```python
from fastapi import FastAPI, Response

app = FastAPI()

@app.post("/login")
async def login(response: Response):
    response.set_cookie(
        key="access_token",
        value="some-token",
        httponly=True,
        secure=True,
        samesite="lax",
    )
    return {"ok": True}
```

## Status codes

- `200` — ok
- `201` — created
- `204` — success without body
- `400` — bad request / business invalid input
- `401` — not authenticated
- `403` — authenticated but forbidden
- `404` — not found
- `409` — conflict
- `422` — validation error (FastAPI/Pydantic)

## Headers

- request: `Authorization`, `Content-Type`, `X-Request-ID`
- response: `WWW-Authenticate`, `Location`, `Set-Cookie`, `Cache-Control`

## Cookies

- `HttpOnly` → JS не читает
- `Secure` → только HTTPS
- `SameSite=None` → требует `Secure=True`
- cookie auth → думай про CSRF