
📌 **Транзакции** используются для того, чтобы группа операций с базой данных выполнялась **как единое целое**:

- Если всё успешно → изменения сохраняются
- Если ошибка → всё откатывается

## ⭐ Способы работы с транзакциями

## 1️⃣ Через `atomic()` (самый популярный способ)

👉 Используется как **контекстный менеджер**:

```python
from django.db import transaction

def my_view(request):
    with transaction.atomic():
        user = User.objects.create(username="test")
        Profile.objects.create(user=user)
```

📌 Если возникнет ошибка — все изменения откатятся.

## 2️⃣ Через декоратор `@transaction.atomic`

```python
from django.db import transaction

@transaction.atomic
def my_view(request):
    User.objects.create(username="test")
```

## ⭐ Что происходит внутри

- Django начинает транзакцию
- Выполняет SQL операции
- Делает COMMIT при успехе
- Делает ROLLBACK при ошибке

## ⭐ Когда использовать

- Переводы денег
- Создание связанных объектов
- Любые критические операции с БД

## 👉 Коротко для собеседования:

**Транзакции в Django реализуются через `transaction.atomic()`, который обеспечивает атомарность операций БД.** 🚀