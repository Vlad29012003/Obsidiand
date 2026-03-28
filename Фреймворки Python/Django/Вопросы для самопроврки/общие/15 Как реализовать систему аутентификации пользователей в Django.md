
📌 Django уже имеет встроенную систему аутентификации.

## 1️⃣ Подключить auth приложения (обычно уже есть)

В `INSTALLED_APPS`:

```python
'django.contrib.auth',
'django.contrib.contenttypes',
```

## 2️⃣ Использовать встроенную модель пользователя

Импорт:

```python
from django.contrib.auth.models import User
```

## 3️⃣ Регистрация пользователя

```python
user = User.objects.create_user(
    username='name',
    password='password'
)
```

## 4️⃣ Авторизация пользователя

```python
from django.contrib.auth import authenticate, login

user = authenticate(request, username=username, password=password)

if user is not None:
    login(request, user)
```

## 5️⃣ Выход пользователя

```python
from django.contrib.auth import logout
logout(request)
```

## 👉 Кратко для собеседования:

**Аутентификация в Django строится на встроенном auth-системе → create_user → authenticate → login → logout.** 🚀