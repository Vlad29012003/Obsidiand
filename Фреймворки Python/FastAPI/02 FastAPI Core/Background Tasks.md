# Background Tasks

Теги: #fastapi #background #lvl/middle

Подходят только для коротких post-response задач. Это не замена очередям задач.

## Что это такое

`BackgroundTasks` в FastAPI — это механизм, который позволяет **вернуть HTTP-ответ клиенту сразу**, а **после отправки ответа** выполнить какую-то небольшую задачу в фоне.

То есть логика такая:

1. Пришел запрос
2. Ты сделал основную работу
3. Вернул response клиенту
4. **После этого** FastAPI/Starlette запускает фоновую задачу

Это встроенный механизм FastAPI (на самом деле идет из Starlette) для **in-process post-response задач**.


# Когда использовать

## Подходит для **коротких** задач после ответа

Идеальные кейсы:

- запись в лог
- отправка email / уведомления
- запись аудита
- небольшой webhook callback
- очистка временного файла
- обновление кэша
- легкая пост-обработка загруженного файла

### Пример мысли:

> Пользователь создал аккаунт → ответ `201 Created` сразу → письмо “welcome” отправляем уже после ответа.


# Когда НЕ использовать

## Не подходит для:

- долгих CPU-bound задач
- тяжелой обработки файлов/видео
- ML inference на секунды/десятки секунд
- задачи, которые **обязательно** должны выполниться
- задачи с retry / dead-letter / мониторингом
- задачи, которые должны пережить рестарт сервера
- распределенные задачи между несколькими инстансами

### Почему?

Потому что если:

- процесс упал
- контейнер рестартнулся
- worker умер
- деплой перезапустил приложение

— твоя background task **может просто не завершиться**.


# Как это работает под капотом

`BackgroundTasks` приходит из `starlette.background`.  
FastAPI просто удобно прокидывает его через dependency injection.

### Важный принцип:

Фоновая задача **привязывается к response**.

То есть:

- response сформировался
- response отправился клиенту
- **после этого** выполняются tasks

Именно поэтому это называется **post-response task**.  
Starlette docs прямо говорят: task runs **only once the response has been sent**.

# Базовый синтаксис

```python
from fastapi import FastAPI, BackgroundTasks

app = FastAPI()

def write_log(message: str):
    with open("app.log", "a", encoding="utf-8") as f:
        f.write(message + "\n")

@app.post("/users")
async def create_user(background_tasks: BackgroundTasks):
    # основная логика
    user_id = 123

    # фоновая задача
    background_tasks.add_task(write_log, f"user created: {user_id}")

    return {"status": "ok", "user_id": user_id}
```

# Task функция: `def` или `async def`?

Можно **обе**:

- обычная `def`
- асинхронная `async def`

FastAPI/Starlette это поддерживают. FastAPI docs это явно отмечают.

### Когда что лучше:

- если у тебя **синхронная операция** (например, обычный файловый I/O, библиотека без async) → `def`
- если у тебя **асинхронная операция** (`await httpx`, `await asyncio.sleep`, async DB client) → `async def`

# Несколько задач

Можно добавить несколько задач:

```python
from fastapi import FastAPI, BackgroundTasks

app = FastAPI()

def write_log(msg: str):
    print(f"LOG: {msg}")

def send_email(email: str):
    print(f"Send email to {email}")

@app.post("/register")
async def register(email: str, background_tasks: BackgroundTasks):
    background_tasks.add_task(write_log, f"registered: {email}")
    background_tasks.add_task(send_email, email)

    return {"message": "User registered"}
```

## Важный нюанс

Задачи выполняются **по порядку**.

И если **одна из задач упала с exception**, следующие могут **не выполниться**.  
Starlette docs это прямо указывают.


# Очень важный нюанс: это не “настоящий отдельный worker”

Многие думают так:

> “О, background task — значит она где-то отдельно, независимо от запроса, как мини-очередь.”

**Нет.**

Это всё ещё часть lifecycle ответа внутри твоего FastAPI/Starlette приложения.

### Практически это значит:

- это **не отдельный сервис**
- это **не отдельный брокер**
- это **не надежная job system**
- это **не persisted task queue**


# Ограничения (middle-level понимание)

## 1) Если приложение упало — задача может не завершиться

Request -> Response sent -> Background task started -> process crashed

Результат:

- клиент уже получил `200 OK`
- а задача могла **не завершиться**

Это ключевая причина, почему нельзя использовать `BackgroundTasks` для критичных операций.


## 2) При нескольких воркерах нет “общей очереди”

Если ты запускаешь:

```bash
uvicorn app:app --workers 4
```

То у тебя 4 процесса.

Background task будет выполняться **в том worker-е, который обработал конкретный request**.

То есть:

- нет общей централизованной очереди
- нет балансировки background jobs между воркерами
- нет shared state между процессами

## 4) Нет встроенных retry / scheduling / status tracking

У `BackgroundTasks` нет:

- retry
- backoff
- status = pending/running/done/failed
- result backend
- мониторинга
- TTL
- dead letter queue

# Правильный mental model

## Представляй так:

`BackgroundTasks` = **“доделать мелочь после ответа”**

А не:

`BackgroundTasks` = **“система фоновых jobs”**


# Хорошие паттерны использования

## 1) Email / уведомления

```python
def send_welcome_email(email: str):
    # smtp / api call
    ...

@app.post("/signup")
async def signup(email: str, background_tasks: BackgroundTasks):
    # создаем пользователя
    background_tasks.add_task(send_welcome_email, email)
    return {"status": "created"}
```

# Плохие паттерны

## ❌ Нельзя так

### 1) Критичная оплата/финансовая операция

```python
background_tasks.add_task(confirm_payment_with_bank, payment_id)
```

Почему плохо:
- если упадет — деньги/статус разъедутся

### 2) Kafka publish как единственный источник истины

```python
background_tasks.add_task(publish_order_created_event, order_data)
```
Если событие **обязательно** должно улететь — опасно.

### Лучше:

- сначала надежно записать в DB / outbox
- потом отдельный publisher/worker читает и шлет в Kafka

**Для твоего Kafka-контекста это прям супер важно.**