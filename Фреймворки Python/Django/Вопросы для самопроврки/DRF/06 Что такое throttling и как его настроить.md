

📌 **Throttling** — это механизм ограничения количества запросов от пользователя за определённый период времени.

👉 Используется для:

- защиты от DDoS
- ограничения нагрузки
- защиты API

## ⭐ Как работает

DRF отслеживает:

- IP пользователя
- User token
- Сессию

И блокирует запросы, если лимит превышен.


## ⭐ Типы throttling в DRF

### 1️⃣ **AnonRateThrottle**

👉 Ограничивает **анонимных пользователей**.

### 2️⃣ **UserRateThrottle**

👉 Ограничивает **авторизованных пользователей**.


### 3️⃣ **ScopedRateThrottle**

👉 Ограничение по конкретному endpoint.


## ⭐ Как настроить Throttling

```python
REST_FRAMEWORK = {
    "DEFAULT_THROTTLE_CLASSES": [
        "rest_framework.throttling.AnonRateThrottle",
        "rest_framework.throttling.UserRateThrottle",
    ],
    "DEFAULT_THROTTLE_RATES": {
        "anon": "5/minute",
        "user": "100/hour",
    },
}
```

### 2️⃣ Настроить в View

```python
from rest_framework.throttling import UserRateThrottle

class PostViewSet(ModelViewSet):
    throttle_classes = [UserRateThrottle]
```


## 🎯 Коротко для собеседования

> Throttling — это механизм ограничения количества запросов к API. Настраивается через `throttle_classes` и настройки `REST_FRAMEWORK`.