## Domain Events (Доменные события)

📌 **Суть**
Факт того, что произошло что-то важное в домене. Домен говорит: «что произошло», а не «что делать дальше».

**Свойства:**
- ✅ immutable (событие произошло — его нельзя изменить)
- ✅ past tense (названия в прошедшем времени)
- ✅ rich информация (достаточно данных для обработчиков, чтобы не лезть за ними снова)

❌ **Проблема без них**
- сильная связанность между частями системы
- синхронные цепочки вызовов («заказ → сразу дёргаем оплату → сразу дёргаем доставку»)
- сложные, хрупкие зависимости

✅ **Что решает**
- слабую связанность
- реактивные системы (кто хочет — подписался и среагировал)
- масштабируемость — новые обработчики добавляются без изменения источника события

🧪 **Пример**

❌ Плохо — синхронная цепочка вызовов

```python
class OrderService:
    def pay_order(self, order_id):
        order = self.repo.get(order_id)
        order.mark_paid()
        self.repo.save(order)

        self.accounting.create_invoice(order)   # знает про бухгалтерию
        self.delivery.schedule_shipment(order)  # знает про доставку
        self.analytics.track_payment(order)     # знает про аналитику
```

`OrderService` обязан знать обо всех, кому нужно среагировать на оплату. Добавить новый обработчик — значит снова лезть в этот метод.

✅ Хорошо — событие с достаточным контекстом, без знания о подписчиках

```python
@dataclass(frozen=True)
class OrderPaid:
    order_id: str
    amount: Money
    paid_at: datetime
    customer_id: str

class OrderService:
    def pay_order(self, order_id):
        order = self.repo.get(order_id)
        order.mark_paid()
        self.repo.save(order)

        self.event_bus.publish(OrderPaid(
            order_id=order.id,
            amount=order.total,
            paid_at=datetime.now(),
            customer_id=order.customer_id,
        ))
```

`OrderService` публикует факт и не знает, кто на него подпишется. `accounting_handler(event: OrderPaid)`, `delivery_handler(event: OrderPaid)`, `analytics_handler(event: OrderPaid)` регистрируются отдельно и реагируют независимо. В `OrderPaid` уже есть всё нужное (`amount`, `customer_id`) — обработчикам не нужно лезть обратно в `Order`, чтобы дособрать данные.

Добавить новый обработчик (например, отправку SMS) — просто подписать ещё одну функцию на `OrderPaid`, не трогая `OrderService` вообще.


⚠️ **Типичная ошибка**
- Event с логикой внутри названия — например, `SendEmailEvent` (событие описывает факт, а не команду что делать)
- синхронные цепочки вместо реальной подписки на событие

🧠 **В реальности**
`OrderPaid` → бухгалтерия, доставка, аналитика реагируют независимо друг от друга, каждый своим обработчиком, каждый в своё время.

---
См. также: [[00 Domain‑Driven Design (DDD)]] · [[03 Aggregate (Агрегат)]] · [[04 Invariants]] · [[Anti-Corruption Layer (ACL)]]
