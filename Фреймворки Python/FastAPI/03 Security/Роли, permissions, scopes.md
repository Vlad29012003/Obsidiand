
# 1. Главная идея

> **Authentication отвечает на вопрос “кто ты?”, а authorization — “что тебе можно?”.  
> Роли дают грубый уровень доступа, а permissions / scopes — более точный и управляемый контроль.**


В FastAPI это обычно выглядит так:

- сначала получаем `current_user`
- потом проверяем:
    - **role**
    - **permissions**
    - **scopes**
    - ownership / resource access

👉 **Middle insight:**  
Настоящая безопасность почти никогда не заканчивается на `get_current_user()`.



# 2. Базовое различие

## Role

**Role** — это **грубая категория пользователя**.

Примеры:

- `admin`
- `manager`
- `support`
- `user`

### Когда role удобна

- быстро ограничить доступ к разделу
- дать доступ по “должности”
- простые бизнес-правила

👉 Role отвечает на вопрос:

> **“К какому классу пользователей относится человек?”**


## Permission

**Permission** — это **конкретное действие**, которое можно или нельзя выполнять.

Примеры:

- `users:read`
- `users:update`
- `orders:create`
- `orders:refund`
- `reports:export`

👉 Permission отвечает на вопрос:

> **“Что конкретно пользователь может сделать?”**


## Scope

**Scope** — это обычно **permission-like строка**, чаще всего используемая в OAuth2 / Bearer token сценариях.

Примеры:

- `profile:read`
- `items:write`
- `admin:read`

В FastAPI scopes часто используются вместе с:

- `OAuth2PasswordBearer`
- `Security(...)`
- `SecurityScopes`

👉 Практически:

- **permission** = бизнес-право
- **scope** = формат передачи/описания права в auth-схеме (часто через токен)


# 3. Как думать правильно

## Role = coarse-grained access (крупнозернистый доступ)

Роль — это **верхнеуровневый фильтр**.

Пример:

- `admin` → может зайти в admin panel
- `support` → может видеть тикеты
- `user` → только свои данные

Но роль часто **слишком грубая**.

Проблема:

- два `manager` могут иметь разный набор возможностей
- со временем роли начинают “раздуваться”
- появляется `admin`, `super_admin`, `regional_admin`, `support_admin`, и всё ломается 😄

RBAC (Role-Based Access Control) — это ==метод управления доступом, при котором права назначаются не отдельным пользователям, а ролям (например, «менеджер», «администратор»), а затем эти роли присваиваются сотрудникам==.

Если система растёт, **чистый RBAC только на ролях начинает плохо масштабироваться**.


## Permissions = fine-grained access (детальный доступ)

Permissions дают **точный контроль**.

Пример:

- один user может:
    - читать заказы
    - но не удалять
- другой:
    - читать + изменять
    - но не экспортировать

Это уже ближе к реальной бизнес-логике.

👉 Поэтому на практике часто делают:

- **role → набор permissions**

То есть:

- `admin` → много permissions
- `manager` → ограниченный набор
- `support` → свой набор

# 4. Практическая модель, которую любят в реальных проектах


# 4. Практическая модель, которую любят в реальных проектах

## Самый понятный подход

### 1. User имеет role

```python
user.role = "manager"
```

### 2. Role мапится на permissions

```python
ROLE_PERMISSIONS = {
    "admin": {"users:read", "users:update", "users:delete"},
    "manager": {"users:read", "users:update"},
    "user": {"users:read_self"},
}
```

### 3. Endpoint проверяет нужное permission

```python
def require_permission(permission: str):
    def checker(current_user = Depends(get_current_user)):
        permissions = ROLE_PERMISSIONS.get(current_user.role, set())
        if permission not in permissions:
            raise HTTPException(status_code=403, detail="Forbidden")
        return current_user
    return checker
```

```python
@app.get("/users")
async def get_users(
    current_user = Depends(require_permission("users:read"))
):
    return {"ok": True}
```

👉 Это уже **очень нормальный middle-level pattern**.


# 5. 401 vs 403 — критично

Очень важный момент, который часто путают:

- **401 Unauthorized**  
    = пользователь **не аутентифицирован**
    - нет токена
    - токен битый
    - токен просрочен
- **403 Forbidden**  
    = пользователь **аутентифицирован, но прав недостаточно**

👉 Запомни правило:

> **Сначала identity, потом access.**  
> Если личность не подтверждена → `401`  
> Если подтверждена, но нельзя → `403`


# 6. Где проверять доступ в FastAPI

Обычно access-check делают через:

- `Depends(...)`
- `Security(...)`
- отдельные policy-функции
- service 

## Простой вариант — dependency

```python
from fastapi import Depends, HTTPException

def require_role(*allowed_roles: str):
    def checker(current_user = Depends(get_current_user)):
        if current_user.role not in allowed_roles:
            raise HTTPException(status_code=403, detail="Forbidden")
        return current_user
    return checker
```

```python 
@app.get("/admin")
async def admin_panel(
    current_user = Depends(require_role("admin"))
):
    return {"message": "admin only"}
```
👉 Для простых систем это отлично.


---

# 7. Где role-check уже недостаточно

Вот типичный кейс:

```python
GET /users/{user_id}
```

Недостаточно проверить только роль.

Нужно ещё проверить:

- это **сам пользователь**?
- или это **admin**?
- или **manager своего отдела**?

👉 Это уже **resource-level authorization**.

То есть правило не просто:

- “роль admin”
А:
- `user.id == path_user_id`
- **или**
- `admin`
- **или**
- есть permission `users:read:any`

**Вот здесь начинается настоящий middle+.**


# 10. Best practice 

> **Не строй всю авторизацию только на ролях.**

Хорошая схема:

- **Authentication** → `get_current_user()`
- **Role** → high-level grouping
- **Permissions / scopes** → точный доступ
- **Ownership / resource rules** → защита конкретных данных

👉 Самая здоровая мысль:

> **Role — это удобно, но permission-based access масштабируется лучше.**