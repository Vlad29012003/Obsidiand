
### ✅ Что такое `OuterRef` в Django?

📌 **`OuterRef`** используется в **subquery-запросах** для ссылки на поле **внешнего (родительского) запроса**.

👉 Часто применяется вместе с:

- `Subquery`
- Аннотациями
- Сложными фильтрами

---

## ⭐ Простыми словами

**`OuterRef` позволяет внутри подзапроса обратиться к полю объекта из внешнего запроса.**

## ⭐ Пример использования

```python
from django.db.models import OuterRef, Subquery
from .models import Book, Author

latest_book = Book.objects.filter(
    author=OuterRef('pk')
).order_by('-id')

authors = Author.objects.annotate(
    last_book=Subquery(latest_book.values('title')[:1])
)
```

👉 Здесь:

- `OuterRef('pk')` — ссылка на `Author.pk` из внешнего запроса
- `Subquery` — выполняет подзапрос

## 👉 Коротко для собеседования:

**`OuterRef` используется в Django ORM для ссылки на поля внешнего запроса при работе с Subquery.**