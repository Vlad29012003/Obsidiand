# 07 — Conftest — главный конфигурационный файл

> Теги: #pytest #conftest #configuration  
> Связи: [[06_Фикстуры и scope]] | [[05_Группировка и маркеры]] | [[12_Медленные тесты + skip + addoption]]

---

## Что это и зачем

`conftest.py` — специальный файл, который pytest **находит автоматически**. В нём хранятся фикстуры, хуки и плагины, доступные всем тестам в той же директории и ниже.

---

## Структура с несколькими conftest

```
tests/
├── conftest.py          ← глобальные фикстуры (session scope)
├── unit/
│   ├── conftest.py      ← фикстуры только для unit-тестов
│   └── test_user.py
├── integration/
│   ├── conftest.py      ← фикстуры только для integration
│   └── test_db.py
└── e2e/
    ├── conftest.py
    └── test_checkout.py
```

Pytest подключает `conftest.py` **снизу вверх** — от ближнего к дальнему.

---

## Глобальные фикстуры в conftest

```python
# tests/conftest.py

import pytest
from myapp import create_app
from myapp.database import db as _db

@pytest.fixture(scope="session")
def app():
    app = create_app(config="testing")
    return app

@pytest.fixture(scope="session")
def database(app):
    with app.app_context():
        _db.create_all()
        yield _db
        _db.drop_all()

@pytest.fixture
def db_session(database):
    connection = database.engine.connect()
    transaction = connection.begin()
    session = database.create_scoped_session(bind=connection)

    yield session

    session.close()
    transaction.rollback()
    connection.close()
```

---

## Хуки в conftest

```python
# Хук — запускается перед каждым тестом
def pytest_runtest_setup(item):
    print(f"\n▶ Запускаем: {item.name}")

# Хук — модификация результата
def pytest_runtest_makereport(item, call):
    if call.excinfo:
        print(f"❌ Упал: {item.name}")

# Хук — добавление маркера ко всем тестам в папке
def pytest_collection_modifyitems(items):
    for item in items:
        if "integration" in str(item.fspath):
            item.add_marker(pytest.mark.integration)
```

---

## Автоматический маркер по папке

```python
# tests/integration/conftest.py

import pytest

def pytest_collection_modifyitems(config, items):
    for item in items:
        if item.get_closest_marker("integration") is None:
            item.add_marker(pytest.mark.integration)
```

---

## Fixture factory в conftest

```python
# tests/conftest.py

@pytest.fixture
def make_user():
    """Фабрика пользователей — создаёт с кастомными параметрами"""
    created = []

    def _make(name="Alice", role="user", **kwargs):
        user = User(name=name, role=role, **kwargs)
        db.save(user)
        created.append(user)
        return user

    yield _make

    for user in created:
        db.delete(user)

# Использование в тесте
def test_admin_access(make_user):
    admin = make_user(name="Bob", role="admin")
    assert admin.can_access("dashboard")
```

---

## Типичные ошибки

- Класть всё в один корневой `conftest.py` — он разбухает, сложно ориентироваться
- Фикстуры с `scope="session"` в `conftest.py` нижнего уровня — не работают для тестов выше
- Использовать `conftest.py` для бизнес-логики — только для инфраструктуры тестов

---

## Связанные темы

- [[06_Фикстуры и scope]] — как работают фикстуры
- [[12_Медленные тесты + skip + addoption]] — `addoption` тоже в conftest
- [[10_pytest-dotenv]] — env переменные через conftest
