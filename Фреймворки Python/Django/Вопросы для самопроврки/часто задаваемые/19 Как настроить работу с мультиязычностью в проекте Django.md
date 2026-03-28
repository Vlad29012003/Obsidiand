
📌 Django уже имеет встроенную систему локализации (i18n).

## ⭐ 1. Включить поддержку языков в `settings.py`

```python
USE_I18N = True

LANGUAGE_CODE = 'en-us'

LANGUAGES = [
    ('en', 'English'),
    ('ru', 'Russian'),
]
```

## ⭐ 2. Добавить middleware

В `MIDDLEWARE`:

```python
'django.middleware.locale.LocaleMiddleware',
```

⚠️ Он должен идти после `SessionMiddleware`.

## ⭐ 3. Пометить текст для перевода

В Python-коде:

```python
from django.utils.translation import gettext as _

text = _("Hello")
```

В шаблонах:

```HTML
{% load i18n %}
{% trans "Hello" %}
```

## ⭐ 4. Создать файлы перевода

```bash
django-admin makemessages -l ru
django-admin compilemessages
```

## ⭐ 5. Переключение языка

Django автоматически переключает язык:

- По URL
- По настройкам пользователя
- По браузеру