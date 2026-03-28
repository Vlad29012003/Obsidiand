
📌 Кэширование используется для **ускорения работы сайта** за счёт хранения часто используемых данных.

---

## ⭐ 1. Настроить backend кэша в `settings.py`

Пример (локальный memory cache):

```python
CACHES = {
    "default": {
        "BACKEND": "django.core.cache.backends.locmem.LocMemCache",
        "LOCATION": "unique-snowflake",
    }
}
```

👉 Часто используют:

- Redis (для продакшена)
- Memcached

## ⭐ 2. Использовать кэш в View

### ✔ Через декоратор:

```python
from django.views.decorators.cache import cache_page

@cache_page(60 * 15)  # 15 минут
def my_view(request):
    return render(request, "index.html")
```

✔ Через низкоуровневый API:

```python
from django.core.cache import cache

cache.set("key", "value", 60)
value = cache.get("key")
```

## ⭐ 3. Кэширование шаблонов

В `settings.py`:

```python
TEMPLATES = [
    {
        'OPTIONS': {
            'builtins': [
                'django.templatetags.cache'
            ]
        }
    }
]
```

В шаблоне:

```html
{% load cache %}
{% cache 500 sidebar %}
    Sidebar content
{% endcache %}
```

## 👉 Коротко для собеседования:

**Кэширование в Django настраивается через CACHES backend → cache API → декораторы или шаблонный cache.** 🚀