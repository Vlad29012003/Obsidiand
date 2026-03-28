
📌 **Модель (Model)** — это Python-класс, который представляет таблицу в базе данных.

👉 Каждый атрибут модели = колонка таблицы  
👉 Каждый объект модели = строка таблицы


## ⭐ Как модель связана с базой данных

Django использует **ORM (Object Relational Mapping)**:

👉 Python-код ←→ База данных  
👉 Позволяет работать с БД без SQL-запросов

## ⭐ Пример модели

```python
from django.db import models

class User(models.Model):
    name = models.CharField(max_length=100)
    age = models.IntegerField()
```

📌 После миграций Django создаёт таблицу:

- `User`
- Поля:
    - name
    - age

## ⭐ Как создать таблицу в БД

```bash
python manage.py makemigrations
python manage.py migrate
```

## 👉 Коротко для собеседования:

**Модель в Django — это класс, который через ORM связывает Python-объекты с таблицами базы данных.** 🚀