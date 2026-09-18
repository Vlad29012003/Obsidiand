---
tags:
  - system-design
  - redis
  - backend
  - interview
  - python
date: 2026-05-25
---

# Rate Limiting — Distributed Systems

> Задача с собеседования: на приложение начали приходить боты, нужно сделать rate limiter.

---

## 1. На каком уровне реализовывать?

### Уровень приложения (Django / FastAPI middleware)
**Минусы:**
- Каждый инстанс считает лимиты **независимо** → при 4 инстансах пользователь может сделать `limit × 4` запросов
- Занимает CPU и память приложения
- При рестарте — счётчики сбрасываются

### Уровень reverse proxy (Nginx, Traefik, Cloudflare)
- ✅ Запрос не доходит до приложения — дёшево
- ❌ Грубый инструмент, сложнее кастомизировать логику

### Уровень Redis (централизованный) ✅ правильный ответ

```
[Client] → [Load Balancer] → [Instance 1] ↘
                           → [Instance 2] → [Redis] ← единый счётчик
                           → [Instance 3] ↗
                           → [Instance 4] ↗
```

Все инстансы смотрят в **один Redis** — счётчик честный.

---

## 2. Идентификация пользователя

### IP адрес — проблемы
- **NAT / корпоративные сети** — сотни людей за одним IP → заблокируешь весь офис
- **IPv6** — у одного пользователя целый `/64` префикс (2⁶⁴ адресов), можно менять адрес при каждом запросе
- **VPN / прокси** — IP меняется тривиально

### Что использовать

| Идентификатор     | Плюсы                          | Минусы                |
| ----------------- | ------------------------------ | --------------------- |
| `X-Forwarded-For` | реальный IP за балансировщиком | подделывается         |
| Session / JWT     | точно один юзер                | только авторизованные |
| API Key           | надёжно для B2B                | нужна выдача ключей   |
| Fingerprint       | работает анонимно              | коллизии              |
| **Комбинация**    | гибко                          | сложнее               |

**Для анонимных:** берём IP, но лимит делаем мягче + для IPv4 смотрим на `/24` подсеть, для IPv6 — на `/48` или `/56` префикс.

---

## 3. Алгоритмы

| Алгоритм       | Суть                        | Плюсы          | Минусы              |
| -------------- | --------------------------- | -------------- | ------------------- |
| Fixed Window   | `INCR` + `EXPIRE`           | простой        | баг на границе окна |
| Sliding Window | `ZADD` + `ZREMRANGEBYSCORE` | честный        | дороже в Redis      |
| Token Bucket   | токены накапливаются        | разрешён burst | сложнее             |
| Leaky Bucket   | сглаживает поток            | равномерность  | очередь             |

**На практике чаще всего:** Sliding Window или Fixed Window через Redis.

---

## 4. Атомарность в Redis ⚠️

### Проблема race condition без атомарности

```
Instance 1: GET counter → 99
Instance 2: GET counter → 99   # оба прочитали до инкремента!
Instance 1: SET counter = 100
Instance 2: SET counter = 100  # должно быть 101 → лимит обойдён
```

### Решение 1: `INCR` (атомарный инкремент)

```python
pipe = redis.pipeline()
pipe.incr(key)
pipe.expire(key, window_seconds)
result = pipe.execute()
count = result[0]
```

> ⚠️ `pipeline()` в redis-py — это батчинг, **не транзакция**. Для транзакций нужен `MULTI/EXEC` или Lua.

### Решение 2: Lua скрипт (гарантированная атомарность)

```lua
local count = redis.call('INCR', KEYS[1])
if count == 1 then
    redis.call('EXPIRE', KEYS[1], ARGV[1])
end
return count
```

Redis выполняет Lua **в один поток** — race condition исключён.

---

## 5. Удаление ключей в Redis

- `EXPIRE` / `TTL` — Redis сам удаляет ключ по истечении времени
- **Lazy deletion** — удаляет при следующем обращении к просроченному ключу
- **Active deletion** — фоновый процесс периодически чистит просроченные ключи
- Для Sliding Window: вручную `ZREMRANGEBYSCORE key 0 (now - window)`

---

## 6. Реализация — FastAPI Middleware

```python
from starlette.middleware.base import BaseHTTPMiddleware
from fastapi.responses import JSONResponse

LIMIT = 100
WINDOW = 60  # секунды

class RateLimitMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        key = f"rl:{get_identifier(request)}"

        # Атомарно через INCR
        count = await redis.incr(key)
        if count == 1:
            await redis.expire(key, WINDOW)

        if count > LIMIT:
            return JSONResponse(
                {"error": "Too Many Requests"},
                status_code=429,
                headers={"Retry-After": str(WINDOW)}
            )

        return await call_next(request)

def get_identifier(request: Request) -> str:
    # Сначала смотрим на заголовок от балансировщика
    forwarded = request.headers.get("X-Forwarded-For")
    if forwarded:
        return forwarded.split(",")[0].strip()
    return request.client.host
```

---

## 7. Corner Cases

| Кейс | Решение |
|---|---|
| Redis недоступен | fail open (пропускать) или fail closed (блокировать) — зависит от продукта |
| Clock skew между инстансами | использовать серверное время Redis |
| Distributed Redis (Cluster) | RedLock для критичных случаев |
| Whitelist внутренних сервисов | пропускать по IP или специальному заголовку |
| Заголовок `Retry-After` | хороший тон — честные клиенты уважают, боты игнорируют |

---

## Связанные темы

- [[redis-data-structures]]
- [[distributed-systems-basics]]
- [[django-middleware]]
- [[fastapi-middleware]]
