
📌 `class Meta` используется для настройки поведения модели.

## ⭐ Основные атрибуты

### 1️⃣ `db_table`

Имя таблицы в БД

```python
db_table = "custom_table_name"
```

### 2️⃣ `ordering`

Сортировка по умолчанию

```python
ordering = ['-created_at']
```

### 3️⃣ `verbose_name` / `verbose_name_plural`

Отображаемое имя в админке

```python
verbose_name = "Статья"
verbose_name_plural = "Статьи"
```


### 6️⃣ `constraints`

Современный способ задать ограничения

```python
from django.db import models

constraints = [
    models.UniqueConstraint(
        fields=['email', 'username'],
        name='unique_user'
    )
]
```

### 7️⃣ `indexes`

Создание индексов

```python
indexes = [
    models.Index(fields=['email'])
]
```

## 👉 Коротко для собеседования:

**Чаще всего используют: `db_table`, `ordering`, `abstract`, `verbose_name`, `constraints`, `indexes`, `permissions`.** 🚀