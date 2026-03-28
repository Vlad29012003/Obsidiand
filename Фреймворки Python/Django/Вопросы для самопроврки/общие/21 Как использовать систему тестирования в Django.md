
## 📌 Django имеет встроенный тестовый фреймворк на базе **unittest**.
---

## ⭐ 1. Создать тесты в приложении

Создаётся файл:

```python
app_name/tests.py
```

или папка:

```
app_name/tests/
```

## ⭐ 2. Написать тест

Пример:

```python
from django.test import TestCase
from .models import User

class UserTest(TestCase):

    def test_user_creation(self):
        user = User.objects.create(username="test")
        self.assertEqual(user.username, "test")
```

## ⭐ 3. Запустить тесты

```python
python manage.py test
```

## ⭐ 4. Что можно тестировать

- Models
- Views
- Forms
- API endpoints