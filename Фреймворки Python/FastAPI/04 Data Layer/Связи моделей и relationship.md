
## 🔗 Основные типы связей

1. **One-to-Many (один ко многим)** Пример: один пользователь → много постов.

2. **Many-to-Many (многие ко многим)** Пример: студенты ↔ курсы (через промежуточную таблицу).

3. **One-to-One (один к одному)** Редко используется, но тоже возможен (например, профиль ↔ пользователь).

## 🏗️ 1. One-to-Many

```python
from sqlalchemy import ForeignKey
from sqlalchemy.orm import relationship, Mapped, mapped_column

class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    username: Mapped[str] = mapped_column(String(50), unique=True)

    # связь: один пользователь имеет много постов
    posts: Mapped[list["Post"]] = relationship("Post", back_populates="author")


class Post(Base):
    __tablename__ = "posts"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(100))
    content: Mapped[str] = mapped_column(String(500))

    # внешний ключ на User
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id"))

    # обратная связь
    author: Mapped["User"] = relationship("User", back_populates="posts")

```


## 🏗️ 2. Many-to-Many

Для этого нужна промежуточная таблица:

```python
from sqlalchemy import Table, Column

# промежуточная таблица
user_course = Table(
    "user_course",
    Base.metadata,
    Column("user_id", ForeignKey("users.id"), primary_key=True),
    Column("course_id", ForeignKey("courses.id"), primary_key=True),
)

class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    username: Mapped[str] = mapped_column(String(50), unique=True)

    courses: Mapped[list["Course"]] = relationship(
        "Course",
        secondary=user_course,
        back_populates="students"
    )


class Course(Base):
    __tablename__ = "courses"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(100))

    students: Mapped[list["User"]] = relationship(
        "User",
        secondary=user_course,
        back_populates="courses"
    )

```

👉 Здесь `secondary=user_course` указывает на промежуточную таблицу.



## 🏗️ 3. One-to-One

Фактически это **One-to-Many с ограничением unique**:
```python
class Profile(Base):
    __tablename__ = "profiles"

    id: Mapped[int] = mapped_column(primary_key=True)
    bio: Mapped[str] = mapped_column(String(200))

    user_id: Mapped[int] = mapped_column(ForeignKey("users.id"), unique=True)
    user: Mapped["User"] = relationship("User", back_populates="profile")


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    username: Mapped[str] = mapped_column(String(50), unique=True)

    profile: Mapped["Profile"] = relationship("Profile", back_populates="user", uselist=False)
```
👉 `uselist=False` делает связь один-к-одному.


## 🔄 Что такое `back_populates`

- `relationship()` в SQLAlchemy связывает модели на уровне Python.
- Но чтобы связь была **двусторонней**, нужно указать, какая сторона отвечает за обратную связь.
- Для этого используется параметр `back_populates`.

```python
class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    username: Mapped[str] = mapped_column(String(50))

    posts: Mapped[list["Post"]] = relationship("Post", back_populates="author")


class Post(Base):
    __tablename__ = "posts"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(100))
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id"))

    author: Mapped["User"] = relationship("User", back_populates="posts")

```

## 📦 Что означает `Mapped[list["Post"]]`

- `Mapped[...]` → аннотация, что это ORM‑поле.
- `list["Post"]` → тип данных в Python: список объектов класса `Post`.


**Важные моменты, которые стоит запомнить:**

1. **One-to-Many**: Foreign Key всегда на стороне "Many" (у Post есть user_id)
2. **Many-to-Many**: Foreign Keys в промежуточной таблице (user_course)
3. **One-to-One**: Foreign Key + `unique=True` + `uselist=False` в relationship




# параметры relationship

## ⚡ `lazy` — когда загружать связанные данные

`lazy` управляет стратегией загрузки связей:

- `lazy="select"` **(по умолчанию)** Связанные объекты загружаются при первом обращении к атрибуту.

```python
class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(50))

    # связь с Post
    posts: Mapped[list["Post"]] = relationship(
        "Post",
        back_populates="author",
        lazy="select"   # можно менять на joined, subquery, selectin, raise
    )
```

`lazy="joined"` Делает `JOIN` сразу при запросе основного объекта.

## ⚡ Режимы `lazy`

### 1. `lazy="select"` (по умолчанию)

```python
session = Session(engine)
user = session.get(User, 1)   # SELECT * FROM users WHERE id=1
print(user.posts)             # отдельный SELECT для постов

```
👉 Делает **отдельный запрос при обращении** к `user.posts`.


### 2. `lazy="joined"`

```python
user = session.query(User).filter_by(id=1).first()
print(user.posts)
```

👉 Делает **JOIN сразу**:

```sql
SELECT users.*, posts.* 
FROM users LEFT JOIN posts ON users.id = posts.user_id
WHERE users.id = 1;
```

### 3. `lazy="subquery"`

```python
users = session.query(User).all()
for u in users:
    print(u.posts)
```

👉 Загружает пользователей, потом делает **подзапрос для постов**:

```sql
SELECT posts.* 
FROM posts 
WHERE posts.user_id IN (SELECT users.id FROM users);
```

### 4. `lazy="selectin"`

```python
users = session.query(User).all()
for u in users:
    print(u.posts)

```


### 4. `lazy="selectin"`

```python
users = session.query(User).all()
for u in users:
    print(u.posts)
```

👉 Делает два запроса:

1. `SELECT * FROM users;`
2. `SELECT * FROM posts WHERE posts.user_id IN (...);`

⚡ Очень эффективно для "много объектов + их связи".

### 5. `lazy="raise"`

```python
user = session.get(User, 1)
print(user.posts)   # ❌ вызовет ошибку
```
👉 Запрещает ленивую загрузку. Нужно явно использовать `joinedload` или `selectinload`:

```python
from sqlalchemy.orm import joinedload
user = session.query(User).options(joinedload(User.posts)).first()
```

## 📋 Итог

- `select` → отдельный запрос при обращении (по умолчанию).
- `joined` → сразу JOIN.
- `subquery` → подзапрос для коллекций.
- `selectin` → два запроса (основной + IN).
- `raise` → запрет ленивой загрузки (строгий контроль).


## 📋 Итог: режимы `lazy`

| Режим                     | Как работает                                                           | SQL‑пример                                                                       | Плюсы                                            | Минусы                                           |
| ------------------------- | ---------------------------------------------------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------ | ------------------------------------------------ |
| **select** (по умолчанию) | Делает отдельный `SELECT` при первом обращении к связи                 | `SELECT * FROM posts WHERE user_id = ?`                                          | Простота, гибкость                               | Много мелких запросов при обходе коллекций       |
| **joined**                | Делает `JOIN` сразу при загрузке родителя                              | `SELECT users.*, posts.* FROM users LEFT JOIN posts ON users.id = posts.user_id` | Всё в одном запросе, удобно для маленьких связей | Может тянуть лишние данные, дублирование строк   |
| **subquery**              | Загружает коллекции через подзапрос                                    | `SELECT posts.* FROM posts WHERE posts.user_id IN (SELECT users.id FROM users)`  | Хорошо для коллекций, меньше дублирования        | Подзапросы могут быть тяжёлыми на больших данных |
| **selectin**              | Делает два запроса: один для родителей, второй с `IN (...)` для детей  | `SELECT * FROM users;` + `SELECT * FROM posts WHERE user_id IN (...)`            | Очень эффективно для "много объектов + их связи" | Два запроса, но обычно быстрее чем `select`      |
| **raise**                 | Запрещает ленивую загрузку, требует явного `joinedload`/`selectinload` | Ошибка при обращении без `options(...)`                                          | Полный контроль над запросами                    | Нужно всегда явно указывать стратегию            |