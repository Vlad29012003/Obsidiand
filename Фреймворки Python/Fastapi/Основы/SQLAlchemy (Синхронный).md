
## **create_engine**

Создаёт "движок" - объект, который управляет подключением к базе данных.

```python
engine = create_engine("postgresql://user:password@localhost/dbname") # или для SQLite engine = create_engine("sqlite:///./database.db")
```

Движок:
- Управляет пулом соединений с БД
- Не создаёт соединение сразу (lazy initialization)
- Переиспользуется для всех операций с БД


## **declarative_base**

Создаёт базовый класс для всех ваших моделей (таблиц).

```python
Base = declarative_base() 
class User(Base): 
    __tablename__ = "users" 
    id = Column(Integer, primary_key=True) 
    name = Column(String)
```

Base:
- Содержит метаданные о всех таблицах
- Позволяет создавать таблицы через `Base.metadata.create_all(engine)`
- Все модели наследуются от него


## **sessionmaker**

Фабрика для создания сессий - объектов для выполнения операций с БД.

```python
SessionLocal = sessionmaker(bind=engine, autocommit=False, autoflush=False) 

# Использование session = SessionLocal() user = session.query(User).first() session.close()
```

Session:
- Управляет транзакциями
- Отслеживает изменения объектов
- Синхронизирует изменения с БД

**Типичная структура:**

```python
# 1. Создаём движок
engine = create_engine("sqlite:///./app.db")

# 2. Создаём базовый класс для моделей
Base = declarative_base()

# 3. Создаём фабрику сессий
SessionLocal = sessionmaker(bind=engine)
```