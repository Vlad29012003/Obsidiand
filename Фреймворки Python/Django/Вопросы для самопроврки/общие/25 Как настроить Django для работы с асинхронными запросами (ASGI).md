
### ✅ Как настроить Django для работы с асинхронными запросами (ASGI)?

📌 ASGI нужен для:

- WebSockets
- Асинхронных запросов
- Реалтайм функциональности

## ⭐ 1. Установить ASGI сервер

```bash
pip install uvicorn
```
(Можно использовать также Daphne или Hypercorn)

## ⭐ 2. Проверить `asgi.py`

В проекте уже есть файл:

Он должен выглядеть примерно так:

```python
import os
from django.core.asgi import get_asgi_application

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'project.settings')

application = get_asgi_application()
```

## ⭐ 3. Запуск проекта через ASGI сервер

Вместо `runserver`:

```bash
uvicorn project_name.asgi:application --reload
```

## ⭐ 4. Использование асинхронных views (Django 3.1+)

```python
async def my_view(request):
    return HttpResponse("Async response")
```

## ⭐ 5. Что важно помнить

⚠️ Не все Django компоненты полностью async-safe  
⚠️ ORM работает в основном синхронно