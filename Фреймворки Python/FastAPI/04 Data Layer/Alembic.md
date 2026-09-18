
Отличный вопрос ⚡ — Alembic это стандартный инструмент для управления миграциями в SQLAlchemy‑проектах.

## 🔧 Как работает Alembic

1. **Инициализация проекта**

```python
alembic init alembic
```

Создаётся папка `alembic/` с конфигом и шаблоном миграций, плюс файл `alembic.ini`.

**Настройка подключения** В `alembic.ini` указываем строку подключения к БД:

```python
sqlalchemy.url = sqlite:///example.db
```
- или через переменные окружения.

**Автогенерация миграций** Alembic умеет сравнивать текущее состояние моделей SQLAlchemy и базы:
```python
alembic revision --autogenerate -m "create users and orders tables"
```
В папке `alembic/versions/` появится файл миграции с SQL‑операциями.

Применение миграций

```python
alembic upgrade head
```
Применяет все миграции до последней версии (`head`).


Откат миграций
```python
alembic downgrade -1
```
Возврат на одну версию назад. Можно указать конкретный revision ID.


## 📂 Структура миграции

Пример файла в `alembic/versions/`:

```python
from alembic import op
import sqlalchemy as sa

# ID ревизии
revision = "1234567890ab"
down_revision = None
branch_labels = None
depends_on = None

def upgrade():
    op.create_table(
        "users",
        sa.Column("id", sa.Integer, primary_key=True),
        sa.Column("name", sa.String(50)),
        sa.Column("email", sa.String(100)),
    )

def downgrade():
    op.drop_table("users")
```

## 🧠 Основные команды

- `alembic revision -m "msg"` → создать пустую миграцию
    
- `alembic revision --autogenerate -m "msg"` → автогенерация на основе моделей
    
- `alembic upgrade head` → применить все миграции
    
- `alembic downgrade base` → откатить до начального состояния
    
- `alembic history` → список миграций
    
- `alembic current` → текущая версия БД


## 📌 Важные моменты

- Alembic хранит историю миграций в служебной таблице `alembic_version`.
    
- Автогенерация работает только если модели описаны корректно (например, через `DeclarativeBase`).
    
- Иногда миграции нужно править вручную (сложные изменения, кастомные SQL).
    
- Хорошая практика — всегда проверять автогенерированные миграции перед применением.