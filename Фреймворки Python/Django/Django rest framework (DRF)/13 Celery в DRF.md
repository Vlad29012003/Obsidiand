
## Зачем нужны фоновые задачи?

Некоторые операции слишком долгие чтобы выполнять их прямо в HTTP-запросе:

```
❌ Без Celery:
HTTP Request → View → отправить 10к email → Response   (30 секунд, пользователь ждёт)

✅ С Celery:
HTTP Request → View → поставить задачу в очередь → Response (мгновенно)
                              ↓
                    Celery Worker забирает задачу
                              ↓
                    отправить 10к email (в фоне)
```

**Типичные задачи для Celery:**

- Отправка email / SMS / push-уведомлений
- Генерация PDF, обработка изображений
- Импорт/экспорт больших файлов
- Запросы к внешним API
- Периодические задачи (cron-jobs)
- Пересчёт статистики и кэша

## Архитектура

```
Django App
    │
    │  task.delay()        ← ставим задачу в очередь
    ▼
  Redis                    ← broker (хранит очередь задач)
    │
    │  забирает задачу
    ▼
Celery Worker              ← выполняет задачу
    │
    │  результат (опционально)
    ▼
  Redis / DB               ← backend (хранит результаты)
```

**Компоненты:**

- **Broker** — очередь сообщений (Redis или RabbitMQ). Принимает задачи от Django, отдаёт воркерам
- **Worker** — процесс который выполняет задачи
- **Backend** — хранилище результатов (опционально, тоже Redis)
- **Beat** — планировщик периодических задач (аналог cron)


## Установка

```bash
pip install celery redis django-celery-beat django-celery-results
```

```bash
# Запустить Redis (Docker)
docker run -d -p 6379:6379 redis:alpine

# Или локально
brew install redis && brew services start redis   # macOS
sudo apt install redis-server && sudo service redis start  # Ubuntu
```

## Настройка

### settings.py

```python
# Broker — Redis
CELERY_BROKER_URL = 'redis://localhost:6379/0'

# Backend для хранения результатов
CELERY_RESULT_BACKEND = 'redis://localhost:6379/0'

# Сериализация
CELERY_ACCEPT_CONTENT = ['json']
CELERY_TASK_SERIALIZER = 'json'
CELERY_RESULT_SERIALIZER = 'json'

# Таймзона
CELERY_TIMEZONE = 'Europe/Moscow'
CELERY_ENABLE_UTC = True

# Ограничения
CELERY_TASK_SOFT_TIME_LIMIT = 300   # 5 мин — SoftTimeLimitExceeded
CELERY_TASK_TIME_LIMIT = 600        # 10 мин — принудительное завершение
CELERY_TASK_MAX_RETRIES = 3

# Периодические задачи (нужен django-celery-beat)
INSTALLED_APPS = [
    ...
    'django_celery_beat',
    'django_celery_results',
]
```

### config/celery.py

```python
import os
from celery import Celery

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'config.settings')

app = Celery('myproject')

# Берём настройки из Django settings с префиксом CELERY_
app.config_from_object('django.conf:settings', namespace='CELERY')

# Автообнаружение tasks.py во всех INSTALLED_APPS
app.autodiscover_tasks()


@app.task(bind=True)
def debug_task(self):
    print(f'Request: {self.request!r}')
```

### config/__init__.py

```python
# Загружаем Celery при старте Django
from .celery import app as celery_app

__all__ = ('celery_app',)
```

## Создание задач

### Базовая задача

```python
# myapp/tasks.py
from celery import shared_task
from django.core.mail import send_mail


@shared_task
def send_welcome_email(user_id):
    from django.contrib.auth.models import User
    user = User.objects.get(pk=user_id)
    send_mail(
        subject='Добро пожаловать!',
        message=f'Привет, {user.username}!',
        from_email='noreply@example.com',
        recipient_list=[user.email],
    )
    return f'Email отправлен: {user.email}'
```

⚠️ Не передавай объекты Django в задачи — передавай только **ID**. Воркер сам загрузит объект из БД. Объекты не сериализуются и могут быть устаревшими.

### Запуск задачи

```python
# views.py
from .tasks import send_welcome_email

class RegisterView(generics.CreateAPIView):
    def perform_create(self, serializer):
        user = serializer.save()

        # .delay() — асинхронно, мгновенно возвращает AsyncResult
        send_welcome_email.delay(user.pk)

        # .apply_async() — больше опций
        send_welcome_email.apply_async(
            args=[user.pk],
            countdown=60,           # запустить через 60 секунд
            eta=datetime(2024, 1, 1, 12, 0),  # запустить в конкретное время
            expires=3600,           # отменить если не выполнена через час
            queue='emails',         # отправить в конкретную очередь
        )

        # .apply() — синхронно (для тестов)
        send_welcome_email.apply(args=[user.pk])
```

## Продвинутые задачи

### Retry — повторные попытки

```python
@shared_task(
    bind=True,
    max_retries=3,
    default_retry_delay=60,   # секунд между попытками
)
def send_notification(self, user_id, message):
    try:
        user = User.objects.get(pk=user_id)
        push_service.send(user.device_token, message)

    except push_service.NetworkError as exc:
        # Повторить через 2^retry * 60 секунд (экспоненциальный backoff)
        raise self.retry(
            exc=exc,
            countdown=2 ** self.request.retries * 60
        )

    except User.DoesNotExist:
        # Не повторять — пользователь не существует
        return None
```

### Цепочки и группы задач

```python

from celery import chain, group, chord

# chain — последовательно, результат передаётся в следующую задачу
pipeline = chain(
    download_file.s(url),
    process_image.s(),       # получит результат download_file
    upload_to_s3.s(bucket),
)
pipeline.delay()


# group — параллельно
job = group(
    send_email.s(user_id)
    for user_id in user_ids
)
job.delay()


# chord — группа + callback после завершения всех
result = chord(
    group(process_item.s(item_id) for item_id in items)
)(aggregate_results.s())
```

## Периодические задачи (Celery Beat)

### Вариант 1 — в settings.py (статично)

```python
from celery.schedules import crontab

CELERY_BEAT_SCHEDULE = {
    'cleanup-expired-tokens': {
        'task': 'myapp.tasks.cleanup_expired_tokens',
        'schedule': crontab(hour=3, minute=0),   # каждый день в 03:00
    },
    'send-daily-digest': {
        'task': 'myapp.tasks.send_daily_digest',
        'schedule': crontab(hour=9, minute=0, day_of_week='mon-fri'),
    },
    'refresh-cache': {
        'task': 'myapp.tasks.refresh_popular_articles_cache',
        'schedule': 300.0,   # каждые 5 минут (в секундах)
    },
}
```

### Вариант 2 — через django-celery-beat (динамично, из БД)

```python
# Можно управлять расписанием через Django Admin или API
from django_celery_beat.models import PeriodicTask, IntervalSchedule
import json

# Создать расписание программно
schedule, _ = IntervalSchedule.objects.get_or_create(
    every=10,
    period=IntervalSchedule.MINUTES,
)

PeriodicTask.objects.create(
    interval=schedule,
    name='Обновление кэша каждые 10 минут',
    task='myapp.tasks.refresh_cache',
    args=json.dumps([]),
)
```

### Примеры crontab

```python
from celery.schedules import crontab

crontab()                                    # каждую минуту
crontab(minute=0)                            # каждый час в :00
crontab(hour=8, minute=30)                   # каждый день в 08:30
crontab(day_of_week='monday')               # каждый понедельник в 00:00
crontab(day_of_month=1, hour=0, minute=0)   # 1-го числа каждого месяца
crontab(month_of_year=1, day_of_month=1)    # 1 января
```

## Очереди — разделение задач

```python
# settings.py
CELERY_TASK_ROUTES = {
    'myapp.tasks.send_email':      {'queue': 'emails'},
    'myapp.tasks.process_image':   {'queue': 'heavy'},
    'myapp.tasks.send_push':       {'queue': 'notifications'},
}

# Или задать очередь прямо в декораторе
@shared_task(queue='emails')
def send_email(user_id):
    ...
```
## Мониторинг с Flower

```bash
pip install flower
celery -A config flower
```
Flower даёт веб-интерфейс на `http://localhost:5555`:

- Список воркеров и их статус
- Очереди и количество задач
- История выполнения задач
- Возможность отменить задачу вручную