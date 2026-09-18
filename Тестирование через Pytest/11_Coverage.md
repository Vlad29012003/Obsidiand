# 11 — Coverage (pytest-cov)

> Теги: #pytest #coverage #pytest-cov  
> Связи: [[02_Pytest основы]] | [[12_Медленные тесты + skip + addoption]]

---

## Что это и зачем

Coverage — метрика показывающая **какой процент кода выполняется во время тестов**. Помогает найти непокрытые участки, но высокий % ≠ хорошие тесты.

---

## Установка

```bash
pip install pytest-cov
```

---

## Базовый запуск

```bash
pytest --cov=myapp                     # покрытие для пакета myapp
pytest --cov=myapp --cov-report=term   # в терминале
pytest --cov=myapp --cov-report=html   # HTML-отчёт
pytest --cov=myapp --cov-report=xml    # для CI (SonarQube, Codecov)
```

---

## Вывод в терминале

```
Name                    Stmts   Miss  Cover
-------------------------------------------
myapp/__init__.py           5      0   100%
myapp/services.py          42      8    81%
myapp/models.py            28      2    93%
myapp/utils.py             15      5    67%
-------------------------------------------
TOTAL                      90     15    83%
```

---

## HTML-отчёт

```bash
pytest --cov=myapp --cov-report=html
# Открывает htmlcov/index.html
```

Показывает **построчно** какие строки не выполнялись (красные) и выполнялись (зелёные).

---

## Настройка в pytest.ini

```ini
[pytest]
addopts = --cov=myapp --cov-report=term-missing --cov-fail-under=80
```

`--cov-fail-under=80` — тесты упадут если покрытие ниже 80%.

---

## .coveragerc — детальная настройка

```ini
[coverage:run]
source = myapp
omit =
    myapp/migrations/*
    myapp/tests/*
    myapp/settings.py
    */venv/*

[coverage:report]
exclude_lines =
    pragma: no cover
    def __repr__
    if __name__ == .__main__.:
    raise NotImplementedError
    pass
```

---

## pragma: no cover — исключить строку

```python
def debug_only():  # pragma: no cover
    """Только для отладки, не тестируем"""
    print("debug info")

class AbstractBase:
    def process(self):
        raise NotImplementedError  # pragma: no cover
```

---

## Branch coverage — покрытие ветвей

```bash
pytest --cov=myapp --cov-branch
```

Проверяет не просто строки, а **все ветви** условий:

```python
def check(x):
    if x > 0:      # branch: True и False
        return "positive"
    return "non-positive"

# Тест только с x=5 даст 100% line coverage, но 50% branch coverage
```

---

## Интеграция с CI

```yaml
# GitHub Actions
- name: Run tests with coverage
  run: pytest --cov=myapp --cov-report=xml

- name: Upload to Codecov
  uses: codecov/codecov-action@v3
  with:
    file: coverage.xml
```

---

## Типичные ошибки

- Гнаться за 100% покрытием — часть кода проще исключить через `pragma: no cover`
- Считать высокое покрытие гарантией качества — можно иметь 90% с пустыми assert
- Не исключать миграции, конфиги, `__init__.py` — замусоривают статистику

---

## Хорошие ориентиры

| Тип проекта       | Целевое покрытие |
| ----------------- | ---------------- |
| Библиотека        | 90%+             |
| Веб-приложение    | 75-85%           |
| Скрипты / утилиты | 60-70%           |
| Бизнес-логика     | 95%+             |

---

## Связанные темы

- [[02_Pytest основы]] — базовый запуск тестов
- [[05_Группировка и маркеры]] — исключить группы из coverage
