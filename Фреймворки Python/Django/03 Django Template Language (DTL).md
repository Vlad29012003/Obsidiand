
## Философия DTL

Django Templates — это **не Python в HTML**. Шаблонизатор намеренно ограничен: только отображение данных, никакой бизнес-логики.

> [!NOTE] Почему нельзя писать произвольный Python?  
> Логика должна жить во view / service слое. Шаблон — только представление. Это принципиальное архитектурное решение Django.


## Синтаксис — быстрая шпаргалка

| Конструкция    | Синтаксис            | Назначение               |
| -------------- | -------------------- | ------------------------ |
| Переменная     | `{{ variable }}`     | Вывод значения           |
| Атрибут / ключ | `{{ object.field }}` | Доступ через точку       |
| Фильтр         | `{{ var\|filter }}`  | Преобразование значения  |
| Тег            | `{% tag %}`          | Логика, циклы, блоки     |
| Комментарий    | `{# текст #}`        | Однострочный комментарий |

---

## Переменные

```django
{{ user.username }}       {# атрибут объекта #}
{{ request.user.email }}  {# цепочка атрибутов #}
{{ items.0 }}             {# доступ по индексу #}
```

**Порядок разрешения точки** — Django пробует по очереди:

1. Поиск по словарю `obj["key"]`
2. Атрибут объекта `obj.key`
3. Вызов метода `obj.key()`
4. Числовой индекс `obj[0]`

> [!WARNING] Ловушка с defaultdict  
> Из-за того что поиск по словарю идёт первым, `defaultdict` вернёт дефолтное значение вместо вызова `.items()`. Конвертируй в обычный dict перед передачей в шаблон.

Несуществующая переменная → пустая строка `''` (не ошибка).
## Фильтры

```django
{{ name|lower }}                    {# нижний регистр #}
{{ text|escape|linebreaks }}        {# цепочка фильтров #}
{{ bio|truncatewords:30 }}          {# фильтр с аргументом #}
{{ list|join:", " }}                {# аргумент со строкой в кавычках #}
```


### Часто используемые фильтры

| Фильтр            | Пример                         | Результат               |
| ----------------- | ------------------------------ | ----------------------- |
| `default`         | `{{ val\|default:"n/a" }}`     | Значение или fallback   |
| `length`          | `{{ list\|length }}`           | Длина строки / списка   |
| `lower` / `upper` | `{{ name\|upper }}`            | Регистр                 |
| `truncatewords`   | `{{ text\|truncatewords:20 }}` | Обрезка по словам       |
| `safe`            | `{{ html\|safe }}`             | Отключить экранирование |
| `filesizeformat`  | `{{ size\|filesizeformat }}`   | `117.7 MB`              |
| `date`            | `{{ date\|date:"d.m.Y" }}`     | Форматирование даты     |

## Теги

### `for`

```django
{% for item in items %}
    {{ item.name }}
{% empty %}
    Список пуст
{% endfor %}
```

Доступные переменные внутри цикла: `forloop.counter`, `forloop.first`, `forloop.last`, `forloop.parentloop`.

### `if`

```django
{% if user.is_authenticated %}
    Hello, {{ user.username }}
{% elif user.is_staff %}
    Admin panel
{% else %}
    Please login
{% endif %}
```

Поддерживает операторы: `==`, `!=`, `<`, `>`, `in`, `not in`, `is`, `is not`, `and`, `or`, `not`.

### `include`

```django
{% include "components/navbar.html" %}
{% include "card.html" with item=product %}
```

### `url`

```django
<a href="{% url 'catalog:product-detail' pk=product.pk %}">Link</a>
```

### `load`

```django
{% load humanize %}
{{ 45000|intcomma }}  {# → 45,000 #}

{% load humanize i18n %}  {# несколько библиотек #}
```

## Наследование шаблонов ⭐

Самый важный паттерн в DTL. Строится на трёх тегах: `extends`, `block`, `block.super`.

### Трёхуровневая иерархия (best practice)

```
base.html                    ← общий скелет сайта
└── base_section.html        ← скелет раздела (стили, меню)
    └── page.html            ← конкретная страница
```
### Пример

```django
{# base.html #}
<!DOCTYPE html>
<html>
<head>
    <title>{% block title %}Site{% endblock %}</title>
</head>
<body>
    {% block content %}{% endblock %}
</body>
</html>
```

```django
{# page.html #}
{% extends "base.html" %}

{% block title %}My Page{% endblock %}

{% block content %}
    <h1>Hello</h1>
{% endblock %}
```

### `block.super` — расширить, а не перезаписать

```django
{% block scripts %}
    {{ block.super }}          {# содержимое родительского блока #}
    <script src="page.js"></script>
{% endblock %}
```

> [!TIP] Правила наследования
> 
> - `{% extends %}` должен быть **первым тегом** в файле
> - Чем больше `{% block %}` в базовом шаблоне — тем гибче система
> - Именуй закрывающие теги для читаемости: `{% endblock content %}`
> - Нельзя два блока с одинаковым именем в одном шаблоне

---

## Безопасность: автоэкранирование

Django **автоматически экранирует** HTML-символы в переменных — защита от XSS по умолчанию.

|Символ|Экранируется в|
|---|---|
|`<`|`&lt;`|
|`>`|`&gt;`|
|`"`|`&quot;`|
|`'`|`&#x27;`|
|`&`|`&amp;`|

### Когда нужно отключить

```django
{# Одна переменная — если данные доверенные (напр. из своей БД) #}
{{ content|safe }}

{# Блок шаблона #}
{% autoescape off %}
    {{ raw_html }}
{% endautoescape %}
```

> [!DANGER] Никогда не применяй `|safe` к пользовательским данным  
> `|safe` только для контента, который ты сам контролируешь (сохранённый HTML из CMS и т.д.). Пользовательский ввод всегда должен экранироваться.

---

## Вызов методов из шаблона

Методы без аргументов доступны напрямую:

```django
{{ task.comment_set.all.count }}

{# Кастомный метод модели #}
{{ product.get_absolute_url }}
{{ order.get_status_display }}
```

> [!NOTE] Ограничение  
> Методы с аргументами из шаблона вызвать **нельзя**. Вычисляй данные во view и передавай готовые значения через контекст.

---

## Что НЕ стоит делать в шаблонах

```django
{# ❌ Бизнес-логика #}
{% if order.total > 1000 and user.is_premium and not order.is_archived %}

{# ❌ Сложные вычисления — выноси во view или template tag #}
{{ queryset|length }}  {# лучше передать count из view #}

{# ❌ Прямой SQL или ORM-запросы — только через контекст из view #}
```

---

## Кастомные теги и фильтры

Если логика слишком сложна для встроенных фильтров — создавай **template tags**:

```
myapp/
└── templatetags/
    ├── __init__.py
    └── my_filters.py
```


```python
# my_filters.py
from django import template
register = template.Library()

@register.filter
def multiply(value, arg):
    return value * arg
```

```django
{% load my_filters %}
{{ price|multiply:1.2 }}
```


