
📌 Django поддерживает работу сразу с несколькими БД через настройку **DATABASES** и **database routers**.

## ⭐ 1. Настроить базы данных в `settings.py`

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": "main_db",
        "USER": "user",
        "PASSWORD": "password",
        "HOST": "localhost",
        "PORT": "5432",
    },
    "analytics": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": "analytics_db",
        "USER": "user",
        "PASSWORD": "password",
        "HOST": "localhost",
        "PORT": "5432",
    },
}
```

👉 `default` — основная база.

## ⭐ 2. Создать Database Router (если нужно разделять модели)

Создать файл:

```python
app_name/db_routers.py
```

Пример router:

```python
class MyRouter:
    def db_for_read(self, model, **hints):
        if model._meta.app_label == "analytics":
            return "analytics"
        return "default"

    def db_for_write(self, model, **hints):
        return "default"
```

Добавить в `settings.py`:

```python
DATABASE_ROUTERS = ["app_name.db_routers.MyRouter"]
```

## 👉 Коротко для собеседования:

**Несколько баз данных в Django настраиваются через DATABASES + database routers, а доступ к БД можно управлять через `.using()`.** 🚀