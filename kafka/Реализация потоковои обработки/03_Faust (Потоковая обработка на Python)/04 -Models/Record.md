# 📋 Record

> [!abstract] Кратко
> **`faust.Record`** — базовый класс для типизированных моделей данных в Faust, похожий на dataclass. Определяет структуру сообщений в топике: какие поля, какие типы, как сериализуется/десериализуется.

---

## 🎯 Зачем нужен

Без `Record` пришлось бы работать с сырыми `dict` или байтами в каждом агенте — без автодополнения в IDE, без проверки типов, с риском опечататься в ключе словаря (`event['pgae']` вместо `event['page']`). `Record` даёт структуру и типобезопасность на уровне схемы данных.

---

## 🧠 Основная идея

```python
class ClickEvent(faust.Record, serializer='json'):
    page: str
    user_id: int
    timestamp: float

           │
           ▼
┌─────────────────────────┐
│  ClickEvent (Python)     │  ←→  {"page": "...", "user_id": 1, "timestamp": ...}  (JSON bytes)
└─────────────────────────┘
```

`Record` — это одновременно **схема** (какие поля бывают) и **кодек** (как превратить в байты и обратно), объединённые в одном классе.

---

## 🔧 Базовый пример

```python
import faust
from datetime import datetime
from typing import Optional

class SubscriberEvent(faust.Record, serializer='json', isodates=True):
    subscriber_id: int
    event_type: str
    occurred_at: datetime
    reason: Optional[str] = None    # опциональное поле со значением по умолчанию

# Создание объекта
event = SubscriberEvent(
    subscriber_id=12345,
    event_type='disconnected',
    occurred_at=datetime.now(),
    reason='non_payment',
)

# Использование как обычный Python-объект
print(event.subscriber_id)     # 12345
print(event.asdict())          # {'subscriber_id': 12345, ...}

# Топик, типизированный этим Record
events_topic = app.topic('subscriber-events', value_type=SubscriberEvent)
```

---

## 🔍 Ключевые возможности

| Возможность                  | Пример                                                                               |
| ---------------------------- | ------------------------------------------------------------------------------------ |
| **Вложенные Record'ы**       | Поле типа другого `Record` — Faust умеет (де)сериализовать вложенные структуры       |
| **Значения по умолчанию**    | `reason: Optional[str] = None`                                                       |
| **`isodates=True`**          | Автоматическая сериализация `datetime`/`date` в ISO-строки и обратно                 |
| **`.asdict()` / `.dumps()`** | Преобразование в `dict` / байты вручную, если нужно вне обычного потока send/receive |
| **Наследование**             | Можно наследовать один `Record` от другого, переиспользуя поля                       |

```python
class Address(faust.Record, serializer='json'):
    city: str
    street: str

class Customer(faust.Record, serializer='json'):
    name: str
    address: Address     # вложенный Record
```

---

## 🏗️ Что происходит внутри

`Record` генерирует методы сериализации на основе type hints класса (похоже на то, как это делает `dataclasses` или `pydantic`, но проще и с фокусом именно на Kafka-сериализацию). При создании топика с `value_type=SomeRecord` Faust связывает эту схему с топиком, и вся последующая работа (`send`, чтение в агенте) автоматически проходит через неё.

---

## ⚠️ Типичные ошибки

- Ожидать от `Record` такую же строгую валидацию, как у Pydantic — базовая типизация есть, но она не такая строгая (можно случайно передать не тот тип и не всегда получить ошибку сразу).
- Менять поля `Record` без учёта, что в топике уже лежат сообщения со **старой** схемой — старые сообщения могут не распарситься новым классом (см. [[Schema Evolution]]).
- Забывать про `isodates=True`, когда есть поля `datetime` — без этого потребуется ручная (де)сериализация дат.

---

## 🚀 Production

- `Record`-классы стоит выносить в отдельный модуль (`models.py`), общий между producer и consumer сервисами (или дублировать по контракту, если сервисы на разных языках).
- Полезно версионировать модели явно в имени (`ClickEventV2`) при несовместимых изменениях схемы.
- Для строгой валидации в критичных местах можно комбинировать `Record` с дополнительной проверкой (или использовать Pydantic поверх, конвертируя в `Record` перед отправкой).

---

## 🔗 Связанные концепции
- [[Serialization]]
- [[Codecs]]
- [[Schema Evolution]]
- [[Topic]]

---

## 💡 Главное

`Record` — типизированная модель сообщения в Faust: одновременно схема данных и механизм (де)сериализации. Аналог dataclass, "заточенный" под работу с Kafka-топиками.
