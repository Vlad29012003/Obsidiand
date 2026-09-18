
Pytest ищет конфигурацию в следующих файлах:

|Файл|Особенность|
|---|---|
|`pytest.ini`|Только для pytest, самый приоритетный|
|`pyproject.toml`|Современный стандарт, секция `[tool.pytest.ini_options]`|
|`setup.cfg`|Устаревший, секция `[tool:pytest]`|
|`conftest.py`|Не конфиг, но фикстуры и хуки — ищется автоматически|

```ini
# pytest.ini
[pytest]
testpaths = tests
addopts = -v --tb=short
markers =
    slow: медленные тесты
    integration: интеграционные тесты
```

```toml
# pyproject.toml
[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-v --tb=short"
```
**Рекомендация:** используй `pyproject.toml` — это современный стандарт, всё в одном файле.