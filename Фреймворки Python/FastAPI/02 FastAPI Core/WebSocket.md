
## Главная идея (самое важное)

> **WebSocket — это отдельный протокол поверх TCP, который после HTTP-handshake превращает обычный HTTP-запрос в постоянное двустороннее соединение.**


В отличие от обычного HTTP:

- **HTTP** → запрос → ответ → соединение (логически) завершено
- **WebSocket** → один handshake → потом **обе стороны могут отправлять сообщения в любой момент**

То есть:

- клиент может отправить сообщение серверу
- сервер может отправить сообщение клиенту **без нового HTTP-запроса**
- соединение **живёт долго**

# Где это нужно

Типичные кейсы:

- **чаты**
- **уведомления в реальном времени**
- **онлайн-статусы**
- **биржевые / live price updates**
- **игры**
- **реaltime dashboards**
- **streaming logs**
- **progress updates для долгих задач**
- **collaborative editing**

# Чем WebSocket отличается от HTTP

## HTTP

- stateless по своей природе
- request/response модель
- сервер не может “сам” написать клиенту без нового запроса
- легко кэшируется / балансируется / логируется
- отлично подходит для CRUD API

## WebSocket

- **stateful connection**
- одно соединение живёт долго
- есть **connection lifecycle**
- сервер должен **держать connection в памяти**
- появляется проблема:
    - кто подключён?
    - кому слать?
    - как чистить disconnect?
    - как масштабировать между процессами?


# Как это работает под капотом

## 1. HTTP Upgrade Handshake

Сначала клиент шлёт обычный HTTP request с заголовками примерно:

- `Upgrade: websocket`
- `Connection: Upgrade`
- `Sec-WebSocket-Key`
- `Sec-WebSocket-Version`

Сервер отвечает:

- `101 Switching Protocols`

После этого соединение **переключается** из HTTP в WebSocket protocol.


## 2. Дальше идут уже WebSocket frames

После upgrade:

- текстовые сообщения
- бинарные сообщения
- ping / pong
- close frames

То есть это уже **не HTTP body**, а отдельный frame-based протокол.


# Важный architectural insight

> **WebSocket endpoint — это не “ещё один HTTP endpoint”.**


Это:

- другой тип transport
- другой lifecycle
- другая модель ошибок
- другая модель auth
- другая модель масштабирования

# WebSocket в FastAPI

FastAPI использует Starlette WebSocket API.

Основные сущности:

- `WebSocket`
- `@app.websocket(...)`
- `await websocket.accept()`
- `await websocket.receive_text()`
- `await websocket.send_text()`
- `WebSocketDisconnect`

# Базовый пример

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

app = FastAPI()

@app.websocket("/ws")
async def websocket_endpoint(websocket: WebSocket):
    await websocket.accept()

    try:
        while True:
            data = await websocket.receive_text()
            await websocket.send_text(f"echo: {data}")
    except WebSocketDisconnect:
        print("Client disconnected")
```

# Что здесь происходит

## `@app.websocket("/ws")`

Это **не HTTP route**, а отдельный websocket route.


## `await websocket.accept()`

До этого момента соединение ещё **не принято**.

- если не вызвать `accept()`, общение не начнётся
- можно **не принять** соединение (например, auth failed)

## `await websocket.receive_text()`

Ждёт следующее сообщение.

Если клиент отключился:

- выбросится `WebSocketDisconnect`


## `await websocket.send_text(...)`

Отправляет сообщение клиенту.

Есть ещё:

- `send_json()`
- `send_bytes()`


# Почему `while True` — это норма

Для HTTP endpoint ты возвращаешь ответ и выходишь.

Для WebSocket endpoint:

- ты обычно **входишь в цикл**
- пока соединение живо — читаешь / пишешь
- при disconnect — выходишь

То есть WebSocket handler — это **долгоживущая корутина**.



# Очень важная разница с обычным FastAPI endpoint

## HTTP endpoint

```python
@app.get("/users")
async def get_users():
    return {"ok": True}
```

- вызвался
- вернул ответ
- завершился

## WebSocket endpoint

```python
@app.websocket("/ws")
async def ws(websocket: WebSocket):
    await websocket.accept()
    while True:
        ...
```

- вызвался
- **может жить минуты / часы**
- держит:
    - память
    - сокет
    - state
    - иногда фоновые таски


# API WebSocket объекта

## `accept()`

```python
await websocket.accept()
```

Принимает handshake.

Можно указать subprotocol:

```python
await websocket.accept(subprotocol="chat.v1")
```

## `receive_text()`

```python
msg = await websocket.receive_text()
```
Получает текст.


## `receive_bytes()`

```python
data = await websocket.receive_bytes()
```
Для бинарных payload.

## `receive_json()`

```python
data = await websocket.receive_json()
```
Удобно, если клиент шлёт JSON.

## `send_text()`

```python
await websocket.send_text("hello")
```


## `send_bytes()`

```python
await websocket.send_bytes(b"hello")
```

## `send_json()`

```python
await websocket.send_json({"type": "ping"})
```

## `close()`

```python
await websocket.close(code=1000)
```
Закрывает соединение.

# Close codes — очень полезно знать

Некоторые полезные коды:

- `1000` — normal closure
- `1001` — going away
- `1008` — policy violation (часто удобно для auth/validation)
- `1011` — internal error

# Как передавать данные: текст vs JSON

В реальных проектах почти всегда лучше не слать “голый текст”, а сделать **message envelope**.

Пример:

```json
{
  "type": "chat.message",
  "payload": {
    "text": "hello"
  }
}
```


# Dependency Injection в WebSocket


FastAPI умеет использовать:

- `Depends`
- `Query`
- `Cookie`
- `Header`
- `Path`

в websocket endpoint тоже.

```python
from fastapi import FastAPI, WebSocket, Depends, Query

app = FastAPI()

async def get_token(token: str = Query(...)):
    return token

@app.websocket("/ws")
async def ws(websocket: WebSocket, token: str = Depends(get_token)):
    if token != "secret":
        await websocket.close(code=1008)
        return

    await websocket.accept()
    await websocket.send_text("connected")
```


# Самый важный момент про auth в WebSocket

> **WebSocket не использует обычную модель “Bearer token в каждом запросе”.**

Потому что запрос по сути один (handshake), а дальше уже frames.


Обычно токен передают через:

- **query params** (`/ws?token=...`)
- **cookies** (если браузер)
- **headers** (не всегда удобно из браузера)
- **subprotocol** (реже)
- initial auth message после connect (тоже бывает)


# Браузерный нюанс (очень важный)

В браузере JS `WebSocket` API **не даёт нормально кастомно прокинуть любые headers** как в `fetch`.

То есть вот так нельзя удобно:

```JavaScript
new WebSocket(url, { headers: { Authorization: "Bearer ..." } })
```

Поэтому в браузере часто используют:

- **cookie-based auth**
- **query token**
- initial auth message после connect

Это **очень частый interview / production nuance**.


# Connection Manager — базовый паттерн

Для чатов / broadcast почти всегда делают менеджер соединений.

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

app = FastAPI()

class ConnectionManager:
    def __init__(self):
        self.active_connections: list[WebSocket] = []

    async def connect(self, websocket: WebSocket):
        await websocket.accept()
        self.active_connections.append(websocket)

    def disconnect(self, websocket: WebSocket):
        if websocket in self.active_connections:
            self.active_connections.remove(websocket)

    async def send_personal_message(self, message: str, websocket: WebSocket):
        await websocket.send_text(message)

    async def broadcast(self, message: str):
        dead_connections = []

        for connection in self.active_connections:
            try:
                await connection.send_text(message)
            except Exception:
                dead_connections.append(connection)

        for connection in dead_connections:
            self.disconnect(connection)

manager = ConnectionManager()

@app.websocket("/ws")
async def websocket_endpoint(websocket: WebSocket):
    await manager.connect(websocket)

    try:
        while True:
            data = await websocket.receive_text()
            await manager.broadcast(f"Client says: {data}")
    except WebSocketDisconnect:
        manager.disconnect(websocket)
```

# Почему это уже только “начало”

Этот менеджер:

- работает **только в памяти**
- работает **только внутри одного процесса**
- ломается при:
    - нескольких workers
    - нескольких pod’ах
    - рестарте приложения


> **In-memory connection manager = локальный registry соединений, а не глобальная система realtime messaging.**

Если у тебя:

```bash
uvicorn app:app --workers 4
```

то будет:

- 4 процесса
- у каждого **свой** `active_connections`
- broadcast из worker #1 **не увидит** клиентов на worker #2

## Почему WebSocket плохо масштабируется “наивно”

Потому что connection привязан к конкретному process / instance.

Если у тебя:

- 3 инстанса приложения
- load balancer
- 1000 клиентов

то:

- каждый клиент сидит на **своём инстансе**
- локальная память знает только “своих”

Значит:

- глобальный broadcast не работает без внешнего broker
- presence (кто online) не работает без shared store
- rooms не работают корректно без shared state

# Решение: Pub/Sub через Redis / NATS / Kafka (реже для realtime)

Обычно делают так:

- WebSocket соединения держатся локально на каждом instance
- глобальные события идут через **Redis Pub/Sub**
- каждый instance подписан на каналы
- при событии instance рассылает своим локальным клиентам

# Архитектура production realtime

## Схема

- Client A → instance 1
- Client B → instance 2
- Client C → instance 3

Если A отправил сообщение:

1. instance 1 принимает message
2. пишет событие в **Redis Pub/Sub channel**
3. все instances получают это событие
4. каждый instance рассылает его **своим локальным websocket connections**

И вот тогда broadcast реально становится глобальным.


# Rooms / Channels / Topics

Очень частый production-паттерн:

- чат-комнаты
- каналы по тикеру (`BTCUSDT`)
- комнаты по пользователю
- комнаты по проекту / документу

# Но на production rooms должны быть 2 уровня

## 1. Local room membership

На конкретном инстансе:

- какие локальные websocket подключены к room `room-123`

## 2. Global event bus

Через Redis/NATS:

- событие “в room-123 пришло сообщение”



> **Backpressure — это ситуация, когда клиент не успевает читать сообщения так быстро, как сервер их отправляет.**

Например:

- сервер генерирует 1000 msg/sec
- клиент / сеть / браузер успевает читать только 100 msg/sec

Что происходит:

- буферы растут
- память растёт
- latency растёт
- connection может умереть
- весь event loop может начать страдать

# Почему это опасно

Наивный код:

```python
for conn in connections:
    await conn.send_json(huge_message)
```

Если один клиент медленный:

- `await send_json()` может тормозить
- **весь broadcast loop** может тормозить
- один slow consumer начинает влиять на всех

# Правильный подход: per-connection sender queue

Идея:

- на каждое соединение есть `asyncio.Queue`
- producer кладёт сообщения в queue
- отдельная sender-task читает queue и отправляет в socket
- если queue переполнена:
    - дропаем старые сообщения
    - disconnect slow client
    - coalesce updates

# Пример архитектуры per-connection queue

```python
import asyncio
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

app = FastAPI()

class ClientConnection:
    def __init__(self, websocket: WebSocket):
        self.websocket = websocket
        self.queue = asyncio.Queue(maxsize=100)
        self.sender_task = None

    async def start(self):
        await self.websocket.accept()
        self.sender_task = asyncio.create_task(self.sender_loop())

    async def sender_loop(self):
        try:
            while True:
                message = await self.queue.get()
                await self.websocket.send_json(message)
        except Exception:
            pass

    async def send(self, message: dict):
        if self.queue.full():
            # стратегия: disconnect slow client
            await self.websocket.close(code=1011)
            raise RuntimeError("Slow consumer")
        await self.queue.put(message)

    async def close(self):
        if self.sender_task:
            self.sender_task.cancel()
        await self.websocket.close()
```

# Почему это лучше

Потому что:

- producer не блокируется напрямую на сокете
- slow client изолирован
- можно контролировать:
    - max queue size
    - drop policy
    - disconnect policy
    - batching


# Read loop и write loop лучше разделять

Очень сильный architectural паттерн.

## Плохо

Один цикл и читает, и пишет всё подряд.

## Лучше

- **reader task** → читает входящие сообщения
- **writer task** → отправляет исходящие
- **coordinator / supervisor** → управляет жизненным циклом

Почему:

- проще cancellation
- проще backpressure
- проще graceful shutdown
- проще error handling
- легче внедрять heartbeat

# Правильная mental model для WebSocket handler

У тебя обычно есть:

- **connection setup**
- **auth / subscribe**
- **reader loop**
- **writer loop**
- **heartbeat**
- **cleanup**
- **unregister from manager**
- **cancel child tasks**


# Частая ошибка #1 — забыли cleanup

```python
manager.active_connections.append(websocket)
```

но при disconnect не удалили.

Итог:

- memory leak
- попытки слать в мёртвые сокеты
- рост ошибок

# Частая ошибка #2 — broad `except Exception: pass`

Плохо:

```python
try:
    ...
except Exception:
    pass
```

Почему:

- ты проглатываешь реальные баги
- не понимаешь, где умерла логика
- сложно дебажить production

Лучше:

- отдельно `WebSocketDisconnect`
- отдельно `asyncio.CancelledError`
- отдельно логировать unexpected exceptions


# Частая ошибка #3 — делать тяжёлую бизнес-логику прямо в receive loop

Плохо:

```python
while True:
    msg = await websocket.receive_json()
    result = await heavy_db_pipeline(msg)
    await websocket.send_json(result)
```

Почему плохо:

- receive loop блокируется
- heartbeat может не работать
- клиент перестаёт нормально обслуживаться
- при burst-сообщениях latency растёт

Лучше:

- быстро валидировать
- положить в internal queue / dispatch
- ответ слать асинхронно
- отделять transport слой от domain logic


# Частая ошибка #4 — считать WebSocket “надежной очередью”

WebSocket **не** message broker.

Он не гарантирует:

- durable delivery
- replay
- exactly once
- at least once на уровне бизнес-событий

Если нужно надёжно:

- используй broker (Kafka / Rabbit / NATS / Redis streams)
- а WebSocket — это **delivery channel к клиенту**

# WebSocket и Pydantic

Очень полезный паттерн — валидировать входящие сообщения через Pydantic.

## Пример

```python
from typing import Literal
from pydantic import BaseModel

class PingMessage(BaseModel):
    type: Literal["ping"]

class ChatPayload(BaseModel):
    text: str

class ChatMessage(BaseModel):
    type: Literal["chat.message"]
    payload: ChatPayload
```

Но тут есть нюанс:

- у тебя обычно **несколько типов сообщений**
- значит нужен:
    - ручной dispatcher
    - discriminated unions (если хочешь красиво)
    - envelope + type routing

# Хороший паттерн: transport envelope + domain handlers

```python
{
  "type": "chat.message",
  "request_id": "abc-123",
  "payload": {...}
}
```

Поля, которые реально полезны:

- `type`
- `payload`
- `request_id`
- `timestamp`
- `version`
- `auth/session context` (обычно не в сообщении, а в connection state)

# Subscriptions вместо “просто чата”

Очень зрелый паттерн для realtime систем:

Не просто “слать всё всем”, а:

- client → `subscribe(topic)`
- client → `unsubscribe(topic)`
- server tracks subscriptions
- server sends only relevant events

Это уже ближе к:

- live market data
- notifications
- dashboards
- event streams

# Dependency Injection + auth context

Хороший стиль:

- на этапе connect достать токен
- верифицировать
- положить user context
- дальше handler уже работает с `websocket.state.user`


# WebSocket и middleware — важный нюанс

> **Не всё HTTP middleware поведение переносится на WebSocket 1-в-1.**


Потому что:

- handshake — HTTP/ASGI phase
- дальше — уже websocket events
- middleware, которое ожидает request/response lifecycle, может вести себя иначе

Особенно аккуратно с:

- body-reading middleware
- auth middleware
- logging middleware
- exception middleware

# ASGI mental model 

Для WebSocket ASGI scope будет:

- `scope["type"] == "websocket"`

А события примерно такие:

- `websocket.connect`
- `websocket.receive`
- `websocket.send`
- `websocket.disconnect`

То есть это **другой event stream**, не как `http.request/http.response`.

Это очень сильное понимание для senior trajectory.


# CORS и WebSocket

Очень частый подвох:

> **CORS middleware не работает для WebSocket так же, как для обычного fetch/XHR.**

Браузер WebSocket использует `Origin`, но это **не тот же CORS flow**, что с preflight.

Что важно делать:

- проверять `Origin` вручную (или через proxy / server config)
- не надеяться, что `CORSMiddleware` полностью защитит WS

Пример:

```python
ALLOWED_ORIGINS = {
    "https://myapp.com",
}

@app.websocket("/ws")
async def ws(websocket: WebSocket):
    origin = websocket.headers.get("origin")

    if origin not in ALLOWED_ORIGINS:
        await websocket.close(code=1008)
        return

    await websocket.accept()
```

# Reverse proxy / Nginx / ingress — частые проблемы

WebSocket часто ломается не в FastAPI, а в infra.

Нужно:

- поддержка `Upgrade`
- поддержка `Connection: upgrade`
- корректные timeout
- sticky sessions (иногда)
- long-lived connections allowed

Если прокси настроен плохо:

- handshake не проходит
- соединение отваливается через 60 сек
- idle timeout убивает connection


# Graceful shutdown — очень важная production тема

Когда приложение останавливается:

- нельзя просто убить процесс
- иначе клиенты отвалятся хаотично

Лучше:

1. перестать принимать новые connections
2. отправить текущим клиентам сообщение типа:
    - `server.shutdown`
3. закрыть соединения осмысленно
4. дать время на cleanup
5. завершить процесс


# WebSocket и observability

 очень желательно иметь метрики:

- количество активных соединений
- connections opened/sec
- connections closed/sec
- close codes
- messages in/sec
- messages out/sec
- send latency
- queue size per connection
- dropped messages
- auth failures
- room sizes
- subscription counts

Если этого нет — production realtime будет больно дебажить.


# Что логировать

Минимум:

- connect
- disconnect
- user_id / session_id
- room_id / subscriptions
- close code
- auth fail
- unexpected exceptions
- queue overflow / slow consumer disconnect

Но:

- не логируй каждый message body без необходимости
- можно утонуть в логах + утечка sensitive data

# Security для WebSocket

## 1. Auth

- cookie / query token / initial auth message
- токен должен валидироваться
- при long-lived session подумай:
    - что делать, если токен истёк во время открытого соединения?

Стратегии:

- проверять только при connect
- периодически re-auth
- закрывать при token expiry event

## 2. Origin check

Особенно для браузеров.


## 3. Rate limiting

Опасно:

- клиент может заспамить frames

Нужно:

- limit messages/sec per connection
- max payload size
- max subscriptions
- max concurrent connections per user/IP

## Input validation

Не доверяй:

- `type`
- `payload`
- message size
- subscribe topic

# Rate limit пример (концептуально)

- не обязательно в handler вручную
- можно на уровне app protocol

Например:

- не больше 20 msg/sec
- burst 50
- превышение → warning → disconnect


# WebSocket ≠ background jobs

Очень важное понимание.

Если через WebSocket запускаешь “тяжёлую задачу”:

- **не держи всю задачу внутри handler**
- лучше:
    - HTTP / WS message → enqueue task
    - task обрабатывается worker’ом
    - progress events публикуются через Redis / broker
    - WS connection получает updates

То есть:

- WebSocket = **transport for live updates**
- Broker/worker = **real execution**


# Когда WebSocket НЕ нужен

Очень зрелый вопрос.

WebSocket не нужен, если:

- данные обновляются редко
- хватает polling раз в 5–30 секунд
- нужен простой CRUD
- infra не готова к long-lived connections
- нужно только server → client обновление (иногда **SSE** лучше)


# WebSocket vs SSE

## WebSocket

- full duplex
- client ↔ server
- сложнее infra
- stateful
- подходит для interactive realtime

## SSE (Server-Sent Events)

- только server → client
- поверх обычного HTTP
- проще проксировать
- проще auth / retry
- часто достаточно для:
    - notifications
    - progress stream
    - dashboards
    - log tailing (иногда)

> Если клиенту не нужно писать серверу часто — **SSE иногда лучше и проще**.


# Практический production checklist

Если делаешь WS “по-взрослому”, проверь:

- [ ]  есть auth strategy
- [ ]  есть origin check
- [ ]  есть structured message protocol (`type`, `payload`, `request_id`)
- [ ]  есть cleanup в `finally`
- [ ]  нет in-memory assumptions для multi-worker deployment
- [ ]  есть external pub/sub для broadcast
- [ ]  есть backpressure strategy
- [ ]  есть heartbeat + timeout
- [ ]  есть rate limits
- [ ]  есть max payload size
- [ ]  есть observability / metrics
- [ ]  reverse proxy настроен для upgrade и timeout
- [ ]  продумано graceful shutdown
- [ ]  transport отделён от business logic




# Самые частые вопросы на собесе / review

---

## 1. Почему WebSocket сложно масштабировать?

Потому что:

- connection state живёт в памяти конкретного процесса/инстанса
- broadcast / rooms / presence требуют shared state или pub/sub

---

## 2. Почему `--workers > 1` ломает in-memory broadcast?

Потому что:

- каждый worker = отдельный процесс
- у каждого свой список connections
- память не общая

---

## 3. Как сделать broadcast между несколькими инстансами?

- Redis Pub/Sub / NATS
- каждый instance подписывается
- событие приходит всем
- каждый шлёт своим локальным клиентам

---

## 4. Как авторизовать WebSocket в браузере?

- cookie
- query param token
- initial auth message

Потому что обычные кастомные headers в browser WebSocket API неудобны/ограничены.

---

## 5. Почему `CORSMiddleware` недостаточен?

Потому что WebSocket handshake и browser-origin model отличаются от обычного CORS/preflight.  
Нужно отдельно проверять `Origin`.

---

## 6. Что делать с медленным клиентом?

- per-connection queue
- bounded queue
- drop / batch / disconnect slow consumer

# Как правильно мыслить в FastAPI

## Не так:

- “сейчас сделаю endpoint, который просто держит сокет”

## А так:

- transport protocol
- connection lifecycle
- message protocol
- auth model
- subscription model
- scaling model
- failure model
- cleanup model