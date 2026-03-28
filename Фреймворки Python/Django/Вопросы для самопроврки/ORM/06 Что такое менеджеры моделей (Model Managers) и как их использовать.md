
📌 **Manager** — это интерфейс, через который Django выполняет **запросы к базе данных**.

👉 По умолчанию у каждой модели есть менеджер:

```python
objects
```

Пример:

```python
User.objects.all()
```

## ⭐ Как использовать Model Managers?

### 1️⃣ Создание кастомного менеджера

```python
from django.db import models

class ActiveUserManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(is_active=True)
```

## ⭐ Когда использовать

- Фильтрация часто используемых запросов
- Реализация бизнес-логики доступа к данным
- Упрощение query-кода


---

## 👉 Коротко для собеседования:

**Model Manager — это слой для работы с запросами к БД, позволяющий создавать кастомную логику выборки данных.** 🚀