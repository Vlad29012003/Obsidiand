**Коротко:** Паттерн _Unit of Work_ в FastAPI используется для управления транзакциями и согласованного сохранения изменений в базе данных. Он собирает все операции в рамках одного бизнес‑кейса и применяет их атомарно — либо все изменения фиксируются, либо откатываются

## 🔑 Основная идея

Unit of Work — паттерн, который:  
- собирает все изменения в рамках бизнес-операции  
- применяет их одной транзакцией

👉 commit или rollback — один раз в конце
👉 либо всё сохраняется, либо ничего


## Важный факт

👉 **SQLAlchemy Session уже реализует UoW**

- отслеживает изменения
- управляет транзакцией
- делает commit/rollback

👉 отдельный UoW = обёртка для архитектуры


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


## Анти-паттерны

❌ **commit внутри репозитория** Репозиторий не знает контекста — может, это одна из пяти операций в одной транзакции. Если он делает commit сам, ты теряешь контроль над атомарностью. Половина данных сохранится, половина — нет.

```python
class UserRepository: 
    def save(self, user): 
        self.session.add(user) 
        self.session.commit() # ❌ репозиторий сам делает commit 
        
class OrderRepository: 
    def save(self, order): 
    self.session.add(order) 
    self.session.commit() # ❌ и этот тоже # Итог: user сохранён, order упал — данные рассинхронизированы
```


❌ **несколько UoW в одном use case** Каждый UoW — отдельная транзакция. Если один упадёт, второй уже закоммичен. Получаешь частично сохранённое состояние и головную боль при откате.

```python
def create_order(user_id, items): 
    with UnitOfWork() as uow1: 
        user = uow1.users.get(user_id) 
        uow1.commit() # ✅ user обновлён 
        
    with UnitOfWork() as uow2: 
        order = Order(user_id, items) 
        uow2.orders.add(order) 
        uow2.commit() # ❌ упал здесь — user уже изменён # Нет единой транзакции = нет атомарности
```


❌ **ручной commit + UoW одновременно** Смешиваешь два механизма управления транзакцией — непредсказуемое поведение. Либо двойной commit, либо конфликт, либо одна транзакция молча перекрывает другую.

```python
def register_user(data): 
    with UnitOfWork() as uow: 
        user = User(**data) 
        uow.users.add(user)
         
        session.commit() # ❌ ручной commit мимо UoW 
        uow.commit() # ❌ второй commit — неопределённое поведение
```


❌ **UoW "для галочки"** Если UoW есть, но сессия всё равно используется напрямую снаружи — паттерн не работает. Ты получаешь иллюзию контроля, но транзакции по-прежнему неуправляемы.

```python
class OrderService: 
    def __init__(self, uow, session): # ❌ session передаётся отдельно 
        self.uow = uow 
        self.session = session # ❌ хранится как зависимость 
        
    def place_order(self, data): 
        with self.uow: 
		    order = Order(**data) 
		    self.session.add(order) # ❌ session используется напрямую  
		    self.uow.commit()
```


## ✅ Best Practices

✅ **один use case = один UoW** — одно действие пользователя = одна транзакция. Чисто и предсказуемо.

```python
def create_order(user_id, items): 
    with UnitOfWork() as uow: # один UoW на весь use case 
    
    user = uow.users.get(user_id) 
    user.reserve_balance(total_price(items)) 
    
    order = Order(user=user, items=items) 
    uow.orders.add(order) 
    uow.commit() 
    
    # Всё или ничего: user и order сохраняются вместе
```


✅ **commit только внутри UoW** — единственная точка фиксации. Легко найти, легко контролировать.

```python
class SqlUnitOfWork: 
    def commit(self): 
        self.session.commit() # commit только здесь 
        
    def __exit__(self, *args): 
        self.rollback() # при ошибке — автооткат 

# В сервисе — никаких session.commit() напрямую 

def place_order(self, data): 
    with self.uow as uow: 
        uow.orders.add(Order(**data)) 
        uow.commit() # ✅ через UoW, не через session
```

✅ **session не используется напрямую вне UoW** — иначе теряется смысл абстракции, кто угодно может случайно залезть в транзакцию.

```python
# ❌ session утекает как зависимость 

class OrderService: 
    def __init__(self, uow, session): # session снаружи — плохо 
        self.session = session # ✅ session скрыта внутри UoW 
        
class OrderService: 
    def __init__(self, uow: AbstractUnitOfWork): 
        self.uow = uow # только UoW, никакой session 
        
    def place_order(self, data): 
        with self.uow as uow: 
            uow.orders.add(Order(**data)) # доступ только через uow 
            uow.commit()
```


✅ **UoW через DI** — зависимость инжектируется, а не создаётся руками внутри сервиса. Легко тестировать, легко подменять.

```python
class SqlUnitOfWork: 
    def __init__(self, session_factory): 
        self.session_factory = session_factory 
        
    def __enter__(self): 
        self.session = self.session_factory() # session создаётся внутри 
        self.users = UserRepository(self.session) 
        self.orders = OrderRepository(self.session) 
        return self 
        
    def commit(self): 
        self.session.commit() 
        
    def rollback(self): 
        self.session.rollback() 
        
    def __exit__(self, *args): 
        self.rollback() # В сервисе — никакой сессии, только UoW 
        
class OrderService: 

    def __init__(self, uow: AbstractUnitOfWork): # инжектируется 
        self.uow = uow
```