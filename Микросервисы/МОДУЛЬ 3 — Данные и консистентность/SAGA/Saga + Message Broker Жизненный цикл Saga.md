
Возьмём типовой кейс: **создание заказа**

Сервисы:

- Order Service
- Payment Service
- Inventory Service
- Message Broker (Kafka / RabbitMQ)

## 1️⃣ Как начинается Saga

Пользователь делает:
```bash
POST /orders
```
Order Service:

- создаёт `order_id`
- сохраняет `Order(status=CREATED)`
- публикует **Command**:

```
StartPayment { orderId, sagaId }
```
⚠️ Это **не событие**, а команда конкретному сервису.

## 2️⃣ Payment Service получает команду

Payment Service (consumer):

1. Проверяет `sagaId / paymentId`  
    → **идемпотентность**
    
2. Если уже было — возвращает прошлый результат
3. Если нет:
    - списывает деньги (локальная транзакция)
    - сохраняет payment
    - публикует **Event**:

```
PaymentCompleted { orderId, sagaId }
```
Если упал — брокер сделает **retry**

## 3️⃣ Retry в действии

Если Payment Service временно недоступен:
Broker:
```ruby
deliver StartPayment
fail
retry (exponential backoff + jitter)
retry
retry
```
👉 Благодаря идемпотентности повтор безопасен.

## 4️⃣ Inventory Service получает событие

Он подписан на:
`PaymentCompleted`

Дальше:

1. Проверяет `sagaId`
2. Пытается зарезервировать товар
3. Если получилось → публикует:

`StockReserved`

Если нет → публикует:

`StockReservationFailed`

## 5️⃣ Saga fork: успех или ошибка

### 🟢 Успех
```scss
StockReserved
  ↓
OrderService → Order(status=CONFIRMED)
```
Saga завершена.


### 🔴 Ошибка

```makefile
StockReservationFailed
  ↓
OrderService → запускает компенсацию
  ↓
Publish: RefundPayment

```

## 6️⃣ Компенсация — тоже через брокер

Payment Service получает:
```
RefundPayment { paymentId, sagaId }
```

Он:

- проверяет идемпотентность
- если refund уже был — OK
- если нет — делает возврат
- публикует:

```nginx
PaymentRefunded
```

## 7️⃣ Где здесь DLQ

Представим:
- Payment Service падает из-за бага
- retry исчерпаны

Тогда сообщение:
```nginx
RefundPayment
```

попадает в **DLQ**.

Это значит:
- Saga застряла
- нужна ручная разборка
- данные не потеряны


## 8️⃣ Где живёт состояние Saga

Обычно:

- в Order Service
- или в Saga Orchestrator

Там хранится:

```lua
sagaId
currentStep
status
```

И он:
- решает, что делать дальше
- слушает события
- запускает компенсации

## 9️⃣ Что делает Broker во всей этой системе

Он:

- гарантирует **at-least-once delivery**
- делает **retry**
- может иметь **DLQ**
- изолирует сервисы друг от друга

👉 Broker — это **нервная система Saga**

# 🧠 Почему это работает

| Компонент   | Роль                |
| ----------- | ------------------- |
| EDA         | асинхронность       |
| Broker      | доставка            |
| Saga        | бизнес-процесс      |
| Idempotency | защита от дублей    |
| Retry       | устойчивость        |
| DLQ         | спасение при фейлах |

# ❌ Как выглядит плохая Saga

- REST между сервисами
- синхронные вызовы
- нет идемпотентности
- retry без лимитов
- нет DLQ

= **распределённый монолит**