
## Что такое Throttling?

Throttling — ограничение количества запросов за период времени. Защищает API от:

- злоупотреблений и DDoS
- случайных бесконечных циклов на клиенте
- превышения лимитов внешних сервисов

```
Запрос пришёл
     ↓
Authentication → Permissions → Throttling → View
                                   ↓
                             Лимит исчерпан?
                             Да  → 429 Too Many Requests
                             Нет → продолжаем
```

## Встроенные классы

| Класс                | Кто считается          | Ключ кэша       |
| -------------------- | ---------------------- | --------------- |
| `AnonRateThrottle`   | Анонимные пользователи | IP-адрес        |
| `UserRateThrottle`   | Авторизованные         | user.id         |
| `ScopedRateThrottle` | По именованным scope   | user.id + scope |
## Быстрый старт
### settings.py

```python
REST_FRAMEWORK = {
    'DEFAULT_THROTTLE_CLASSES': [
        'rest_framework.throttling.AnonRateThrottle',
        'rest_framework.throttling.UserRateThrottle',
    ],
    'DEFAULT_THROTTLE_RATES': {
        'anon': '100/day',      # анонимы: 100 запросов в день
        'user': '1000/day',     # авторизованные: 1000 в день
    }
}
```

### Форматы лимитов

```python
'anon': '100/day'     # в день
'anon': '100/hour'    # в час
'anon': '100/minute'  # в минуту
'anon': '100/second'  # в секунду
```

DRF хранит счётчики в кэше Django — убедись что кэш настроен (по умолчанию LocMemCache, для прода — Redis).

## ScopedRateThrottle — разные лимиты для разных эндпоинтов

```python
# settings.py
REST_FRAMEWORK = {
    'DEFAULT_THROTTLE_CLASSES': [
        'rest_framework.throttling.ScopedRateThrottle',
    ],
    'DEFAULT_THROTTLE_RATES': {
        'auth':    '5/minute',    # логин/регистрация
        'uploads': '20/hour',     # загрузка файлов
        'public':  '200/day',     # публичные эндпоинты
    }
}

# views.py
class LoginView(APIView):
    throttle_scope = 'auth'       # ← указываем scope
    permission_classes = [AllowAny]
    ...

class FileUploadView(APIView):
    throttle_scope = 'uploads'
    ...

class PublicArticleListView(generics.ListAPIView):
    throttle_scope = 'public'
    ...
```

## Локальная настройка (на уровне View)

```python
from rest_framework.throttling import UserRateThrottle, AnonRateThrottle

class ArticleViewSet(viewsets.ModelViewSet):
    # Перекрывает глобальные настройки
    throttle_classes = [UserRateThrottle]

    # Или вообще без лимитов для конкретного view:
    throttle_classes = []
```


## Кастомный Throttle

### По пользователю с разными лимитами для разных тарифов

```python
from rest_framework.throttling import UserRateThrottle

class BurstRateThrottle(UserRateThrottle):
    """Короткий burst-лимит: защита от резких всплесков."""
    scope = 'burst'

class SustainedRateThrottle(UserRateThrottle):
    """Долгосрочный лимит."""
    scope = 'sustained'


# settings.py
REST_FRAMEWORK = {
    'DEFAULT_THROTTLE_CLASSES': [
        'myapp.throttles.BurstRateThrottle',
        'myapp.throttles.SustainedRateThrottle',
    ],
    'DEFAULT_THROTTLE_RATES': {
        'burst':     '60/minute',
        'sustained': '1000/day',
    }
}
```

### Throttle по тарифному плану пользователя

```python
from rest_framework.throttling import UserRateThrottle

class PlanBasedThrottle(UserRateThrottle):
    """Лимит зависит от тарифа пользователя."""

    def get_rate(self):
        # get_rate вызывается при инициализации — нет доступа к request
        # Поэтому переопределяем allow_request
        return None

    def allow_request(self, request, view):
        if not request.user.is_authenticated:
            self.rate = '50/day'
        elif request.user.profile.plan == 'pro':
            self.rate = '10000/day'
        elif request.user.profile.plan == 'basic':
            self.rate = '1000/day'
        else:
            self.rate = '100/day'

        self.num_requests, self.duration = self.parse_rate(self.rate)
        return super().allow_request(request, view)
```


## Настройка кэша для прода (Redis)

По умолчанию DRF использует `default` кэш Django. Для прода нужен Redis:

```bash
pip install django-redis
```

```python
# settings.py
CACHES = {
    'default': {
        'BACKEND': 'django_redis.cache.RedisCache',
        'LOCATION': 'redis://127.0.0.1:6379/1',
        'OPTIONS': {
            'CLIENT_CLASS': 'django_redis.client.DefaultClient',
        }
    }
}
```

## Ответ клиенту при превышении лимита

DRF автоматически возвращает `429 Too Many Requests` с заголовками:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 3600
Content-Type: application/json

{"detail": "Request was throttled. Expected available in 3600 seconds."}
```

### Кастомное сообщение об ошибке

```python
from rest_framework.exceptions import Throttled

class MyView(APIView):
    def throttled(self, request, wait):
        raise Throttled(detail={
            'message': 'Превышен лимит запросов',
            'retry_after_seconds': int(wait),
        })
```

## Шпаргалка

```
Публичный API (анонимы)?
  → AnonRateThrottle (по IP)

Авторизованные пользователи?
  → UserRateThrottle

Разные лимиты для разных эндпоинтов?
  → ScopedRateThrottle + throttle_scope = 'name'

Защита от burst-запросов?
  → Два throttle одновременно: burst (60/min) + sustained (1000/day)

Лимиты по тарифному плану?
  → Кастомный UserRateThrottle с переопределением allow_request

Продакшн?
  → Кэш на Redis, иначе счётчики не шарятся между воркерами
```

