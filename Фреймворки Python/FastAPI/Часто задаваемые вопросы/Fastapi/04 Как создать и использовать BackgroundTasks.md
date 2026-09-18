
`BackgroundTasks` позволяет запустить задачу **после отправки ответа клиенту** — не блокируя его ожидание.

```python
from fastapi import FastAPI, BackgroundTasks
import time

app = FastAPI()

def send_email(email: str, message: str):
    # Долгая операция — клиент уже получил ответ
    time.sleep(3)
    print(f"Письмо отправлено на {email}: {message}")

@app.post("/register")
async def register(
    email: str,
    background_tasks: BackgroundTasks
):
    background_tasks.add_task(send_email, email, "Добро пожаловать!")
    return {"message": "Регистрация успешна"}  # клиент получает ответ сразу
```

**Когда использовать:**

- Отправка email / уведомлений
- Логирование
- Запись в БД, не критичная для ответа

> ⚠️ Для тяжёлых долгих задач лучше использовать Celery или ARQ — `BackgroundTasks` живёт в том же процессе.