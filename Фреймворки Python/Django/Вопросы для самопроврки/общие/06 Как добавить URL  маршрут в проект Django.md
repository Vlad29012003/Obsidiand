
1️⃣ Открыть `urls.py`

2️⃣ Импортировать `path` и нужный `view`:

```python
from django.urls import path
from .views import my_view
```

3️⃣ Добавить маршрут в `urlpatterns`:

```python
urlpatterns = [
    path('my-url/', my_view, name='my_url'),
]
```

**Маршрут добавляется в `urls.py` через `path()` внутри `urlpatterns`.** 🚀