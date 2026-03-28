
## ⭐ `QuerySet.count()` — правильный способ

```python
User.objects.filter(is_active=True).count()
```

👉 Выполняет SQL:

```sql
SELECT COUNT(*)
FROM users
WHERE is_active = true;
```

✔ Очень быстро  
✔ Не загружает объекты в память

## ⭐ `len(queryset)` — менее оптимально

```python
len(User.objects.filter(is_active=True))
```

👉 Django:

1. Загружает **все объекты**
2. Затем считает длину списка

❌ Плохо для больших данных.


## ⭐ Когда можно использовать `len()`

Если queryset уже загружен:

```python
users = list(User.objects.all())
len(users)
```

## 👉 Коротко для собеседования:

**`count()` выполняет подсчёт в базе (быстро и эффективно), а `len()` загружает объекты в память.** 🚀