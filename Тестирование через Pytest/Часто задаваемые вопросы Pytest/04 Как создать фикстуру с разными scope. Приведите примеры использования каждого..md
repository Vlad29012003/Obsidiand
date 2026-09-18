
### Фикстуры с разными `scope`

`scope` определяет, как часто фикстура создаётся заново.

### function (дефолт)
```python
# function (дефолт) — новый объект для каждого теста
@pytest.fixture(scope="function")
```

### class
```python
# class — один объект на весь класс тестов
@pytest.fixture(scope="class")
```

```python
# module — один объект на весь файл
@pytest.fixture(scope="module")
```



```python
import pytest

# function (дефолт) — новый объект для каждого теста
@pytest.fixture(scope="function")
def db_session():
    session = create_session()
    yield session
    session.rollback()

# class — один объект на весь класс тестов
@pytest.fixture(scope="class")
def api_client():
    return TestClient(app)

# module — один объект на весь файл
@pytest.fixture(scope="module")
def test_data():
    return load_fixtures("test_data.json")

# session — один объект на весь прогон тестов
@pytest.fixture(scope="session")
def db_engine():
    engine = create_engine(TEST_DATABASE_URL)
    yield engine
    engine.dispose()
```

**Правило:** чем шире scope — тем быстрее тесты, но тем сложнее изоляция. БД-сессию делай `function`, тяжёлые соединения — `session`.