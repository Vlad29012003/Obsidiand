

# 🔹 Что такое `MetaData` в SQLAlchemy и зачем она нужна

В SQLAlchemy **`MetaData`** — это объект, который хранит **описание структуры базы данных**:

👉 список таблиц  
👉 их столбцы  
👉 типы данных  
👉 ограничения (PK, FK, UNIQUE и т.д.)  
👉 связи между таблицами

Можно сказать так:

> `MetaData` — это **центральный каталог (registry)** схемы БД внутри SQLAlchemy.


## 📦 Где используется

### 1️⃣ В SQLAlchemy Core

```SQL
from sqlalchemy import MetaData, Table, Column, Integer, String

metadata = MetaData()

users = Table(
    "users",
    metadata,
    Column("id", Integer, primary_key=True),
    Column("name", String)
)
```

Здесь:

- `metadata` знает, что существует таблица `users`
- знает её колонки и типы

### 2️⃣ Создание таблиц через Metadata

`metadata.create_all(engine)`

➡ SQLAlchemy проходит по `metadata` и создаёт **все зарегистрированные таблицы**.


## 🔹 Зачем вообще нужна Metadata

### ✅ 1. Единый источник правды о схеме

SQLAlchemy всегда знает:

- какие таблицы существуют
- как они выглядят