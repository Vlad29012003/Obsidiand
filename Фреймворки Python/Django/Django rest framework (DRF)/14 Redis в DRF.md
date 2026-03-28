
Redis (Remote Dictionary Server) — **in-memory хранилище** данных типа ключ-значение. Работает в оперативной памяти — поэтому работает на порядки быстрее обычной БД.

```
PostgreSQL  →  данные на диске  →  ~1-10 мс на запрос
Redis       →  данные в памяти  →  ~0.1 мс на запрос
```

**Что хранят в Redis в Django-проектах:**

- Кэш (вместо Memcache)
- Сессии пользователей
- Очередь задач для Celery (broker)
- Результаты задач Celery (backend)
- Rate limiting счётчики (Throttling)
- Pub/Sub — каналы для Django Channels (WebSocket)
- Временные данные (токены сброса пароля, OTP-коды)

## Структуры данных Redis

Redis — не просто key-value, он поддерживает несколько типов данных:

| Тип            | Команды                | Применение                     |
| -------------- | ---------------------- | ------------------------------ |
| **String**     | GET, SET, INCR, EXPIRE | Кэш, счётчики, токены          |
| **Hash**       | HGET, HSET, HGETALL    | Объекты (профиль пользователя) |
| **List**       | LPUSH, RPOP, LRANGE    | Очереди, лента событий         |
| **Set**        | SADD, SMEMBERS, SINTER | Уникальные значения, теги      |
| **Sorted Set** | ZADD, ZRANGE, ZRANK    | Рейтинги, лидерборды           |
| **TTL**        | EXPIRE, TTL            | Время жизни любого ключа       |
|                |                        |                                |


## Установка и подключение

```bash
pip install redis django-redis
```

```bash
# settings.py
CACHES = {
    'default': {
        'BACKEND': 'django_redis.cache.RedisCache',
        'LOCATION': 'redis://localhost:6379/0',   # /0 — номер БД (0-15)
        'OPTIONS': {
            'CLIENT_CLASS': 'django_redis.client.DefaultClient',
            'PASSWORD': 'yourpassword',            # если Redis с паролем
            'SOCKET_CONNECT_TIMEOUT': 5,
            'SOCKET_TIMEOUT': 5,
            'RETRY_ON_TIMEOUT': True,
        },
        'KEY_PREFIX': 'myapp',                    # префикс для всех ключей
        'TIMEOUT': 300,                           # TTL по умолчанию (секунды)
    }
}

# Сессии через Redis
SESSION_ENGINE = 'django.contrib.sessions.backends.cache'
SESSION_CACHE_ALIAS = 'default'
```

## Redis как кэш в Django

### Базовые операции

```python
from django.core.cache import cache

# Сохранить
cache.set('key', 'value')                    # TTL из настроек
cache.set('key', 'value', timeout=60)        # TTL 60 секунд
cache.set('key', 'value', timeout=None)      # без истечения

# Получить
value = cache.get('key')                     # None если нет
value = cache.get('key', default='fallback') # с дефолтом

# Удалить
cache.delete('key')
cache.delete_many(['key1', 'key2'])
cache.clear()                                # очистить всё (осторожно!)

# Проверить наличие
cache.has_key('key')                         # → True / False

# Атомарные счётчики
cache.set('visits', 0)
cache.incr('visits')       # +1
cache.incr('visits', 10)   # +10
cache.decr('visits')       # -1
```

### Кэширование queryset

```python
from django.core.cache import cache
from .models import Article

class ArticleViewSet(viewsets.ModelViewSet):

    def list(self, request):
        cache_key = 'articles:list:published'
        data = cache.get(cache_key)

        if data is None:
            articles = Article.objects.filter(
                is_published=True
            ).select_related('author')
            serializer = ArticleSerializer(articles, many=True)
            data = serializer.data
            cache.set(cache_key, data, timeout=300)  # кэш на 5 минут

        return Response(data)
```

### cache_page и cache_control (для DRF не всегда подходит)

```python
# Лучше кэшировать данные вручную как выше —
# cache_page не работает корректно с аутентификацией в DRF
```
### Паттерн cache-aside с инвалидацией

```python
# utils/cache.py
from django.core.cache import cache

def get_article(article_id):
    key = f'article:{article_id}'
    article = cache.get(key)

    if article is None:
        article = Article.objects.select_related('author').get(pk=article_id)
        cache.set(key, article, timeout=600)

    return article


def invalidate_article(article_id):
    cache.delete(f'article:{article_id}')
    cache.delete('articles:list:published')  # и список тоже


# signals.py — автоматическая инвалидация
@receiver(post_save, sender=Article)
@receiver(post_delete, sender=Article)
def invalidate_article_cache(sender, instance, **kwargs):
    invalidate_article(instance.pk)
```

## Прямая работа с Redis (без Django cache)

Иногда нужен прямой доступ — для Sorted Sets, Pub/Sub, атомарных операций:

```python
import redis

r = redis.Redis(host='localhost', port=6379, db=0, decode_responses=True)

# String
r.set('token:abc123', user_id, ex=3600)   # ex — TTL в секундах
user_id = r.get('token:abc123')
r.delete('token:abc123')

# Hash — как объект
r.hset('user:42', mapping={
    'name': 'John',
    'email': 'john@mail.com',
    'visits': 0
})
r.hget('user:42', 'name')       # → 'John'
r.hgetall('user:42')            # → {'name': 'John', ...}
r.hincrby('user:42', 'visits', 1)

# List — очередь
r.lpush('queue:emails', 'job1', 'job2')
r.rpop('queue:emails')           # забрать задачу
r.lrange('queue:emails', 0, -1)  # все задачи

# Set
r.sadd('online_users', 'user:1', 'user:2')
r.sismember('online_users', 'user:1')  # → True
r.smembers('online_users')             # → {'user:1', 'user:2'}
r.srem('online_users', 'user:1')

# Sorted Set — рейтинг
r.zadd('article:ratings', {'article:1': 4.8, 'article:2': 3.5})
r.zrange('article:ratings', 0, -1, withscores=True)  # по возрастанию
r.zrevrange('article:ratings', 0, 9)                  # топ-10
r.zincrby('article:ratings', 0.1, 'article:1')        # +0.1 к рейтингу
```