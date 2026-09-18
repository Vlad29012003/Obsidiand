
# Connection Pooling

Теги: #fastapi #sqlalchemy #db #lvl/advanced

## Что это
Connection Pool — это пул (набор) заранее открытых соединений к БД, которые переиспользуются вместо создания нового соединения на каждый запрос.

## Зачем нужен
Создание соединения к БД — дорогая операция:
- TCP handshake
- auth
- setup session

Pooling:
- уменьшает latency
- снижает нагрузку на БД
- стабилизирует систему под нагрузкой

## Как работает
1. Приложение берет connection из пула
2. Выполняет запрос
3. Возвращает connection обратно в пул

## Основные параметры (SQLAlchemy)
- `pool_size` — сколько постоянных соединений
- `max_overflow` — сколько можно создать сверх pool_size
- `pool_timeout` — сколько ждать connection
- `pool_recycle` — время жизни connection (важно для idle disconnect)

## Важный момент (FastAPI + workers)
Каждый worker имеет **свой собственный пул**.

👉 Итог:

total_connections = workers * (pool_size + max_overflow)

```
Если не учитывать это:
- можно убить БД по лимиту соединений

## Пример
```

uvicorn app:app --workers 4  
pool_size=10  
max_overflow=5

=> 4 * (10 + 5) = 60 connections


## Типичные ошибки
- ❌ Слишком большой pool → DB connection limit exceeded
- ❌ Слишком маленький pool → очередь и latency
- ❌ Игнорирование workers
- ❌ Нет pool_recycle → отваливаются idle connections
- ❌ Создание engine на каждый запрос (нет pooling вообще)

## Best practice
- считать connections от:
  - workers
  - нагрузки
  - лимита БД
- обычно:
  - pool_size: 5–20
  - max_overflow: 0–10
- использовать один engine на приложение (singleton)

## Когда это особенно важно
- highload API
- микросервисы
- burst traffic



## Типы pooling (концептуально)

- Session pooling  
  connection закрепляется за клиентом на время сессии  

- Transaction pooling  
  connection выдается только на время транзакции (после — возвращается в пул)  

- Statement pooling  
  connection на один запрос (редко используется)