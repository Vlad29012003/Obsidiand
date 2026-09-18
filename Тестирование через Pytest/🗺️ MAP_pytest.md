# 🗺️ MAP — Тестирование через Pytest

> Уровень: `middle` / `middle+`  
> Теги: #pytest #testing #python #map

---

## 📍 Навигация по разделам

### 🧠 Теория
- [[00_Зачем писать тесты]] — мотивация, ROI тестов
- [[01_Пирамида тестирования]] — unit / integration / e2e

### 🟢 Основы
- [[02_Pytest основы]] — установка, запуск, первые тесты
- [[03_Параметризация]] — `@pytest.mark.parametrize`
- [[04_Обработка исключений]] — `pytest.raises`

### 🟡 Средний уровень
- [[05_Группировка и маркеры]] — `@pytest.mark`, `pytest.ini`
- [[06_Фикстуры и scope]] — `@pytest.fixture`, scope levels
- [[07_Conftest]] — главный конфигурационный файл
- [[14_Дебаггер + pdb]] — отладка тестов

### 🔴 Продвинутый
- [[08_Моки и заглушки]] — `unittest.mock`, `MagicMock`, `patch`
- [[09_Monkeypatch]] — `monkeypatch` fixture
- [[10_pytest-dotenv]] — подмена переменных окружения
- [[11_Coverage]] — `pytest-cov`, отчёты покрытия
- [[12_Медленные тесты + skip + addoption]] — оптимизация и CLI
- [[13_pytest-asyncio]] — асинхронные тесты

---

## 🔗 Граф связей

```
Пирамида тестирования
        │
        ▼
  Pytest основы
   /    │    \
  ▼     ▼     ▼
Парам. Исключ. Маркеры
        │         │
        ▼         ▼
    Фикстуры ── Conftest
        │
   ┌────┴────┐
   ▼         ▼
 Моки   Monkeypatch
   │
   ▼
pytest-dotenv / asyncio / Coverage
```

---

## 📦 Стек

| Инструмент             | Назначение         |
| ---------------------- | ------------------ |
| `pytest`               | основной фреймворк |
| `pytest-cov`           | покрытие кода      |
| `pytest-asyncio`       | async тесты        |
| `pytest-dotenv`        | env переменные     |
| `unittest.mock`        | моки (stdlib)      |
| `pdb` / `breakpoint()` | дебаггер           |

---

## 📅 Прогресс

- [ ] 00 Зачем писать тесты
- [ ] 01 Пирамида тестирования
- [ ] 02 Pytest основы
- [ ] 03 Параметризация
- [ ] 04 Обработка исключений
- [ ] 05 Группировка и маркеры
- [ ] 06 Фикстуры и scope
- [ ] 07 Conftest
- [ ] 08 Моки и заглушки
- [ ] 09 Monkeypatch
- [ ] 10 pytest-dotenv
- [ ] 11 Coverage
- [ ] 12 Медленные тесты + skip + addoption
- [ ] 13 pytest-asyncio
- [ ] 14 Дебаггер + pdb
	