WITH Запрос


## 1. ✅ **Что такое CTE (`WITH`)**

**CTE (Common Table Expression)** — это временный результатируюший набор данных , к которому можно обращаться в последующих запросах `SELECT`, `UPDATE`, `INSERT`, и т.д.

Выражение с WITH считается "временным"  потому что результат не сохраняеться где либо на постоянной основе в схеме БД действует как временное представление которое существует только на время выполнения запроса.

📌 Пример обычного CTE:

```sql
`WITH recent_orders AS (
   SELECT * FROM orders WHERE created_at > now() - INTERVAL '30 days' ) 
   SELECT * FROM recent_orders WHERE total > 1000;
```
   


"Создай временную таблицу `recent_orders`, потом используй её как обычную таблицу."

- Код становится **читабельнее** (вместо вложенных подзапросов).
- Можно использовать **один и тот же подзапрос несколько раз**.


## 🔁 А что такое `RECURSIVE CTE`?

Это **расширение CTE**, позволяющее делать **рекурсию в SQL**.

## ❗ Почему **без CTE нельзя сделать рекурсию**?

Потому что обычный SQL **не поддерживает самоссылки в подзапросах**.  
Ты **не можешь внутри подзапроса обратиться к самому себе**.

`RECURSIVE CTE` — это **единственный способ** сказать базе:

> «Вот база рекурсии, а теперь повторяй, пока есть данные».

## 📌 Без `WITH RECURSIVE` это просто **невозможно сделать в SQL**.

Ты не можешь написать `SELECT ... FROM ... WHERE parent IN (этот же SELECT)` — это будет бесконечная ссылка, и СУБД не поймёт, как её обработать.



## 💬 **Вопрос на собеседовании:**

**"Что такое `WITH RECURSIVE` в SQL? Приведите пример, где его невозможно заменить обычным `JOIN`."**

### ✅ **Правильный ответ:**

**`WITH RECURSIVE`** — это способ описать **рекурсивный запрос** в SQL, где таблица **ссылается сама на себя** (например, дерево категорий, иерархия сотрудников, маршруты и т.д.).


### 💬 **1. Может ли CTE быть обновляемым?**

🧠 **Ответ:**  
Да, но **не всегда**.

- Если CTE ссылается на одну таблицу **без `DISTINCT`, `GROUP BY`, `JOIN` и т.д.**, то он может быть **обновляемым**:

### 💬 **3. Какое ограничение у `RECURSIVE CTE` по глубине рекурсии?**

🧠 **Ответ:**  
Зависит от СУБД.

- В **PostgreSQL** по умолчанию: `max_recursive_depth = 100`

### 💬 **3. Отличие CTE  # от подзапроса?**

👉 **Подзапрос** — это выражение _внутри_ другого запроса  
👉 **CTE (`WITH`)** — это **именованный временный результат**, объявленный _до_ основного запроса

Можно думать так:

> Подзапрос = анонимная функция  
> CTE = именованная переменная


# ✅ Отличие №1 — Читаемость

Подзапросы быстро превращаются в «лапшу»:

```sql
SELECT *
FROM (
   SELECT *
   FROM (
      SELECT *
      FROM orders
   ) t1
) t2;
```

CTE:
```sql
WITH base AS (
   SELECT * FROM orders
),
filtered AS (
   SELECT * FROM base
)
SELECT * FROM filtered;
```


# ✅ Отличие №2 — Повторное использование

Подзапрос:

```sql
SELECT *
FROM orders o
WHERE o.id IN (
   SELECT order_id FROM order_items
)
AND o.id IN (
   SELECT order_id FROM order_items
);
```

Один и тот же подзапрос выполняется **дважды**.

CTE:
```sql
WITH items AS (
   SELECT order_id FROM order_items
)
SELECT *
FROM orders
WHERE id IN (SELECT order_id FROM items)
AND id IN (SELECT order_id FROM items);

```


# ✅ Рекурсия №3 

Подзапрос **не может ссылаться на себя**:

```sql
SELECT *
FROM (
   SELECT * FROM tree WHERE parent_id IN (???)
) t;
```
❌ Невозможно

А CTE может:

```sql
WITH RECURSIVE tree_cte AS (
   SELECT id, parent_id
   FROM tree
   WHERE parent_id IS NULL

   UNION ALL

   SELECT t.id, t.parent_id
   FROM tree t
   JOIN tree_cte c ON t.parent_id = c.id
)
SELECT * FROM tree_cte;
```



