

---

# 🔹 joinedload

### 👉 Загружает связанные данные через **JOIN в одном SQL-запросе**

```SQL
from sqlalchemy.orm import joinedload

session.query(User).options(joinedload(User.orders)).all()
```

SQL примерно такой:

```sql
SELECT *
FROM users
LEFT OUTER JOIN orders ON users.id = orders.user_id;
```

### Особенности:

- Один запрос
- Использует JOIN
- Результат «раздувается» (дублируются строки User)
- SQLAlchemy потом склеивает объекты

### Когда хорошо:

✔ Связь one-to-one  
✔ Связь many-to-one  
✔ Когда связанных строк немного


# 🔹 selectinload

### 👉 Делает **два запроса**

```python
from sqlalchemy.orm import selectinload

session.query(User).options(selectinload(User.orders)).all()
```
SQL примерно:

```sql
SELECT * FROM users;

SELECT * FROM orders
WHERE user_id IN (1, 2, 3, 4);
```

### Особенности:

- 1 запрос к родителям
- 1 дополнительный запрос к детям
- Использует `IN`
- Нет дублирования строк

### Когда хорошо:

✔ One-to-many  
✔ Many-to-many  
✔ Большие коллекции