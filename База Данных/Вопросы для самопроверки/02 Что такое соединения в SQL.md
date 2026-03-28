
**JOIN** — это операция, которая позволяет **объединять строки из двух (или более) таблиц** на основе логического условия.

JOIN нужен, чтобы собрать данные, которые логически связаны, но физически лежат в разных таблицах.


## 🧠 Зачем нужны JOIN

Допустим, есть таблицы:

**users**

```bash
id | name
1  | Anton
2  | Alia
```

**orders**

```bash
id | user_id | total
1  | 1       | 500
2  | 1       | 200
3  | 2       | 900
```

Чтобы получить:
```nginx
Anton | 500
Anton | 200
Alia  | 900
```


# 🔹 Основные типы соединений

---

## ✅ INNER JOIN (внутреннее соединение)

Возвращает **только совпадающие строки**.

```sql
SELECT *
FROM users
INNER JOIN orders ON users.id = orders.user_id;
```
Если у пользователя нет заказов — он не попадёт в результат.


## ✅ LEFT JOIN (левое внешнее)

Возвращает:

- Все строки из **левой таблицы**
- И совпадения из правой
- Если совпадений нет → `NULL`

```sql
SELECT *
FROM users
LEFT JOIN orders ON users.id = orders.user_id;
```

## ✅ RIGHT JOIN (правое внешнее)

То же самое, но приоритет у правой таблицы.

```sql
SELECT *
FROM users
RIGHT JOIN orders ON users.id = orders.user_id;
```

## ✅ FULL JOIN (полное внешнее)

Возвращает все строки из обеих таблиц.

```sql
SELECT *
FROM users
FULL JOIN orders ON users.id = orders.user_id;
```

## ✅ CROSS JOIN (декартово произведение)

Каждая строка первой таблицы соединяется с каждой строкой второй.

```sql
SELECT *
FROM users
CROSS JOIN orders;
```

Если 5 пользователей и 10 заказов → 50 строк.