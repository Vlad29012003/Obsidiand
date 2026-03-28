
**ViewSet** — это класс во фреймворке Django REST Framework, который объединяет **логику нескольких CRUD-операций** в одном классе.

👉 Вместо отдельных `APIView` для:

- list
- retrieve
- create
- update
- delete

мы пишем **один ViewSet**, а маршруты автоматически создаёт `Router`

## 📌 Основная идея

Обычный DRF:

- `PostListAPIView`
- `PostDetailAPIView`

С ViewSet:
- `PostViewSet`

## ⭐ Базовые виды ViewSet

### 1️⃣ `ViewSet`

Базовый класс — методы нужно писать вручную.

### 2️⃣ `GenericViewSet`

Добавляет поддержку queryset + serializer.

### 3️⃣ `ModelViewSet`

Самый популярный — уже содержит все CRUD операции.


## ⭐ Какие методы поддерживает `ModelViewSet`

`ModelViewSet` включает:

| HTTP   | Метод класса       | Назначение           |
| ------ | ------------------ | -------------------- |
| GET    | `list()`           | список объектов      |
| GET    | `retrieve()`       | один объект          |
| POST   | `create()`         | создание             |
| PUT    | `update()`         | полное обновление    |
| PATCH  | `partial_update()` | частичное обновление |
| DELETE | `destroy()`        | удаление             |

## 🎯 Коротко для собеседования

> ViewSet — это класс в DRF, который объединяет CRUD-логику в одном месте и автоматически связывается с URL через Router.  
> ModelViewSet поддерживает list, retrieve, create, update, partial_update и destroy.
> 