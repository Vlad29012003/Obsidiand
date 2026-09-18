# 1. Главная идея

> **JWT-аутентификация обычно строится на двух токенах: короткоживущий `access token` для доступа к API и более долгоживущий `refresh token` для получения нового access token без повторного логина.**


Это позволяет совместить:

- **безопасность** → access token живёт недолго
- **удобство** → пользователь не логинится слишком часто

👉 **Middle insight:**  
JWT — это не просто “строка для авторизации”, а **подписанный набор claims**, который сервер должен **валидировать**, а не просто “декодировать”.


# 2. Зачем нужны два токена

## Access token

**Access token** используется для доступа к защищённым endpoint’ам.

Обычно:

- отправляется в  
    `Authorization: Bearer <token>`
- живёт **недолго**
    - например: **5–30 минут**

### Что внутри обычно есть

- `sub` → идентификатор пользователя
- `exp` → срок жизни
- `iat` → когда выдан
- `type` → `access`
- иногда:
    - `role`
    - `scopes`
    - `permissions`
    - `tenant`

👉 Его задача:

> **Дать быстрый и короткий доступ к API**



## Refresh token

**Refresh token** нужен не для доступа к API напрямую, а для **получения нового access token**.

Обычно:

- живёт **дольше**
    - например: **7–30 дней**
- отправляется на специальный endpoint:
    - `/auth/refresh`
- часто хранится:
    - в `HttpOnly` cookie
    - или более защищённо, чем access token

👉 Его задача:

> **Продлить сессию без повторного ввода логина/пароля**


# 3. Почему access token должен быть коротким

Если access token украли:

- злоумышленник сможет ходить в API
- пока токен не истечёт

Поэтому его делают:

- **короткоживущим**
- обычно **stateless**
- без долгого TTL

👉 **Middle+ insight:**  
Короткий TTL access token — это один из главных механизмов снижения ущерба при утечке.


# 4. Что обязательно проверять в JWT

Когда сервер получает JWT, он не должен просто делать:

```python
payload = jwt.decode(token, options={"verify_signature": False})
```

Так делать **нельзя** в нормальной auth-логике.


## Нормальная проверка включает:

- **подпись** (`signature`)
- **алгоритм** (`alg`)
- **`exp`** → не истёк ли токен
- **`sub`** → есть ли subject / user identity
- **тип токена** (`type`)
- при необходимости:
    - `iss` (issuer)
    - `aud` (audience)
    - `nbf`
    - custom claims

👉 Минимум, который ты уже правильно отметил:

- подпись
- `exp`
- `sub`
- claims


# 5. Access vs Refresh — критичное различие

Очень важное правило:

> **Refresh token нельзя использовать как access token.**

То есть:

- `access` → ходит в обычные API endpoint’ы
- `refresh` → только в endpoint обновления токена

Поэтому часто в payload кладут:

```python
"type": "access"
```
или

```python
"type": "refresh"
```

И при проверке это **обязательно валидируют**.

👉 **Middle insight:**  
Если не различать тип токена, можно случайно открыть серьёзную дыру в auth flow.


# 6. Как выглядит стандартный flow

## 1. Логин

Пользователь отправляет:

- логин / пароль

Сервер проверяет credentials и выдаёт:

- `access_token`
- `refresh_token`

---

## 2. Доступ к API

Клиент отправляет:

```http
Authorization: Bearer <access_token>
```

Сервер:
- валидирует токен
- извлекает `sub`
- получает `current_user`

## 3. Access token истёк

API начинает отвечать:

- `401 Unauthorized`

## 4. Обновление

Клиент отправляет refresh token на:

- `/auth/refresh`

Сервер:

- валидирует refresh token
- проверяет, что это именно `type=refresh`
- выдаёт новый:
    - access token
    - иногда новый refresh token (rotation)


## 4. Обновление

Клиент отправляет refresh token на:

- `/auth/refresh`

Сервер:

- валидирует refresh token
- проверяет, что это именно `type=refresh`
- выдаёт новый:
    - access token
    - иногда новый refresh token (rotation)


## Refresh token

Часто лучше хранить:

- в **HttpOnly cookie**

Потому что:

- JS не может его прочитать
- меньше риск кражи через XSS

Но тогда надо помнить про:

- `Secure`
- `SameSite`
- CSRF strategy

👉 **Middle+ insight:**  
Связка “access token в памяти + refresh token в HttpOnly cookie” — очень частый production-паттерн.


# 8. Stateless JWT vs реальный logout

Это очень важный практический момент.

Если access token полностью stateless:

- сервер не хранит его состояние
- пока токен не истёк — он валиден

Это значит:

- **logout не “убивает” access token мгновенно**
- он просто перестанет работать, когда истечёт TTL

👉 Поэтому logout обычно делают через:

- удаление refresh token
- инвалидирование refresh session в БД / Redis
- blacklist / denylist (реже, если нужно)


# 9. Refresh token rotation (middle+)

**Refresh token rotation** = при каждом refresh:

- старый refresh token становится недействительным
- выдаётся **новый refresh token**

### Зачем это нужно

Если refresh token украли:

- повторное использование старого токена можно обнаружить
- можно инвалидировать всю refresh-сессию

👉 Это уже **более production-grade** схема, чем “один refresh на месяц”.


# 10. Что часто делают неправильно

## Ошибка №1: слишком долгий access token

Плохо:

- access token живёт 7 дней

Лучше:

- access token живёт 5–30 минут

---

## Ошибка №2: refresh token используется как обычный Bearer

Это ломает разделение ролей токенов.

---

## Ошибка №3: не проверяют `type`

Если не проверить `type=access|refresh`, можно принять не тот токен не в том месте.

---

## Ошибка №4: просто decode без нормальной валидации

JWT нужно:

- **проверять**
- а не просто “читать payload”

---

## Ошибка №5: хранить всё только в `localStorage` и считать это secure

Это частая junior-ошибка.


# 11. Практический FastAPI mindset

В FastAPI обычно делают так:

- `create_access_token(...)`
- `create_refresh_token(...)`
- `get_current_user(...)` → принимает **только access token**
- `/auth/refresh` → принимает **только refresh token**
- `get_current_user(...)` валидирует:
    - подпись
    - `exp`
    - `sub`
    - `type == "access"`

👉 Это уже **здоровый базовый middle-level подход**.