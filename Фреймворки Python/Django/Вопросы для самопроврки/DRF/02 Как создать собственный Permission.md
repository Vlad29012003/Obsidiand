
## ✅ Как создать собственный Permission в Django

В Django кастомные permissions создаются **в модели** через `class Meta`.

---

## ⭐ 1️⃣ Создание permission в модели

```python
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=255)

    class Meta:
        permissions = [
            ("can_publish", "Can publish post"),
            ("can_archive", "Can archive post"),
        ]
```
📌 Формат:

```python
("codename", "Human readable name")
```

## ⭐ 2️⃣ Применить миграции

```bash
python manage.py makemigrations
python manage.py migrate
```

## 🎯 Что сказать на собеседовании

> Кастомные permissions создаются в `class Meta` модели через `permissions = [...]`, после миграции назначаются группе или пользователю и проверяются через `user.has_perm()`.