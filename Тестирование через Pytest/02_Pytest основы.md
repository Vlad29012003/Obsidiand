# 02 — Pytest основы

> Теги: #pytest #basics  
> Связи: [[01_Пирамида тестирования]] | [[03_Параметризация]] | [[06_Фикстуры и scope]]

---

## Установка

```bash
pip install pytest
pytest --version
```

---

## Структура проекта

```
my_project/
├── src/
│   └── calculator.py
├── tests/
│   ├── conftest.py
│   └── test_calculator.py
└── pytest.ini
```

---

## Как работает

Pytest ищет файлы `test_*.py` или `*_test.py`, внутри — функции начинающиеся с `test_`.

```python
# tests/test_calculator.py

def test_addition():
    assert 2 + 2 == 4

def test_subtraction():
    assert 10 - 3 == 7
```

---

## Запуск тестов

```bash
pytest                        # все тесты
pytest tests/test_calc.py     # конкретный файл
pytest tests/test_calc.py::test_addition  # конкретный тест
pytest -v                     # verbose — подробный вывод
pytest -s                     # показывать print() в тестах
pytest -x                     # стоп на первом падении
pytest -k "addition"          # тесты по имени (фильтр)
pytest --tb=short             # короткий traceback
```

---

## Структура теста — AAA паттерн

```python
def test_discount_for_vip():
    # Arrange — подготовка
    price = 1000
    user_type = "vip"

    # Act — действие
    result = get_discount(price, user_type)

    # Assert — проверка
    assert result == 800
```

---

## Типы assert

```python
assert result == 42                    # равенство
assert result != 0                     # неравенство
assert result is None                  # идентичность
assert isinstance(result, list)        # тип
assert "error" in response.text        # вхождение
assert len(items) == 3                 # длина
assert price > 0                       # сравнение
assert not is_empty                    # отрицание
```

---

## pytest.ini — базовая конфигурация

```ini
[pytest]
testpaths = tests
python_files = test_*.py
python_functions = test_*
addopts = -v --tb=short
```

---

## Типичные ошибки

- Называть тест `check_something()` вместо `test_something()` — pytest не найдёт
- Один `assert` на несколько несвязанных вещей — сложно понять что упало
- Не использовать `-v` — непонятно какой именно тест упал

---

## Связанные темы

- [[03_Параметризация]] — запуск теста с разными данными
- [[04_Обработка исключений]] — тестирование ошибок
- [[06_Фикстуры и scope]] — подготовка окружения
- [[07_Conftest]] — общие фикстуры
