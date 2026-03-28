

## ⭐ 1. Через Profile модель (самый безопасный и популярный способ)

👉 Создаём дополнительную модель и связываем через `OneToOneField`:

```python
from django.contrib.auth.models import User
from django.db import models

class Profile(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    phone = models.CharField(max_length=20)
```

✔ Не ломает Django auth  
✔ Можно добавлять любые поля

## ⭐ 2. Через кастомную модель пользователя (если проект новый)

👉 Наследуем `AbstractUser`:

```python
from django.contrib.auth.models import AbstractUser

class CustomUser(AbstractUser):
    phone = models.CharField(max_length=20)
```

👉 В `settings.py`:

```python
AUTH_USER_MODEL = 'app.CustomUser'
```

