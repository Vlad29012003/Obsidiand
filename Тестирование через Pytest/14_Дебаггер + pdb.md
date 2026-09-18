# 14 — Дебаггер + pdb

> Теги: #pytest #debug #pdb  
> Связи: [[02_Pytest основы]] | [[08_Моки и заглушки]]

---

## Что это и зачем

Когда тест падает и непонятно почему — нужен дебаггер. `pdb` (Python Debugger) позволяет **остановить выполнение** и исследовать состояние программы в реальном времени.

---

## Запуск дебаггера через pytest

```bash
pytest --pdb              # открыть pdb при падении теста
pytest --pdb -x           # стоп на первом падении + pdb
pytest -s --pdb           # с выводом print() + pdb
```

---

## breakpoint() — точка остановки

```python
def test_complex_calculation():
    data = prepare_data()
    breakpoint()  # ← здесь выполнение остановится
    result = calculate(data)
    assert result == 42
```

После остановки — интерактивная консоль pdb:

```
> test_calculations.py(6)test_complex_calculation()
-> result = calculate(data)
(Pdb)
```

---

## Основные команды pdb

| Команда        | Описание                                      |
| -------------- | --------------------------------------------- |
| `n` (next)     | следующая строка (без входа в функцию)        |
| `s` (step)     | войти внутрь функции                          |
| `c` (continue) | продолжить до следующего breakpoint или конца |
| `q` (quit)     | выйти из дебаггера                            |
| `p expr`       | вывести значение выражения                    |
| `pp expr`      | pretty-print                                  |
| `l` (list)     | показать текущий код                          |
| `w` (where)    | стек вызовов                                  |
| `b line`       | установить breakpoint на строке               |
| `u` / `d`      | вверх / вниз по стеку                         |

---

## Примеры использования в pdb

```
(Pdb) p data
{'users': [{'id': 1, 'name': 'Alice'}, {'id': 2, 'name': None}]}

(Pdb) p len(data['users'])
2

(Pdb) p data['users'][1]['name'] is None
True

(Pdb) pp result
{'status': 'error',
 'message': 'User name cannot be None',
 'code': 400}

(Pdb) type(result)
<class 'dict'>
```

---

## pytest.set_trace() — альтернатива breakpoint

```python
def test_something():
    import pytest
    result = complex_function()
    pytest.set_trace()  # старый способ, аналог breakpoint()
    assert result == expected
```

---

## Дебаггинг с -s флагом

```bash
# Без -s pytest перехватывает stdout — print() не виден
pytest -s tests/test_calc.py::test_edge_case

# С breakpoint() нужен -s чтобы pdb работал корректно
pytest -s --pdb tests/test_calc.py
```

---

## ipdb — улучшенный pdb

```bash
pip install ipdb
```

```python
def test_something():
    import ipdb
    ipdb.set_trace()  # цветной вывод, автодополнение
    ...
```

Или через переменную:

```bash
PYTHONBREAKPOINT=ipdb.set_trace pytest -s
```

---

## Дебаггинг падающей фикстуры

```python
@pytest.fixture
def db_session():
    conn = create_connection()
    breakpoint()  # ← здесь если фикстура ведёт себя странно
    yield conn
    conn.close()
```

---

## Полезные паттерны

```python
# Посмотреть что вернул запрос к БД
def test_user_query(db_session):
    users = db_session.query(User).all()
    breakpoint()
    # (Pdb) p [u.name for u in users]
    # (Pdb) p users[0].__dict__

# Исследовать объект
def test_response(client):
    response = client.get("/api/users")
    breakpoint()
    # (Pdb) p response.json()
    # (Pdb) p response.status_code
    # (Pdb) p response.headers
```

---

## VS Code — дебаггинг тестов

`launch.json`:
```json
{
    "name": "Pytest: текущий файл",
    "type": "python",
    "request": "launch",
    "module": "pytest",
    "args": ["${file}", "-s", "-v"],
    "console": "integratedTerminal"
}
```

---

## Типичные ошибки

- Коммитить `breakpoint()` в git — добавь в pre-commit hook проверку
- Запускать без `-s` — pdb не работает корректно
- Не выходить из pdb (`q`) — зависший тест-ран

---

## Связанные темы

- [[02_Pytest основы]] — флаги запуска `-s`, `-x`, `-v`
- [[12_Медленные тесты + skip + addoption]] — `-x` для стопа на первом падении
