
## 🔹 Что такое динамическая страница?

**Динамическая страница** — это страница, содержимое которой формируется на сервере при каждом запросе пользователя.

В отличие от статической HTML-страницы, её контент:

- зависит от данных в базе
- может зависеть от пользователя
- может зависеть от URL
- может зависеть от времени или состояния системы

## 🔹 Как Django создаёт динамическую страницу

Django работает по архитектуре **MTV (Model–Template–View)**.

Процесс:

```
Пользователь → URL → View → Model (БД) → Template → HTML → Пользователь
```

### 1️⃣ URL

Связывает путь с view.

```python
# urls.py
path("articles/", views.article_list)
```

### 2️⃣ View (логика страницы)

- получает HTTP-запрос
- получает данные из модели
- передаёт данные в шаблон
- возвращает HTML-ответ

```python
# views.py
from django.shortcuts import render
from .models import Article

def article_list(request):
    articles = Article.objects.all()
    return render(request, "articles/list.html", {"articles": articles})
```

### 3️⃣ Model (данные)

```python
# models.py
from django.db import models

class Article(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
```

### 4️⃣ Template (HTML с логикой)

```python
<!-- templates/articles/list.html -->
<h1>Статьи</h1>

{% for article in articles %}
    <h2>{{ article.title }}</h2>
    <p>{{ article.content }}</p>
{% endfor %}
```

Шаблон получает данные через **context** и рендерится в HTML.


# 🔹 Основные способы сделать страницу динамической

## 1️⃣ Через данные из базы данных

Самый частый способ.

```python
Article.objects.filter(is_published=True)
```

Контент меняется при изменении записей в БД.

## 2️⃣ Через параметры URL

### Пример динамического ID:

```python
# urls.py
path("articles/<int:id>/", views.article_detail)
```

```python
# views.py
def article_detail(request, id):
    article = Article.objects.get(id=id)
    return render(request, "articles/detail.html", {"article": article})
```
Теперь каждая страница статьи — динамическая.


## 3️⃣ Через GET-параметры

Пример фильтрации:

```
/articles/?category=python
```
```python
def article_list(request):
    category = request.GET.get("category")
    articles = Article.objects.filter(category=category)
    return render(request, "articles/list.html", {"articles": articles})
```

## 4️⃣ Через POST-запросы (формы)

Страница изменяется после отправки формы.

```python
def create_article(request):
    if request.method == "POST":
        title = request.POST.get("title")
        Article.objects.create(title=title)
```

## 5️⃣ Через авторизацию пользователя

```python
def profile(request):
    user = request.user
    return render(request, "profile.html", {"user": user})
```
Контент разный для каждого пользователя.


# 🔹 Class-Based Views (CBV)

Django предоставляет готовые классы для динамических страниц.

## ListView

```python
from django.views.generic import ListView
from .models import Article

class ArticleListView(ListView):
    model = Article
    template_name = "articles/list.html"
```

## DetailView

```python
from django.views.generic import DetailView

class ArticleDetailView(DetailView):
    model = Article
```

CBV автоматически:
- получает объект
- передаёт его в шаблон
- рендерит страницу

# 🔹 Контекст (Context)

Контекст — это словарь данных, передаваемых в шаблон.

```python
return render(request, "template.html", {
    "name": "Vlad",
    "age": 20
})
```

В шаблоне:

```html
{{ name }}
{{ age }}
```


# 🔹 Динамика через AJAX (без перезагрузки страницы)

Можно обновлять часть страницы через JavaScript + fetch API.

Django возвращает JSON:

```python
from django.http import JsonResponse

def api_articles(request):
    data = list(Article.objects.values())
    return JsonResponse(data, safe=False)
```

Это уже SPA-подход.

# 🔹 Кэширование динамических страниц

Если страница часто запрашивается — можно кэшировать:

```python
from django.views.decorators.cache import cache_page

@cache_page(60 * 5)
def article_list(request):
```
Кэш уменьшает нагрузку на БД.


# 🔹 Когда страница считается динамической?

Страница динамическая если:

- Использует данные из БД
- Зависит от пользователя
- Имеет параметры URL
- Обрабатывает формы
- Обновляется через API

# 🔹 Разница: Статическая vs Динамическая

| Статическая        | Динамическая          |
| ------------------ | --------------------- |
| Готовый HTML       | Генерируется сервером |
| Не зависит от БД   | Зависит от данных     |
| Одинакова для всех | Может отличаться      |

Динамическая страница в Django — это:

> HTTP-запрос → Python-код → SQL → Python-объекты → HTML-шаблон → Ответ



# 📌 Зачем нужны динамические страницы в Django?

## 🔹 Главная идея

Динамические страницы нужны, когда:

> 📊 Контент зависит от данных, пользователя или состояния системы.

Если страница всегда одинаковая — динамика не нужна.  
Если она должна меняться — нужна.


# 🔥 Основные сценарии применения

---

## 1️⃣ Когда данные хранятся в базе

### 📍 Пример:

- блог
- интернет-магазин
- список заказов
- CRM
- комментарии

Без динамики ты бы:

- вручную редактировал HTML при каждом изменении
- пересобирал сайт

С динамикой:

- добавил запись в БД → страница сама обновилась

👉 Применение:  
Админ добавил товар → он сразу появился на сайте.