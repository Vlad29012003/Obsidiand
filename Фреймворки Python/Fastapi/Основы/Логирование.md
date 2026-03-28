
Логирование — это процесс записи событий, происходящих в вашем приложении. В FastAPI это критически важно для:

- **Отладки** — понимания, что пошло не так
- **Мониторинга** — отслеживания работы приложения в продакшене
- **Аудита** — фиксации действий пользователей
- **Анализа производительности** — выявления узких мест


## работает logging в FastAPI

FastAPI использует стандартный Python-модуль `logging` и библиотеку `uvicorn` для логирования. По умолчанию уже есть базовое логирование запросов.

```python
import logging
from fastapi import FastAPI, Request
import time

# Настройка логгера
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)

logger = logging.getLogger(__name__)

app = FastAPI()

@app.get("/")
async def root():
    logger.info("Root endpoint был вызван")
    return {"message": "Hello World"}
```


Middleware для логирования запросов

```python
@app.middleware("http")
async def log_requests(request: Request, call_next):
    start_time = time.time()
    
    # Логируем входящий запрос
    logger.info(f"Запрос: {request.method} {request.url}")
    
    response = await call_next(request)
    
    # Логируем время выполнения
    process_time = time.time() - start_time
    logger.info(f"Завершено за {process_time:.2f}s - Статус: {response.status_code}")
    
    return response
```


## Лучшие практики

### 1. Структурированное логирование

Используйте структурированные логи (JSON) для удобного парсинга:

```python
import json
import sys

class JSONFormatter(logging.Formatter):
    def format(self, record):
        log_data = {
            "timestamp": self.formatTime(record),
            "level": record.levelname,
            "message": record.getMessage(),
            "module": record.module,
        }
        return json.dumps(log_data)

handler = logging.StreamHandler(sys.stdout)
handler.setFormatter(JSONFormatter())
logger.addHandler(handler)
```


### 2. Используйте правильные уровни логирования

- **DEBUG** — детальная информация для отладки
- **INFO** — общая информация о работе приложения
- **WARNING** — предупреждения о потенциальных проблемах
- **ERROR** — ошибки, которые нужно исправить
- **CRITICAL** — критические ошибки, требующие немедленного внимани

```python
logger.debug("Детали обработки данных")
logger.info("Пользователь успешно авторизован")
logger.warning("Высокая нагрузка на сервер")
logger.error("Не удалось подключиться к БД")
logger.critical("Система выходит из строя")
```


### 6. Интеграция с внешними системами

Для продакшена рассмотрите использование:

- **Sentry** — для отслеживания ошибок
- **ELK Stack** (Elasticsearch, Logstash, Kibana) — для централизованного логирования
- **CloudWatch** (AWS) или аналоги — для облачных решений