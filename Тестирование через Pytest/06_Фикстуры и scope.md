# 06 — Фикстуры и scope

> Теги: #pytest #fixtures #scope  
> Связи: [[07_Conftest]] | [[08_Моки и заглушки]] | [[09_Monkeypatch]]

---

## Что это и зачем

Фикстура — функция, которая **подготавливает данные или окружение** для теста. Вместо дублирования setup/teardown в каждом тесте — один раз описываешь фикстуру и передаёшь её как аргумент.

---

## Базовый синтаксис

```python
import pytest

@pytest.fixture
def user():
    return {"name": "Alice", "role": "admin"}

def test_user_is_admin(user):
    assert user["role"] == "admin"

def test_user_has_name(user):
    assert user["name"] == "Alice"
```

---

## Setup и Teardown через yield

```python
@pytest.fixture
def db_connection():
    # Setup — выполняется ДО теста
    conn = create_connection("test_db")
    conn.begin_transaction()

    yield conn  # ← здесь выполняется тест

    # Teardown — выполняется ПОСЛЕ теста (даже если тест упал)
    conn.rollback()
    conn.close()

def test_insert_user(db_connection):
    db_connection.execute("INSERT INTO users ...")
    assert db_connection.query("SELECT COUNT(*) FROM users") == 1
```

---

## Scope — область видимости

| Scope      | Фикстура создаётся          | Пересоздаётся |
| ---------- | --------------------------- | ------------- |
| `function` | для каждого теста (default) | каждый тест   |
| `class`    | для класса тестов           | каждый класс  |
| `module`   | для файла                   | каждый файл   |
| `session`  | один раз за весь запуск     | никогда       |

```python
@pytest.fixture(scope="function")   # default
def fresh_user():
    return User()

@pytest.fixture(scope="module")
def db_schema():
    # Создаётся один раз для всего файла
    db = setup_test_database()
    yield db
    db.drop_all_tables()

@pytest.fixture(scope="session")
def app_client():
    # Один раз на весь pytest-запуск
    app = create_app(testing=True)
    return app.test_client()
```

---

## Вложенные фикстуры

```python
@pytest.fixture(scope="session")
def database():
    db = Database(":memory:")
    db.create_tables()
    yield db
    db.close()

@pytest.fixture
def db_session(database):
    # Зависит от database (session scope)
    session = database.create_session()
    yield session
    session.rollback()

@pytest.fixture
def user(db_session):
    # Зависит от db_session
    u = User(name="Alice")
    db_session.add(u)
    db_session.flush()
    return u

def test_user_in_db(user, db_session):
    assert db_session.query(User).count() == 1
```

---

## autouse — автоматическое применение

```python
@pytest.fixture(autouse=True)
def reset_settings():
    """Применяется ко всем тестам в файле автоматически"""
    original = settings.copy()
    yield
    settings.update(original)
```

---

## Параметризованные фикстуры

```python
@pytest.fixture(params=["sqlite", "postgres"])
def database(request):
    db = create_db(backend=request.param)
    yield db
    db.cleanup()

# Тест запустится дважды — с sqlite и postgres
def test_user_creation(database):
    db.save(User("Alice"))
    assert db.count(User) == 1
```

---

## Типичные ошибки

- Использовать `scope="session"` для фикстур с изменяемым состоянием — тесты влияют друг на друга
- Забывать `yield` и делать cleanup вручную — teardown не выполнится при ошибке
- Создавать тяжёлые фикстуры со `scope="function"` — медленные тесты

---

## Связанные темы

- [[07_Conftest]] — где хранить фикстуры для нескольких файлов
- [[08_Моки и заглушки]] — фикстуры с моками
- [[09_Monkeypatch]] — встроенная фикстура для подмены
