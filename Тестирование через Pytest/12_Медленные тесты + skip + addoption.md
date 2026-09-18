# 12 — Медленные тесты | Пропуск тестов | Кастомные CLI параметры

> Теги: #pytest #performance #cli #addoption  
> Связи: [[05_Группировка и маркеры]] | [[07_Conftest]]

---

## Поиск медленных тестов

### --durations — показать самые долгие

```bash
pytest --durations=10        # топ 10 самых медленных тестов
pytest --durations=0         # все тесты с временем выполнения
pytest --durations=5 -v      # с подробным выводом
```

Вывод:
```
===== slowest 5 durations =====
3.52s call     tests/test_reports.py::test_generate_full_report
1.23s call     tests/test_db.py::test_bulk_insert
0.87s setup    tests/test_db.py::test_bulk_insert
0.54s call     tests/test_api.py::test_export_csv
```

### pytest-timeout — ограничение времени теста

```bash
pip install pytest-timeout
```

```python
import pytest

@pytest.mark.timeout(5)  # упадёт если дольше 5 секунд
def test_report_generation():
    ...

# Глобально в pytest.ini
# timeout = 30
```

---

## Пропуск тестов

### skip — безусловный пропуск

```python
@pytest.mark.skip(reason="WIP — не готово")
def test_new_feature():
    ...

# Внутри теста — условный
def test_platform_specific():
    import sys
    if sys.platform != "linux":
        pytest.skip("Только для Linux")
    ...
```

### skipif — условный пропуск

```python
import sys
import pytest

@pytest.mark.skipif(
    sys.version_info < (3, 10),
    reason="Требует Python 3.10+"
)
def test_structural_pattern_matching():
    match command:
        case "quit": ...

# Пропуск по env переменной
import os

@pytest.mark.skipif(
    not os.getenv("RUN_INTEGRATION"),
    reason="Только при RUN_INTEGRATION=1"
)
def test_real_payment():
    ...
```

Запуск: `RUN_INTEGRATION=1 pytest`

### xfail — ожидаемое падение

```python
@pytest.mark.xfail(reason="Баг #123, ждём фикса")
def test_edge_case():
    assert unstable_function() == 42

# Вывод:
# XFAIL test_edge_case — упал как ожидалось
# XPASS test_edge_case — прошёл, хотя ожидалось падение (сигнал починить!)
```

---

## Кастомные CLI параметры — addoption

`addoption` позволяет добавить **свои флаги** к команде `pytest`.

### Объявление в conftest.py

```python
# conftest.py

def pytest_addoption(parser):
    parser.addoption(
        "--env",
        action="store",
        default="test",
        choices=["test", "staging", "prod"],
        help="Окружение для запуска тестов"
    )
    parser.addoption(
        "--run-slow",
        action="store_true",
        default=False,
        help="Включить медленные тесты"
    )

@pytest.fixture
def env(request):
    return request.config.getoption("--env")

@pytest.fixture
def run_slow(request):
    return request.config.getoption("--run-slow")
```

### Использование в тестах

```python
def test_connects_to_correct_db(env):
    db_url = get_db_url(env)
    assert env in db_url  # test/staging/prod

def test_heavy_computation(run_slow):
    if not run_slow:
        pytest.skip("Пропущен. Используй --run-slow")
    result = heavy_computation()
    assert result is not None
```

### Запуск

```bash
pytest --env=staging
pytest --run-slow
pytest --env=staging --run-slow -v
```

---

## Автоматический пропуск slow тестов

```python
# conftest.py
def pytest_addoption(parser):
    parser.addoption("--run-slow", action="store_true", default=False)

def pytest_collection_modifyitems(config, items):
    if not config.getoption("--run-slow"):
        skip_slow = pytest.mark.skip(reason="Используй --run-slow")
        for item in items:
            if "slow" in item.keywords:
                item.add_marker(skip_slow)
```

```python
# В тестах — просто помечаем маркером
@pytest.mark.slow
def test_generate_10k_reports():
    ...
```

```bash
pytest              # slow тесты пропущены
pytest --run-slow   # slow тесты включены
```

---

## Типичные ошибки

- Не использовать `--durations` — не знаешь где узкие места
- Оставлять `skip` без `reason` — непонятно зачем пропущен
- Не отделять медленные тесты маркером — CI замедляется

---

## Связанные темы

- [[05_Группировка и маркеры]] — маркеры `slow`, `skip`, `xfail`
- [[07_Conftest]] — `pytest_addoption` и `pytest_collection_modifyitems`
- [[11_Coverage]] — `--cov-fail-under` как CLI параметр
