
## Зачем DRF, если есть Django?

Django — это full-stack фреймворк: он умеет рендерить HTML, работать с формами, управлять сессиями. Но когда нужно отдавать **данные**, а не страницы — например, для React-фронта или мобильного приложения — обычный Django становится неудобным.

DRF решает именно эту задачу: делает из Django удобный инструмент для построения REST FULL API.


## Сравнение по компонентам

| Концепция          | Django                              | DRF                                    |
| ------------------ | ----------------------------------- | -------------------------------------- |
| Ответ пользователю | `HttpResponse` / `render()` → HTML  | `Response` → JSON                      |
| Обработка данных   | `Forms` / `ModelForm`               | `Serializer` / `ModelSerializer`       |
| Представления      | `View`, `TemplateView`, `ListView`  | `APIView`, `GenericAPIView`, `ViewSet` |
| URL-роутинг        | `urlpatterns` вручную               | `Router` (автогенерация URL)           |
| Аутентификация     | Session / Cookies                   | Token, JWT, Session, OAuth             |
| Права доступа      | `login_required`, `user.has_perm()` | `permission_classes`                   |
| Тестирование       | `Client`                            | `APIClient`                            |

---
## Ключевые отличия в коде

### Обычный Django View

```python
from django.http import JsonResponse
from django.views import View
from .models import Article

class ArticleView(View):
    def get(self, request, pk):
        article = Article.objects.get(pk=pk)
        # Сериализацию пишем вручную!
        data = {
            'id': article.id,
            'title': article.title,
            'content': article.content,
        }
        return JsonResponse(data)
    
    def post(self, request):
        import json
        data = json.loads(request.body)  # Парсим вручную
        # Валидацию пишем вручную!
        article = Article.objects.create(**data)
        return JsonResponse({'id': article.id}, status=201)
```


### То же самое на DRF

```python
from rest_framework import generics
from .models import Article
from .serializers import ArticleSerializer

# Всё — CRUD готов в 3 строки
class ArticleDetailView(generics.RetrieveUpdateDestroyAPIView):
    queryset = Article.objects.all()
    serializer_class = ArticleSerializer
```

## Что DRF добавляет к Django

### 1. `Request` — расширенный объект запроса

```python
# Django: данные только из form-data
request.POST['title']

# DRF: умеет JSON, form-data, multipart автоматически
request.data['title']   # работает для любого Content-Type
request.query_params    # вместо request.GET (более явно)
```

### 2. `Response` — умный ответ

```python
from rest_framework.response import Response

# DRF сам определяет нужный формат (JSON, XML...)
# на основе заголовка Accept в запросе
return Response({'key': 'value'}, status=200)
```

### 3. `Serializer` — вместо Form + ручной сериализации

```python
from rest_framework import serializers
from .models import Article

class ArticleSerializer(serializers.ModelSerializer):
    class Meta:
        model = Article
        fields = ['id', 'title', 'content', 'created_at']
    
    # Валидация "из коробки" на основе модели
    # Автоматический to_representation (python → JSON)
    # Автоматический to_internal_value (JSON → python)
```

### 4. Browsable API

DRF из коробки рендерит **HTML-интерфейс** для API в браузере — можно тестировать без Postman.

---
## Когда НЕ нужен DRF

- Простой проект без отдельного фронта — обычного Django хватит
- Нужна только пара JSON-эндпоинтов — можно обойтись `JsonResponse`
- Используешь другой фреймворк (FastAPI, Flask)

## Когда DRF — правильный выбор

- SPA фронт (React, Vue, Angular)
- Мобильное приложение
- Публичное/внутреннее API
- Microservices на Django

## Архитектура DRF — общая схема

```
HTTP Request
     ↓
  Router / urls.py
     ↓
  View (APIView / ViewSet)
     ↓
  Permission & Authentication checks
     ↓
  Serializer (десериализация + валидация входных данных)
     ↓
  Queryset / Business Logic
     ↓
  Serializer (сериализация выходных данных)
     ↓
  Response (JSON)
```