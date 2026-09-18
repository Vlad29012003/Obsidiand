
## 🔑 Что такое N+1

- **N+1 запрос** возникает, когда для выборки связанных данных ORM делает один запрос за "основные" объекты, а затем ещё по одному запросу для каждой связанной сущности.

```sql
SELECT * FROM users;          -- 1 запрос
SELECT * FROM orders WHERE user_id=1;  -- N запросов
SELECT * FROM orders WHERE user_id=2;

```
В итоге: **N+1 запросов вместо одного JOIN или batch‑загрузки**.


## Почему возникает

Причина — **lazy loading**

```python
users = session.execute(select(User)).scalars().all()

for user in users:
    print(user.orders)  # каждый раз новый запрос
```



## 📌 В асинхронных ORM

Асинхронность сама по себе проблему не решает — она лишь делает выполнение запросов неблокирующим. Если ORM не оптимизирована, то при `await` на каждой связке мы получаем десятки лишних round‑trip к базе.

итог → сильная деградация под нагрузкой

### Пример с SQLAlchemy Async

```python
async def get_users_with_orders(session: AsyncSession):
    result = await session.execute(select(User))
    users = result.scalars().all()

    # N+1: для каждого пользователя отдельный запрос
    for user in users:
        await session.execute(select(Order).where(Order.user_id == user.id))

```

## 🛠 Способы решения

### 1. **Eager loading (joinedload / selectinload)**

```python
from sqlalchemy.orm import selectinload

result = await session.execute(
    select(User).options(selectinload(User.orders))
)
users = result.scalars().all()

```

- `selectinload` → делает один дополнительный запрос для всех связанных объектов (batch‑загрузка).

```
- 2 запроса (users + orders IN (...))
- оптимальный баланс
```

- `joinedload` → делает JOIN сразу.

```python
select(User).options(joinedload(User.orders))
```
- 1 запрос (JOIN)
- ❗ может дублировать данные


2. **Prefetch_related (Tortoise ORM)**

```python
users = await User.all().prefetch_related("orders")
```
ORM сама оптимизирует загрузку связей.

### 3. **Batch queries**

Вместо цикла — один запрос:
```python
orders = await session.execute(select(Order).where(Order.user_id.in_([u.id for u in users])))
```

### 4. **Repository/UoW контроль**

- Репозиторий может явно указывать, какие связи грузить.
    
- UoW гарантирует, что все данные подгружаются в рамках одной транзакции.

## 📊 Сравнение стратегий

| Подход             | Плюсы                     | Минусы                                        |
| ------------------ | ------------------------- | --------------------------------------------- |
| `joinedload`       | Всё в одном запросе       | Может дублировать данные при множестве связей |
| `selectinload`     | Баланс: меньше дубликатов | Доп. запрос, но один на всю коллекцию         |
| `prefetch_related` | Удобно в Tortoise         | ORM‑специфично                                |
| Цикл (N+1)         | Просто                    | Очень медленно, нагрузка на БД                |

## ⚠️ Важные моменты

- В асинхронных ORM **N+1 особенно болезненен**, потому что каждый `await` — это отдельный сетевой round‑trip.
    
- **Лучше заранее проектировать запросы** с учётом связей.
    
- В тестах можно включать **SQL echo** и проверять количество запросов.