
**Middleware** — прослойка, которая перехватывает **каждый** запрос до роута и каждый ответ после. Работает как конвейер.

```python
from fastapi import FastAPI, Request
import time

app = FastAPI()

@app.middleware("http")
async def timer_middleware(request: Request, call_next):
    start = time.time()

    response = await call_next(request)  # передаём запрос дальше

    duration = time.time() - start
    response.headers["X-Process-Time"] = str(duration)
    return response
```

Также можно подключать готовые middleware:

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["*"],
    allow_headers=["*"],
)
```
