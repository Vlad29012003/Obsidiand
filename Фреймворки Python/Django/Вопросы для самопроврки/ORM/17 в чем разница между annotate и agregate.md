
### ✅ Разница между `annotate()` и `aggregate()` в Django

📌 Оба используются для агрегатных функций (Count, Sum, Avg и т.д.), но работают по-разному.

## ⭐ `aggregate()` — возвращает одно итоговое значение

👉 Делает агрегат по всему QuerySet  
👉 Возвращает **словарь**

```python
from django.db.models import Count

User.objects.aggregate(total=Count('id'))
```

Результат:

```python
{'total': 100}
```

✔ Один результат  
✔ Не возвращает объекты

## ⭐ `annotate()` — добавляет поле к каждому объекту

👉 Делает агрегат **для каждого объекта**  
👉 Возвращает QuerySet

```python
from django.db.models import Count

Author.objects.annotate(book_count=Count('book'))
```

Теперь у каждого `Author` есть поле `book_count`.

✔ Работает по GROUP BY  
✔ Возвращает объекты с дополнительным полем

## 👉 Коротко для собеседования:

**`aggregate()` — одно итоговое значение.**  
**`annotate()` — добавляет агрегат к каждому объекту.** 🚀