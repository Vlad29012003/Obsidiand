Это функция или классы которые обрабатывают запросы и возвращяют ответ

## Иерархия Views

```
APIView                        ← самый базовый 
   └── GenericAPIView ←      добавляет queryset, serializer_class  
            └── Mixins (List, Create, Retrieve, Update, Destroy) 
                   └── Generic Views ← готовые комбинации (ListCreateAPIView и т.д.) 
                   

ViewSet ←                               объединяет несколько views в один класс   └── GenericViewSet 
          └── ModelViewSet ← полный CRUD автоматически 
          └── ReadOnlyModelViewSet ← только GET
```


## 1. APIView — базовый уровень

Полный контроль, пишешь всё вручную.

```python 
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework import status
from .models import Article
from .serializers import ArticleSerializer

class ArticleListView(APIView):
    permission_classes = [IsAuthenticated]
    authentication_classes = [TokenAuthentication]
    
    def get(self, request):
        articles = Article.objects.all()
        serializer = ArticleSerializer(articles, many=True)
        return Response(serializer.data)
    
    def post(self, request):
        serializer = ArticleSerializer(data=request.data)
        if serializer.is_valid():
            serializer.save(author=request.user)  # передача доп. данных в create()
            return Response(serializer.data, status=status.HTTP_201_CREATED)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)


class ArticleDetailView(APIView):
    def get_object(self, pk):
        try:
            return Article.objects.get(pk=pk)
        except Article.DoesNotExist:
            raise Http404
    
    def get(self, request, pk):
        article = self.get_object(pk)
        serializer = ArticleSerializer(article)
        return Response(serializer.data)
    
    def put(self, request, pk):
        article = self.get_object(pk)
        serializer = ArticleSerializer(article, data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)
    
    def delete(self, request, pk):
        article = self.get_object(pk)
        article.delete()
        return Response(status=status.HTTP_204_NO_CONTENT)
```

**Когда использовать:** нестандартная логика, несколько моделей, сложные условия.

## 2. Generic Views — готовые комбинации

```python
from rest_framework import generics
from rest_framework.permissions import IsAuthenticatedOrReadOnly

class ArticleListCreateView(generics.ListCreateAPIView):
    queryset = Article.objects.all()
    serializer_class = ArticleSerializer
    permission_classes = [IsAuthenticatedOrReadOnly]
    
    # Переопределение queryset (динамически)
    def get_queryset(self):
        return Article.objects.filter(is_published=True)
    
    # Автоматически подставить автора при создании
    def perform_create(self, serializer):
        serializer.save(author=self.request.user)


class ArticleDetailView(generics.RetrieveUpdateDestroyAPIView):
    queryset = Article.objects.all()
    serializer_class = ArticleSerializer
    
    # Разные сериализаторы для чтения и записи
    def get_serializer_class(self):
        if self.request.method in ['PUT', 'PATCH']:
            return ArticleWriteSerializer
        return ArticleReadSerializer
```

### Все Generic Views

| Класс                          | Методы                  | Описание               |
| ------------------------------ | ----------------------- | ---------------------- |
| `ListAPIView`                  | GET                     | Список объектов        |
| `CreateAPIView`                | POST                    | Создание               |
| `RetrieveAPIView`              | GET                     | Один объект            |
| `UpdateAPIView`                | PUT, PATCH              | Обновление             |
| `DestroyAPIView`               | DELETE                  | Удаление               |
| `ListCreateAPIView`            | GET, POST               | Список + создание      |
| `RetrieveUpdateAPIView`        | GET, PUT, PATCH         | Детали + обновление    |
| `RetrieveDestroyAPIView`       | GET, DELETE             | Детали + удаление      |
| `RetrieveUpdateDestroyAPIView` | GET, PUT, PATCH, DELETE | Полный CRUD для одного |

### Хуки (perform_*)

```python 
class ArticleListCreateView(generics.ListCreateAPIView):
    def perform_create(self, serializer):
        # вместо serializer.save() напрямую
        serializer.save(author=self.request.user, ip=self.request.META['REMOTE_ADDR'])
    
    # Аналогично для update/destroy:
    # def perform_update(self, serializer): ...
    # def perform_destroy(self, instance): ...
```


## 3. ViewSets — всё в одном классе

ViewSet объединяет list, create, retrieve, update, destroy в одном классе.

```python
from rest_framework import viewsets
from rest_framework.decorators import action
from rest_framework.response import Response

class ArticleViewSet(viewsets.ModelViewSet):
    queryset = Article.objects.all()
    serializer_class = ArticleSerializer
    
    # Кастомные действия через @action
    @action(detail=True, methods=['post'], url_path='publish')
    def publish(self, request, pk=None):
        article = self.get_object()
        article.is_published = True
        article.save()
        return Response({'status': 'опубликовано'})
    
    @action(detail=False, methods=['get'], url_path='popular')
    def popular(self, request):
        popular = self.get_queryset().order_by('-views')[:10]
        serializer = self.get_serializer(popular, many=True)
        return Response(serializer.data)
```

### Автоматические маршруты ViewSet

| Метод  | URL                       | Action                |
| ------ | ------------------------- | --------------------- |
| GET    | `/articles/`              | `list`                |
| POST   | `/articles/`              | `create`              |
| GET    | `/articles/{pk}/`         | `retrieve`            |
| PUT    | `/articles/{pk}/`         | `update`              |
| PATCH  | `/articles/{pk}/`         | `partial_update`      |
| DELETE | `/articles/{pk}/`         | `destroy`             |
| POST   | `/articles/{pk}/publish/` | `publish` (кастомный) |
| GET    | `/articles/popular/`      | `popular` (кастомный) |

### Подключение через Router

```python
# urls.py
from rest_framework.routers import DefaultRouter
from . import views

router = DefaultRouter()
router.register('articles', views.ArticleViewSet, basename='article')
# router.register('comments', views.CommentViewSet)  # добавить ещё

urlpatterns = [
    path('api/', include(router.urls)),
]
```

### ReadOnlyModelViewSet — только чтение

```python
class CategoryViewSet(viewsets.ReadOnlyModelViewSet):
    queryset = Category.objects.all()
    serializer_class = CategorySerializer
    # Доступны только GET /categories/ и GET /categories/{pk}/
```

## 4. @api_view — функциональный вид

Для простых случаев или когда привык к FBV:

```python
from rest_framework.decorators import api_view, permission_classes
from rest_framework.permissions import IsAuthenticated

@api_view(['GET', 'POST'])
@permission_classes([IsAuthenticated])
def articles_view(request):
    if request.method == 'GET':
        articles = Article.objects.all()
        serializer = ArticleSerializer(articles, many=True)
        return Response(serializer.data)
    
    elif request.method == 'POST':
        serializer = ArticleSerializer(data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data, status=201)
        return Response(serializer.errors, status=400)
```

## Шпаргалка: что выбрать?

```
Простой CRUD без особой логики?
  → ModelViewSet + Router

Нужен CRUD, но с особой логикой (кастомный queryset, хуки)?
  → Generic Views (ListCreateAPIView и т.д.)

Нестандартный эндпоинт (не CRUD, несколько моделей)?
  → APIView

Быстрый прототип или FBV стиль?
  → @api_view
```

## `get_queryset` и `get_object` — переопределение

```python
class ArticleViewSet(viewsets.ModelViewSet):
    serializer_class = ArticleSerializer
    
    def get_queryset(self):
        # Фильтрация по параметрам запроса
        qs = Article.objects.all()
        
        category = self.request.query_params.get('category')
        if category:
            qs = qs.filter(category__slug=category)
        
        # Или: только статьи текущего пользователя
        # return qs.filter(author=self.request.user)
        
        return qs.select_related('author', 'category').prefetch_related('tags')
    
    def get_object(self):
        # Кастомная логика получения объекта
        obj = super().get_object()
        # Проверка доп. прав
        self.check_object_permissions(self.request, obj)
        return obj
```

## Request и Response в DRF

```python
# request.data        — тело запроса (JSON, form-data, multipart)
# request.query_params — параметры строки запроса (?key=value)
# request.user        — текущий пользователь
# request.auth        — токен/сессия
# request.method      — HTTP метод

# Response(data, status, headers, content_type)
from rest_framework import status

Response(data)                              # 200
Response(data, status=status.HTTP_201_CREATED)
Response({'error': 'msg'}, status=status.HTTP_400_BAD_REQUEST)
Response(status=status.HTTP_204_NO_CONTENT)
```