
# **Практический кейс: Интернет-магазин**

## 1️⃣ Шаг 1 — Определяем бизнес-домен (Domain First)

### Основные бизнес-сценарии:

1. Покупка товара
2. Оплата заказа
3. Доставка
4. Управление складом
5. Логистика / возвраты

### Вопросы к бизнесу (Domain First)

- Что приносит деньги? → **Продажа товаров**
- Где ошибка стоит дорого? → **Оплата, доставка, возврат**
- Какие правила нельзя нарушать? → **Сумма заказа = сумма платежей**, **товар нельзя отгрузить без оплаты**
- Где допустима задержка? → **Обновление аналитики / рекомендации**
### Вывод:
- **Core Domain** → Order / Payment / Inventory
- **Supporting** → Customer management / Loyalty
- **Generic** → Auth / Email / Logging


## 2️⃣ Шаг 2 — Определяем Bounded Context

### Примеры контекстов:

| Контекст  | Смысл                         | Команда        | Инварианты                                       |
| --------- | ----------------------------- | -------------- | ------------------------------------------------ |
| Order     | Заказ и его состояние         | Order Team     | Нельзя отгрузить неоплаченный заказ              |
| Payment   | Платёж и обработка транзакций | Payment Team   | Сумма платежа = сумма заказа                     |
| Inventory | Количество на складе          | Inventory Team | Нельзя продать товар с отрицательным остатком    |
| Shipping  | Доставка заказов              | Logistics Team | Нельзя доставить заказ без подтверждённой оплаты |
| Customer  | Данные клиента                | Customer Team  | Email уникален, валидный                         |

💡 **Важно:**

- `Order` в Order Context ≠ `Order` в Payment Context
- Каждая команда работает **своим BC**, используя свой язык и агрегаты

## 3️⃣ Шаг 3 — Определяем агрегаты

### Пример агрегатов в Core Domain

#### Order Context

```text
Aggregate: Order
Root: Order
Entities: OrderItem
Invariants:
- total_price = sum(OrderItem.price * qty)
- cannot ship if not paid
```

#### Payment Context

```text
Aggregate: Payment
Root: Payment
Entities: PaymentTransaction
Invariants:
- payment_status in [Pending, Success, Failed]
- total_payment_amount = order.total_price
```

#### Inventory Context

```text
Aggregate: Stock
Root: Product
Entities: StockItem
Invariants:
- stock_count >= 0
- reserve_stock(order) atomically
```

## 4️⃣ Шаг 4 — Domain Events

В каждом BC события отражают **что произошло**, не что делать:

```text
1) OrderPaid
   
2) OrderShipped
   
3) StockReserved
   
4) PaymentFailed

```

### Пример использования:

- `OrderPaid` → Payment Context публикует событие
- Inventory Context слушает → резервирует товар
- Shipping Context слушает → готовит доставку


## 5️⃣ Шаг 5 — Микросервисы (по Bounded Context)

### Как соотносим:

| BC        | Микросервис       | Основное API                | События                               |
| --------- | ----------------- | --------------------------- | ------------------------------------- |
| Order     | order-service     | createOrder, getOrderStatus | OrderCreated, OrderPaid, OrderShipped |
| Payment   | payment-service   | payOrder, refund            | PaymentSucceeded, PaymentFailed       |
| Inventory | inventory-service | reserveStock, releaseStock  | StockReserved, StockReleased          |
| Shipping  | shipping-service  | shipOrder                   | ShipmentStarted, ShipmentDelivered    |
| Customer  | customer-service  | createCustomer              | CustomerCreated                       |

💡 **Правило:**
- BC = сервис чаще всего, но **не обязательно**.
- Event-driven = интеграция через события, а не синхронные API.

## 6️⃣ Шаг 6 — Примеры Invariants + Eventual Consistency

### Пример: Order + Payment + Inventory

- Order aggregate: нельзя отгрузить, если не оплачен
- Payment aggregate: сумма платежа = сумма заказа
- Inventory aggregate: резервируем stock только после оплаты

> Если что-то пойдет не так, saga / event-driven workflow восстанавливает состояние:
> 
> 1. PaymentFailed → отменяем резерв stock
> 2. StockUnavailable → уведомляем Order, переводим в Pending



## 7️⃣ Шаг 7 — Layering внутри сервиса

### Order Service

```test
Domain Layer:
- Order, OrderItem
- Invariants: cannot ship unpaid
- Domain Events: OrderCreated, OrderPaid

Application Layer:
- orchestrates PaymentService & InventoryService
- handles saga logic

Infrastructure Layer:
- OrderRepository (DB)
- Kafka producer/consumer
- external email service

```



# **1️⃣ Микросервисы и Domain Events**

```mermaid
flowchart LR
    Customer[Customer Service]
    Order[Order Service]
    Payment[Payment Service]
    Inventory[Inventory Service]
    Shipping[Shipping Service]

    Customer -->|CustomerCreated| Order
    Order -->|OrderCreated| Payment
    Payment -->|PaymentSucceeded| Order
    Payment -->|PaymentFailed| Order
    Order -->|OrderPaid| Inventory
    Inventory -->|StockReserved| Shipping
    Shipping -->|OrderShipped| Order
```



**Объяснение схемы:**

- Каждый микросервис соответствует **Bounded Context**.
- События публикуются в **Event Bus** (Kafka, RabbitMQ, NATS…).
- Остальные сервисы подписаны на события и реагируют **асинхронно**.
- Saga/Orchestration управляет сложными сценариями через события, а не прямые вызовы.



# **2️⃣ Пример Saga: оформление заказа**

Допустим, пользователь оформляет заказ:

### Шаги Saga (упрощённый сценарий)

1. **Order Service**: создаём заказ → публикуем `OrderCreated`
    
2. **Payment Service**: слушает `OrderCreated` → инициирует оплату
    
    - успешная оплата → публикуем `PaymentSucceeded`
        
    - неуспешная → публикуем `PaymentFailed`
        
3. **Inventory Service**: слушает `PaymentSucceeded` → резервирует товары
    
    - успешно → `StockReserved`
        
    - неуспешно → `StockReservationFailed`
        
4. **Shipping Service**: слушает `StockReserved` → начинает доставку → `OrderShipped`
    
5. **Order Service**: обновляет статус заказа по событиям

### Шаги с обработкой ошибок

- Если `PaymentFailed` → отменяем заказ, уведомляем пользователя
- Если `StockReservationFailed` → инициируем возврат денег, уведомляем заказ

# **3️⃣ Пошаговая визуализация Saga**

```rust
User ---> [Order Service] ----> OrderCreated
                             |
                             v
                        [Payment Service] ---> PaymentSucceeded ----> Event Bus
                             |                                       |
                             v                                       v
                        PaymentFailed <----------------- (Error handling)
                             |
                             v
                        CancelOrder
                             |
                             v
                        [Inventory Service] ---> StockReserved
                                                |       \
                                                |        \
                                                v         v
                                           StockReservationFailed
```

**Ключевые моменты:**

- Каждое событие = факт произошедшего, **не инструкция что делать**.
- Сервисы реагируют **независимо**, но **согласованно** через события.
- Saga — это просто **оркестрация через события** (или централизованный координатор, если нужен).

# **4️⃣ Event types / Domain Events в интернет-магазине**

|Event|Кем публикуется|Кто слушает|Что делает|
|---|---|---|---|
|OrderCreated|Order Service|Payment, Inventory|Payment инициируется, резерв товара|
|PaymentSucceeded|Payment Service|Order, Inventory|Заказ помечен как оплачен, резерв подтверждён|
|PaymentFailed|Payment Service|Order, Inventory|Заказ отменяется, резерв снимается|
|StockReserved|Inventory Service|Shipping, Order|Начало доставки, заказ готов к отправке|
|StockReservationFailed|Inventory Service|Payment, Order|Возврат денег, уведомление пользователя|
|OrderShipped|Shipping Service|Order|Статус заказа → Shipped|
