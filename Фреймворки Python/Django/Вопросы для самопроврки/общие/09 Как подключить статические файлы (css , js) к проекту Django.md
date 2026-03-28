
1️⃣ В `settings.py` проверить:

```python
STATIC_URL = 'static/'
```

2️⃣ В приложении создать папку:

```
app_name/
    static/
        app_name/
            style.css
            script.js
```

3️⃣ В шаблоне подключить:

```html
{% load static %}
<link rel="stylesheet" href="{% static 'app_name/style.css' %}">
<script src="{% static 'app_name/script.js' %}"></script>
```

Кратко для собеседования:  
**Создаём папку static, подключаем через `{% load static %}` и используем `{% static %}` в шаблоне.**