
📌 В Django это реализуется через **ForeignKey**.

👉 Один объект может иметь **много связанных объектов**.

---

## ⭐ Как это выглядит

```python
from django.db import models

class Author(models.Model):
    name = models.CharField(max_length=100)

class Book(models.Model):
    author = models.ForeignKey(
        Author,
        on_delete=models.CASCADE
    )
    title = models.CharField(max_length=200)
```

## ⭐ Что означает `on_delete`

Определяет поведение при удалении связанного объекта:

- `CASCADE` — удалить все связанные записи
- `SET_NULL` — установить NULL
- `PROTECT` — запретить удаление
- `SET_DEFAULT` — установить значение по умолчанию

## ⭐ Как получать данные

Получить книги автора:

```python
author = Author.objects.first()
books = author.book_set.all()
```

## 👉 Коротко для собеседования:

**Один ко многим в Django реализуется через `ForeignKey`, где ForeignKey ставится на «много» сторону.** 🚀