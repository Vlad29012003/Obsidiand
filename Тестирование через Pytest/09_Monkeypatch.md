# 09 — Monkeypatch

> Теги: #pytest #monkeypatch #fixtures  
> Связи: [[08_Моки и заглушки]] | [[10_pytest-dotenv]]

---

## Что это и зачем

`monkeypatch` — встроенная pytest-фикстура для **временной подмены** объектов, функций, переменных окружения и атрибутов. После теста всё автоматически возвращается назад.

Отличие от `unittest.mock.patch`: monkeypatch проще синтаксически и лучше интегрирован в pytest-экосистему.

---

## Подмена функции

```python
def get_current_user():
    return fetch_from_session()  # реальный запрос

def test_dashboard(monkeypatch):
    monkeypatch.setattr("myapp.auth.get_current_user",
                        lambda: {"id": 1, "role": "admin"})

    response = client.get("/dashboard")
    assert response.status_code == 200
```

---

## Подмена метода объекта

```python
class PaymentGateway:
    def charge(self, amount):
        ...  # реальный запрос к Stripe

def test_order_payment(monkeypatch):
    monkeypatch.setattr(PaymentGateway, "charge", lambda self, amount: True)

    order = Order(total=1000)
    assert order.pay() is True
```

---

## Переменные окружения

```python
import os

def get_api_url():
    return os.environ.get("API_URL", "https://api.example.com")

def test_custom_api_url(monkeypatch):
    monkeypatch.setenv("API_URL", "https://staging.example.com")
    assert get_api_url() == "https://staging.example.com"

def test_no_api_url(monkeypatch):
    monkeypatch.delenv("API_URL", raising=False)
    assert get_api_url() == "https://api.example.com"
```

---

## Подмена значения в словаре

```python
CONFIG = {"debug": False, "max_retries": 3}

def test_debug_mode(monkeypatch):
    monkeypatch.setitem(CONFIG, "debug", True)
    assert CONFIG["debug"] is True
    # после теста — снова False

def test_remove_config_key(monkeypatch):
    monkeypatch.delitem(CONFIG, "max_retries")
    assert "max_retries" not in CONFIG
```

---

## Подмена атрибута модуля

```python
# myapp/settings.py
MAX_CONNECTIONS = 10

# test_pool.py
import myapp.settings as settings

def test_connection_pool_limit(monkeypatch):
    monkeypatch.setattr(settings, "MAX_CONNECTIONS", 2)
    pool = ConnectionPool()
    assert pool.max_size == 2
```

---

## chdir — смена рабочей директории

```python
def test_config_loading(monkeypatch, tmp_path):
    config_file = tmp_path / "config.yaml"
    config_file.write_text("debug: true")

    monkeypatch.chdir(tmp_path)
    config = load_config()
    assert config["debug"] is True
```

---

## monkeypatch vs unittest.mock.patch

|                  | monkeypatch             | unittest.mock.patch            |
| ---------------- | ----------------------- | ------------------------------ |
| Синтаксис        | через аргумент фикстуры | декоратор / контекст           |
| Проверка вызовов | ❌ нет                   | ✅ есть                         |
| Откат изменений  | ✅ автоматически         | ✅ автоматически                |
| Env переменные   | ✅ встроено              | через `patch.dict(os.environ)` |
| Подходит для     | простой подмены         | нужны assert_called            |
|                  |                         |                                |

---

## Типичные ошибки

- Использовать monkeypatch для проверки вызовов — он не умеет, используй MagicMock
- Забыть `raising=False` в `delenv` — упадёт если переменной нет

---

## Связанные темы

- [[08_Моки и заглушки]] — когда нужны assert_called
- [[10_pytest-dotenv]] — управление env через файлы
