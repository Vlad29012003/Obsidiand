
### ✅ Когда пригодится **Generic ForeignKey** в Django?

📌 **GenericForeignKey** позволяет создать связь модели **с разными типами моделей одновременно**.

👉 Используется через `django.contrib.contenttypes`.


## ⭐ Когда это нужно

### 1️⃣ Комментарии к разным моделям

Например:

- Комментарии могут относиться к:
    - Post
    - Product
    - Article

Одна модель `Comment` — много типов объектов.

### 2️⃣ Лайки / Рейтинги / Теги

Когда одна сущность может быть привязана:

- к посту
- к фото
- к видео
- к товару

## ⭐ Пример

```python
from django.contrib.contenttypes.fields import GenericForeignKey
from django.contrib.contenttypes.models import ContentType
from django.db import models

class Comment(models.Model):
    content_type = models.ForeignKey(ContentType, on_delete=models.CASCADE)
    object_id = models.PositiveIntegerField()
    content_object = GenericForeignKey('content_type', 'object_id')

    text = models.TextField()
```

## ⭐ Важно знать

❌ Нет реального ForeignKey на уровне БД  
❌ Нет каскадного удаления автоматически  
❌ Сложнее делать JOIN

## 👉 Коротко для собеседования:

**GenericForeignKey используется, когда нужно связать одну модель с разными типами моделей (например, универсальные комментарии или лайки).** 🚀