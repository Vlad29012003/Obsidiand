## Aggregate (Агрегат)

📌 **Суть**
Группа связанных Entity и Value Object с одним входом (Aggregate Root), которая рассматривается как единое целое для изменения данных. Инварианты (бизнес-правила) защищаются только внутри агрегата.

❌ **Проблема без Aggregate**
- нарушение инвариантов (бизнес-правил)
- конкурентные баги при параллельных изменениях
- сложно поддерживать целостность данных

✅ **Что решает**
- чёткие транзакционные границы
- защита бизнес-правил в одном месте
- понятные точки изменения данных

🧪 **Пример**
```
Order (root)
 └── OrderItem
```
`OrderItem` нельзя менять напрямую — только через `Order`, потому что именно `Order` проверяет правила (например, «нельзя добавить товар в уже отправленный заказ»).

❌ Плохо — доступ к `OrderItem` в обход root

```python
class Order:
    id: str
    status: str
    items: list[OrderItem]

class OrderItem:
    product_id: str
    quantity: int
    price: Money

# где-то в сервисе
order = repo.get(order_id)
order.items.append(OrderItem(product_id="p1", quantity=2, price=Money(500, "RUB")))
repo.save(order)
```

Ничто не мешает добавить товар в уже отправленный заказ — правило нигде не проверяется, потому что `items` — просто публичный список.

✅ Хорошо — изменение только через Aggregate Root

```python
class Order:
    id: str
    status: str
    _items: list[OrderItem]

    def add_item(self, product_id: str, quantity: int, price: Money):
        if self.status == "shipped":
            raise Exception("Нельзя добавить товар в отправленный заказ")
        self._items.append(OrderItem(product_id, quantity, price))

    def total(self) -> Money:
        return sum(item.price * item.quantity for item in self._items)

class OrderItem:
    product_id: str
    quantity: int
    price: Money

# где-то в сервисе
order = repo.get(order_id)
order.add_item(product_id="p1", quantity=2, price=Money(500, "RUB"))  # инвариант проверен внутри
repo.save(order)
```

`_items` скрыт (не публичный), единственный вход — методы `Order`. Правило «нельзя менять отправленный заказ» физически невозможно обойти, потому что оно всегда проверяется в `add_item()`. Сохраняем и загружаем при этом всегда весь `Order` целиком — это и есть транзакционная граница агрегата.


⚠️ **Типичная ошибка**
- слишком большие агрегаты (пытаются засунуть весь заказ, клиента и историю платежей в один агрегат)
- прямой доступ к внутренним сущностям агрегата в обход root

🧠 **В реальности**
- Одна транзакция = один Aggregate.
- Если нужно изменить два разных Aggregate одновременно — это уже eventual consistency (через события), а не одна транзакция.

---
См. также: [[00 Domain‑Driven Design (DDD)]] · [[01 Entity (Сущность)]] · [[02 Value Object (Объект-значение)]]
