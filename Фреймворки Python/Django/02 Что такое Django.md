
## Что такое Django

Django — **web-фреймворк на Python** с архитектурой MTV (Model-Template-View). Предоставляет готовые решения для типичных задач веб-разработки: ORM, маршрутизация, аутентификация, админ-панель, миграции.

> [!NOTE] Зачем нужен фреймворк?  
> Вместо написания HTTP-парсера, ORM и системы шаблонов с нуля — берёшь готовую, проверенную основу и фокусируешься на бизнес-логике.

**Батарейки в комплекте (batteries included):**

- ORM для работы с БД (PostgreSQL, MySQL, SQLite...)
- Система миграций
- Встроенная админка
- Система аутентификации и авторизации
- Шаблонизатор
- Формы и валидация


## Проект vs Приложение

Важное разграничение, которое часто путают в начале:

![[Pasted image 20260220024120.png]]

[!TIP] Принцип проектирования приложений  
Каждое приложение должно решать **одну задачу** и быть потенциально переиспользуемым. Если приложение сложно описать одним словом — возможно, стоит его разделить.


---

## Жизненный цикл запроса

```
Browser → HTTP Request
           │
           ▼
        WSGI/ASGI
           │
           ▼
      Middleware (цепочка)
           │
           ▼
       URL Router (urls.py)
           │
           ▼
         View
        /     \
    Model    Template
  (data)    (render)
       \     /
        ▼   ▼
      HTTP Response
           │
           ▼
        Browser
```


**По шагам:**

1. Браузер отправляет HTTP-запрос
2. WSGI-сервер (gunicorn, uvicorn) передаёт запрос в Django
3. Запрос проходит через **Middleware** (логирование, сессии, CSRF...)
4. **URL Router** матчит путь с нужным view через `urls.py`
5. **View** — точка входа: принимает `request`, возвращает `response`
6. При необходимости view обращается к **Model** (ORM → БД)
7. Данные рендерятся через **Template** → HTML
8. HTTP-ответ уходит обратно клиенту


[!INFO] Middleware  
Это цепочка обработчиков, которые оборачивают каждый запрос/ответ. Работают по принципу луковицы — каждый слой может что-то сделать до и после обработки запроса во view.


## Структура проекта

```
myshop/
├── manage.py               # CLI: runserver, migrate, shell...
├── myshop/                 # Конфиг проекта
│   ├── settings.py         # Всё: БД, apps, middleware, static...
│   ├── urls.py             # Корневой роутер
│   ├── wsgi.py             # WSGI точка входа (синхронный)
│   └── asgi.py             # ASGI точка входа (async/WebSocket)
│
├── catalog/                # Приложение: каталог товаров
│   ├── migrations/         # Версионирование схемы БД
│   ├── admin.py            # Регистрация моделей в админке
│   ├── apps.py             # Конфиг приложения
│   ├── models.py           # ORM-модели (структура данных)
│   ├── views.py            # Обработчики запросов
│   ├── urls.py             # Роутер приложения
│   ├── serializers.py      # (DRF) Сериализация данных
│   └── templates/
│       └── catalog/
│           └── product_list.html
│
└── requirements.txt
```

### Ключевые файлы

**`settings.py`** — центр конфигурации. Здесь живут:

- `INSTALLED_APPS` — подключённые приложения
- `DATABASES` — настройки БД
- `MIDDLEWARE` — список middleware
- `DEBUG`, `SECRET_KEY`, `ALLOWED_HOSTS`

**`urls.py`** — маршрутизация. Корневой `urls.py` подключает роутеры приложений через `include()`:

```python
urlpatterns = [ 
    path('catalog/', include('catalog.urls')), 
    path('admin/', admin.site.urls), 
    ]
```

**`migrations/`** — автогенерируемые файлы изменений схемы БД. Коммитятся в репозиторий, применяются через `manage.py migrate`.

## Что стоит знать дальше

```
Django basics
    │
    ├── ORM углублённо          ← QuerySet, select_related, prefetch_related
    ├── Class-Based Views       ← Generic views, Mixins
    ├── DRF                     ← REST API, Serializers, ViewSets
    ├── Celery + Redis          ← Асинхронные задачи
    ├── Кэширование             ← Redis/Memcached
    └── Архитектура             ← [[Django_Architecture]] ← уже есть
```

