
- Какая архитектура у Django?
    
    > Архитектура Django является MVC-подобной, но имеет некоторые особенности, из-за которых ее иногда называют MTV (Model-Template-View). Вот основные компоненты архитектуры Django:
    
    - **Модели (Models)**:
    - **Представления (Views)**:
    - **Шаблоны (Templates)**:
    - **Маршрутизация (URL Dispatcher)**:
    - **ORM (Object-Relational Mapping)**:
    - **Формы (Forms)**:
    - **Административная панель (Admin)**:


- Использовали ли сигналы?
    
    > Django Signals - это механизм, который позволяет отправлять сигналы при наступлении определенных событий в вашем приложении Django.
    
    Концепции Django Signals:
    
    1. **Создание сигнала**: Для создания сигнала в Django вы можете использовать `django.dispatch.Signal`. Обычно это делается в файле `signals.py` вашего приложения.
        
        ```python
        from django.dispatch import Signal
        
        # Определение сигнала
        my_signal = Signal()
        ```
        
    1. **Подписка на сигналы**: После создания сигнала вы можете подписаться на него с помощью декоратора `receiver` или метода `connect`. Обычно это делается в файле 

        ```python
        from django.dispatch import receiver
        from myapp.signals import my_signal
        
        # Подписка на сигнал
        @receiver(my_signal)
        def my_signal_handler(sender, **kwargs):
            # Обработка сигнала
            pass
        
        ```
        
    2. **Отправка сигнала**: Чтобы отправить сигнал, вы вызываете метод `send()` для объекта сигнала, передавая отправителя и необязательные аргументы.
        
        ```python
        from myapp.signals import my_signal
        
        # Отправка сигнала
        my_signal.send(sender=self, arg1=value1, arg2=value2)
        
        ```


- Какое наследование моделей в Django?
    
    1. **Абстрактное наследование (Abstract inheritance)**: При использовании абстрактного наследования базовый класс модели не создает отдельной таблицы в базе данных. Вместо этого, его поля просто копируются в таблицу каждой дочерней модели. Дочерние модели могут добавлять дополнительные поля или переопределять существующие.
        
        ```python
        from django.db import models
        
        class BaseModel(models.Model):
            name = models.CharField(max_length=100)
            created_at = models.DateTimeField(auto_now_add=True)
        
            class Meta:
                abstract = True
        
        class ChildModel(BaseModel):
            description = models.TextField()
        
        ```
        
        При использовании абстрактного наследования поля `name` и `created_at` будут скопированы в таблицу `ChildModel`.
        
    2. **Множественное наследование (Multi-table inheritance)**: При использовании множественного наследования каждая модель создает отдельную таблицу в базе данных. Поля из родительской модели также наследуются в дочерних моделях, но они хранятся в отдельной таблице. Django создает связь "один к одному" между таблицами, чтобы связать данные родительской и дочерней моделей.
        
        ```python
        from django.db import models
        
        class ParentModel(models.Model):
            name = models.CharField(max_length=100)
            created_at = models.DateTimeField(auto_now_add=True)
        
        class ChildModel(ParentModel):
            description = models.TextField()
        
        ```
        
        В этом случае Django создаст две таблицы в базе данных: одну для `ParentModel` и другую для `ChildModel`, и будет устанавливать связь между ними через поле с именем `id`.



Работал ли с DRF, какие в нем видишь проблемы?


Django REST Framework — это библиотека для Django, которая упрощает создание API.  
Она предоставляет инструменты для сериализации данных, построения CRUD-эндпоинтов, аутентификации, пагинации и т.д.


# 🎯 **Зачем нужен DRF?**

Он помогает:

- быстро создавать REST API,
    
- управлять сериализацией/десериализацией данных,
    
- работать с правами доступа,
    
- структурировать проект по понятным паттернам (ViewSet, Router, Serializers),
    
- экономить время на типичных задачах CRUD.



# 🧩 **Основные компоненты DRF**

Разработчики любят, когда ты знаешь это чётко.

### **1. Serializers**

Преобразуют Django-модели ↔ JSON.  
Есть:

- `Serializer` — ручное управление полями,
    
- `ModelSerializer` — автоматическое создание полей по модели.
    

### **2. Views / ViewSets**

- `APIView` — базовый контроль,
    
- `GenericAPIView + mixins` — быстрый CRUD,
    
- `ModelViewSet` — полный CRUD за тебя.
    

### **3. Routers**

Автоматически создают маршруты для ViewSet.

### **4. Permissions**

Определяют, кто и что может делать (`IsAuthenticated`, `IsAdminUser`, кастомные).

### **5. Authentication**

Token, JWT, Session, OAuth2 — DRF легко расширяется.

### **6. Pagination**

PageNumber, LimitOffset, Cursor.

### **7. Throttling**

Ограничение скорости запросов.


### **Проблемы и минусы DRF:**

### **1. Сложность “магии” ViewSet + Router**

Когда проект растёт, `ModelViewSet` становится слишком “магическим”:

- неочевидные маршруты,
- трудно поддерживать кастомные действия,
- легко превратить API в лапшу.


### **2. Производительность**

DRF сам по себе не быстрый:
- `ModelSerializer` может быть тяжёлым,
- вложенные сериализаторы → N+1,
- лишняя сериализация в `to_representation`.

Опытный разработчик:

- использует `select_related/prefetch_related`,
- оптимизирует сериализаторы,
- иногда пишет “плоский” Serializer без лишних вложений.



Как относишься к async Django?

С версии Django 3.1 фреймворк начал поддерживать асинхронный код:
- асинхронные views,
    
- асинхронные middlewares,
    
- асинхронный ASGI сервер,
    
- websockets через Channels.
    

Но важно понимать:  
👉 **Django остаётся синхронным фреймворком в своей основе (ORM, модели, админка, сигналы — всё sync).**


# 🧩 Где async Django действительно полезна?

### **1. WebSockets / real-time приложения**

Chat, лайвы, уведомления, отслеживание прогресса.


# ❌ Где async Django не работает как ожидается?

### **1. Django ORM — синхронный**

До сих пор нет нативного async ORM.

Любой доступ к базе вынуждает:

- либо блокировать event loop,
- либо использовать `sync_to_async()` → и это тормозит.

Это главный стоп-фактор.