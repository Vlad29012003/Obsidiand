## Invariants (Инварианты)

📌 **Суть**
Бизнес-правила, которые ВСЕГДА должны быть истинными для агрегата — без исключений и без «временно неправильного» состояния.

❌ **Проблема без инвариантов**
- правила разбросаны по разным местам кода
- баги при параллельных запросах (никто не проверяет целостность в одном месте)
- данные оказываются «почти валидны» — вроде похоже на правду, но правило нарушено

✅ **Что решает**
- устойчивость домена — правило нельзя обойти
- предсказуемость поведения системы

🧪 **Пример**

Правило: «сумма заказа не может стать отрицательной» и «нельзя отменить уже отправленный заказ».

❌ Плохо — проверка в application layer, только при создании

```python
class Order:
    status: str
    total: Money

# в application layer
def create_order_use_case(data):
    if data["total"] < 0:
        raise Exception("Сумма не может быть отрицательной")
    order = Order(status="new", total=data["total"])
    repo.save(order)

def apply_discount_use_case(order_id, discount: Money):
    order = repo.get(order_id)
    order.total = order.total - discount   # никто не проверяет, что total не уйдёт в минус
    repo.save(order)
```

Проверка сработала один раз, при создании. При любом следующем изменении (скидка, возврат, корректировка) правило легко нарушить — просто забыли добавить `if` в очередном use case.

✅ Хорошо — инвариант проверяется внутри Aggregate при каждом изменении


```python
class Order:
    status: str
    _total: Money

    def apply_discount(self, discount: Money):
        new_total = self._total - discount
        if new_total.amount < 0:
            raise Exception("Сумма не может стать отрицательной")
        self._total = new_total

    def cancel(self):
        if self.status == "shipped":
            raise Exception("Нельзя отменить отправленный заказ")
        self.status = "cancelled"

# в application layer
def apply_discount_use_case(order_id, discount: Money):
    order = repo.get(order_id)
    order.apply_discount(discount)   # инвариант проверен внутри, невозможно обойти
    repo.save(order)
```

Сколько бы ни появилось новых use case, меняющих `total` или `status`, — им всем придётся идти через методы `Order`, и правило проверится каждый раз, а не «если разработчик не забыл».


⚠️ **Типичная ошибка**
- проверки инварианта вынесены в application layer вместо домена
- проверка только при создании объекта, а не при каждом изменении

🧠 **В реальности**
Инвариант проверяется:
- всегда
- внутри Aggregate
- при каждом изменении, а не только при создании

Пример: «сумма OrderItem не может быть отрицательной» — это должно быть невозможно нарушить в принципе, а не «мы обычно проверяем это в сервисе».

---
См. также: [[00 Domain‑Driven Design (DDD)]] · [[03 Aggregate (Агрегат)]] · [[06 Domain Events]]
