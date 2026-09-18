# 1. Главная идея

> **Authentication и Authorization — это два разных слоя безопасности.  
> Authentication отвечает на вопрос “кто ты?”, а Authorization — “что тебе можно?”.**


В FastAPI эти два этапа почти всегда идут **последовательно**:

1. Сначала система **идентифицирует пользователя**
2. Потом проверяет, **есть ли у него доступ** к действию или ресурсу

👉 **Middle insight:**  
Многие новички делают `get_current_user()` и думают, что безопасность готова.  
На самом деле это обычно только **Authentication**, а не вся security-логика.


# 2. Authentication (AuthN)

## Что это такое

**Authentication** — это проверка личности пользователя.

То есть система отвечает на вопрос:

> **“Кто ты?”**

### Примеры

- логин + пароль
- JWT access token
- session cookie
- API key
- OAuth2 provider

### Что результатом обычно становится

После успешной authentication приложение понимает:

- кто пользователь
- его `user_id`
- его identity / subject (`sub`)
- иногда:
    - роль
    - scopes
    - tenant
    - device / session info

👉 Обычно итог authentication в FastAPI:

```python
current_user = Depends(get_current_user)
```

# 3. Authorization (AuthZ)

## Что это такое

**Authorization** — это проверка прав доступа.

То есть система отвечает на вопрос:

> **“Что тебе можно?”**

После того как пользователь уже опознан, система проверяет:

- можно ли зайти в endpoint
- можно ли читать/изменять данные
- можно ли работать именно с этим ресурсом
- хватает ли роли / permissions / scopes


### Примеры

- `admin` может удалить пользователя
- обычный `user` может читать только свой профиль
- токен со scope `items:read` не может делать `POST /items`

👉 Обычно authorization в FastAPI реализуется через:

- `Depends(...)`
- `Security(...)`
- role checks
- permission checks
- ownership checks
- policy/service layer


# 4. Ключевое различие

## Authentication = identity

Система проверяет:

- есть ли credentials
- валидны ли они
- не просрочен ли токен
- существует ли пользователь

### Если authentication не прошла:

- обычно **401 Unauthorized**


## Authorization = access control

Система проверяет:

- хватает ли прав
- есть ли нужная роль
- есть ли permission/scope
- можно ли трогать **именно этот объект**

### Если authorization не прошла:

- обычно **403 Forbidden**


# 6. Как это выглядит в FastAPI

## Шаг 1: Authentication

```python
async def get_current_user(token: str = Depends(oauth2_scheme)):
    payload = decode_token(token)
    return get_user_from_db(payload["sub"])
```
Здесь происходит:

- получение токена
- проверка токена
- извлечение пользователя


---

## Шаг 2: Authorization

```python
def require_admin(current_user = Depends(get_current_user)):
    if current_user.role != "admin":
        raise HTTPException(status_code=403, detail="Forbidden")
    return current_user
```

Здесь происходит:

- проверка роли
- решение: пускать или нет

## Использование в endpoint

```python
@app.delete("/users/{user_id}")
async def delete_user(
    current_user = Depends(require_admin)
):
    return {"ok": True}
```

👉 Здесь:

- `get_current_user()` → **Authentication**
- `require_admin()` → **Authorization**


# 7. Где новички чаще всего ошибаются

## Ошибка №1: смешивают AuthN и AuthZ

Пример плохого мышления:

- “Я уже проверил токен, значит всё безопасно”

Нет.

Проверка токена означает только:

- пользователь существует
- токен валиден

Но **не означает**, что ему можно:

- удалять пользователей
- смотреть чужие данные
- вызывать admin endpoints


## Ошибка №2: делают только role-check

Например:

- `role == "user"`

Но забывают проверить:

- это **его собственный ресурс**?
- можно ли ему менять **именно этот объект**?

👉 Пример:

```python
GET /users/{user_id}
```

Недостаточно проверить, что это просто `user`.

Нужно ещё проверить:

- `current_user.id == user_id`
- или у него есть elevated access

Это уже **resource-level authorization**.


# 8. Правильная практическая схема

Хорошая production-модель обычно такая:

1. **Authentication**
    - установить identity (`current_user`)
2. **Authorization**
    - проверить:
        - role
        - permissions / scopes
        - ownership
        - business rules

👉 То есть:

> **Authentication создаёт контекст пользователя,  
> Authorization принимает решение по доступу.**