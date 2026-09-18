# 10 — Подмена переменных окружения с pytest-dotenv

> Теги: #pytest #dotenv #environment  
> Связи: [[09_Monkeypatch]] | [[07_Conftest]]

---

## Что это и зачем

`pytest-dotenv` автоматически загружает переменные из `.env`-файлов перед запуском тестов. Это позволяет иметь отдельную конфигурацию для тестового окружения не трогая production `.env`.

---

## Установка

```bash
pip install pytest-dotenv
```

---

## Структура файлов

```
project/
├── .env                  ← production/dev (не коммитить!)
├── .env.test             ← тестовые переменные
├── .gitignore
├── pytest.ini
└── tests/
```

---

## Настройка pytest.ini

```ini
[pytest]
env_files =
    .env.test
```

Или через `pyproject.toml`:

```toml
[tool.pytest.ini_options]
env_files = [".env.test"]
```

---

## Пример .env.test

```env
DATABASE_URL=postgresql://user:pass@localhost/test_db
REDIS_URL=redis://localhost:6379/1
SECRET_KEY=test-secret-key-not-for-production
API_KEY=fake-api-key-for-tests
DEBUG=true
SEND_REAL_EMAILS=false
```

---

## Использование в коде

```python
import os

def get_db_url():
    return os.environ["DATABASE_URL"]

def test_db_connection():
    # DATABASE_URL автоматически загружен из .env.test
    url = get_db_url()
    assert "test_db" in url
```

---

## Комбинирование с monkeypatch

```python
# Глобально — из .env.test
# Локально для теста — через monkeypatch

def test_with_different_api_key(monkeypatch):
    monkeypatch.setenv("API_KEY", "special-key-for-this-test")
    result = call_api()
    assert result["authenticated"] is True
```

---

## Приоритет загрузки

1. Переменные уже установленные в окружении
2. `.env.test` (через pytest-dotenv)
3. Значения по умолчанию в коде

Если нужно чтобы `.env.test` **перезаписывал** системные переменные:

```ini
[pytest]
env_files =
    .env.test
override = true
```

---

## Альтернатива — python-dotenv вручную в conftest

```python
# conftest.py
from dotenv import load_dotenv

def pytest_configure(config):
    load_dotenv(".env.test", override=True)
```

---

## Безопасность

- `.env.test` с реальными паролями — **не коммитить** в git
- Для CI/CD — переменные окружения через секреты (GitHub Secrets, GitLab CI vars)
- В `.env.test` — фейковые ключи и тестовые БД

```gitignore
.env
.env.test
.env.local
```

---

## Типичные ошибки

- Использовать один `.env` для всего — тесты пишут в production БД
- Не добавлять `.env.test` в `.gitignore` — утечка секретов
- Полагаться на порядок загрузки без явного `override`

---

## Связанные темы

- [[09_Monkeypatch]] — точечная подмена переменных в тесте
- [[07_Conftest]] — `pytest_configure` хук для глобальной настройки
