
## ✅ Зачем нужен декоратор **@action** в Django REST Framework?

📌 Декоратор `@action` используется в **ViewSet** для создания **дополнительных API-эндпоинтов**, которые не входят в стандартный CRUD.

👉 Стандартные методы ViewSet:

- list
- retrieve
- create
- update
- destroy

👉 `@action` позволяет добавить кастомную бизнес-логику.

## ⭐ Когда использовать

✔ Подтверждение публикации  
✔ Добавление лайков  
✔ Генерация отчетов  
✔ Любая нестандартная операция

## ⭐ Пример

```python
from rest_framework.decorators import action
from rest_framework.response import Response
from rest_framework.viewsets import ModelViewSet

class PostViewSet(ModelViewSet):
    queryset = Post.objects.all()
    serializer_class = PostSerializer

    @action(detail=True, methods=["post"])
    def publish(self, request, pk=None):
        return Response({"status": "published"})
```

👉 Создаст маршрут:
```
POST /posts/{id}/publish/
```

## ⭐ Параметры action

### `detail`

- `True` → работает с одним объектом
- `False` → работает со списком

## 🎯 Коротко для собеседования

> `@action` используется для добавления кастомных API методов в ViewSet, расширяя стандартный CRUD функционал.