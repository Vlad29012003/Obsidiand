
**SQL-инъекция** (SQLi) – это уязвимость, позволяющая злоумышленнику вставить вредоносный фрагмент **SQL-кода** в запрос к базе данных.

Атака SQL-инъекции эксплуатирует недостаточную обработку входных данных. Злоумышленник передает в приложение специальную строку, которая изменяет смысл SQL-запроса

# ✅ 1. Использовать параметризованные запросы (prepared statements)

**Никогда не склеивать SQL-строки вручную.**

❌ Плохо:

`query = f"SELECT * FROM users WHERE name = '{username}'"`

✔ Хорошо:

```python
cursor.execute(
    "SELECT * FROM users WHERE name = %s",
    (username,)
)
```

Или в SQLAlchemy:

```python
session.execute(
    text("SELECT * FROM users WHERE name = :name"),
    {"name": username}
)
```

# ✅ 2. Использовать ORM

ORM (SQLAlchemy, Django ORM):

- Генерируют SQL сами
- Используют параметры под капотом

```python
user = session.query(User).filter(User.name == username).first()
```

Практически исключает инъекции.