
## ✅ Как дать разные доступы для методов в одном **ViewSet**?

📌 В Django REST Framework доступ можно контролировать через:

- permissions_classes
- кастомные permission классы
- override метода `get_permissions()` ⭐ (самый правильный способ)

## ⭐ Способ №1 — Через `get_permissions()` (Лучший вариант)

👉 Позволяет задать разные permission для разных HTTP методов.

### Пример:

```python
from rest_framework.permissions import IsAuthenticated, IsAdminUser
from rest_framework.viewsets import ModelViewSet

class PostViewSet(ModelViewSet):
    queryset = Post.objects.all()
    serializer_class = PostSerializer

    def get_permissions(self):
        if self.action == "create":
            permission_classes = [IsAuthenticated]

        elif self.action in ["update", "destroy"]:
            permission_classes = [IsAdminUser]

        else:
            permission_classes = []

        return [permission() for permission in permission_classes]
```

📌 `self.action` — показывает текущую операцию:

- list
- retrieve
- create
- update
- destroy

## 🎯 Что сказать на собеседовании

> Лучший способ — переопределить `get_permissions()`, так как он позволяет назначать разные permissions для разных действий ViewSet через `self.action`.