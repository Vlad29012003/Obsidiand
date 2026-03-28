**Коротко:** Паттерн _Unit of Work_ в FastAPI используется для управления транзакциями и согласованного сохранения изменений в базе данных. Он собирает все операции в рамках одного бизнес‑кейса и применяет их атомарно — либо все изменения фиксируются, либо откатываются

## 🔑 Основная идея

- **Unit of Work (UoW)** отслеживает все объекты, изменённые в ходе бизнес‑операции.
- В конце операции он решает: _commit_ (сохранить изменения) или _rollback_ (откатить).
- Это позволяет избежать частичных обновлений и поддерживать целостность данных.

## 📌 Как это выглядит в FastAPI

В проектах на FastAPI UoW обычно реализуют поверх **SQLAlchemy** или других ORM:

```python
from abc import ABC, abstractmethod

class AbstractUnitOfWork(ABC):
    @abstractmethod
    def __enter__(self): ...
    @abstractmethod
    def __exit__(self, *args): ...
    @abstractmethod
    def commit(self): ...
    @abstractmethod
    def rollback(self): ...
```

**Реализация для SQLAlchemy**

```python
from sqlalchemy.orm import Session

class SqlAlchemyUnitOfWork(AbstractUnitOfWork):
    def __init__(self, session_factory):
        self.session_factory = session_factory

    def __enter__(self):
        self.session: Session = self.session_factory()
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type:
            self.rollback()
        else:
            self.commit()
        self.session.close()

    def commit(self):
        self.session.commit()

    def rollback(self):
        self.session.rollback()
```

![[Pasted image 20251215193628.png]]

**Использование в сервисах**

```python
def create_order(uow: SqlAlchemyUnitOfWork, order_data):
    with uow:
        order = Order(**order_data)
        uow.session.add(order)
        # все изменения фиксируются только при выходе из блока
```

## 📊 Сравнение с другими подходами

| Подход                                          | Особенности                                           | Минусы                                        |
| ----------------------------------------------- | ----------------------------------------------------- | --------------------------------------------- |
| **Без UoW (прямой вызов** `session.commit`**)** | Просто, быстро                                        | Риск частичных изменений, сложнее тестировать |
| **Unit of Work**                                | Централизованное управление транзакциями, атомарность | Чуть больше кода, нужен шаблон                |
| **Repository + UoW**                            | Чистая архитектура, легко менять ORM                  | Дополнительный слой абстракции                |

## ⚠️ Важные моменты

- **Лучше всего UoW работает вместе с Repository** — репозиторий управляет доступом к данным, а UoW транзакциями.

В асинхронных приложениях (FastAPI + async SQLAlchemy) UoW можно реализовать через `async with` и `AsyncSession`.