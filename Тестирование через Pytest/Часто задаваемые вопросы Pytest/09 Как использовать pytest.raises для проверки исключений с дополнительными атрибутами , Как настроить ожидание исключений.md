

`pytest.raises` — это контекстный менеджер в **pytest**, который используется для проверки того, что внутри блока кода выбрасывается ожидаемое исключение.

Он решает сразу несколько задач:

1. **Проверка факта исключения**  
    Убеждаемся, что код падает именно там, где должен.
2. **Проверка типа исключения**  
    Можно указать конкретный класс (`ValueError`, `HTTPException` и т.д.).
3. **Доступ к объекту исключения**  
    Через `as exc_info` получаем объект, чтобы проверить:
    - атрибуты (`status_code`, `detail`)
    - аргументы (`args`)
    - тип (`exc_info.type`)

```python
import pytest

def test_basic_exception():
    with pytest.raises(ValueError):
        int("not a number")

# Проверка сообщения через match (regex)
def test_exception_message():
    with pytest.raises(ValueError, match="invalid literal"):
        int("abc")

# Получить объект исключения для детальной проверки
def test_exception_details():
    with pytest.raises(HTTPException) as exc_info:
        raise HTTPException(status_code=404, detail="Not found")

    assert exc_info.value.status_code == 404
    assert exc_info.value.detail == "Not found"
    assert exc_info.type == HTTPException
```