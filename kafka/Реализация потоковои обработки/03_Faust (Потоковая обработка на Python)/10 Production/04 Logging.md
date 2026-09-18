# 📝 Logging

> [!abstract] Кратко
> **Logging** в Faust-приложении — стандартный Python `logging`, интегрированный с CLI (`-l info`/`-l debug`), плюс контекст, специфичный для stream processing: партиция, офсет, ключ события — без которых лог "что-то пошло не так" почти бесполезен для дебага распределённой системы.

---

## 🎯 Зачем нужен именно с контекстом

В обычном веб-приложении лог "Error processing request" плюс stack trace обычно достаточен — запрос один, контекст очевиден. В Faust одно и то же сообщение об ошибке без указания **партиции, офсета и ключа события** практически бесполезно — невозможно понять, какое именно событие вызвало проблему, и повторяется ли она для конкретного ключа или это единичный случай.

---

## 🧠 Основная идея

```text
Плохой лог:
  ERROR: Failed to process event

Хороший лог:
  ERROR: Failed to process event
    topic=clicks partition=3 offset=48291
    key=user_id:12345 event_type=disconnected
    error=ConnectionError: timeout after 5s
```

---

## 🔧 Базовый пример

```python
import logging

logger = logging.getLogger(__name__)

@app.agent(clicks_topic)
async def process_clicks(stream):
    async for event in stream.events():   # доступ к Event с метаданными
        click = event.value
        try:
            await handle(click)
        except Exception as e:
            logger.error(
                "Failed to process click",
                extra={
                    'partition': event.message.partition,
                    'offset': event.message.offset,
                    'user_id': click.user_id,
                    'error': str(e),
                },
                exc_info=True,
            )
```

Запуск с нужным уровнем логирования:
```bash
faust -A myapp worker -l info      # обычный прод-уровень
faust -A myapp worker -l debug     # детальный дебаг (rebalance, recovery progress и т.д.)
```

---

## 🔍 Что логировать на разных уровнях

| Уровень | Что логировать |
|---|---|
| `DEBUG` | Детали rebalancing, recovery progress, отдельные события (только для локальной отладки — слишком "шумно" для прода) |
| `INFO` | Старт/стоп агентов, успешные крупные операции, rebalance events | 
| `WARNING` | Восстановимые проблемы: retry, событие ушло в dead-letter |
| `ERROR` | Необработанные исключения, сбои внешних вызовов, потеря данных |

---

## ⚙️ Структурированное логирование

Для интеграции с системами вроде ELK/Loki удобнее структурированные (JSON) логи, а не просто текстовые строки:

```python
import structlog

logger = structlog.get_logger()

logger.error(
    "click_processing_failed",
    partition=event.message.partition,
    offset=event.message.offset,
    user_id=click.user_id,
    error=str(e),
)
```

Структурированные логи легко фильтровать и агрегировать по полям (например, "показать все ошибки для partition=3 за последний час").

---

## ⚠️ Типичные ошибки

- Логировать без контекста партиции/офсета/ключа — при инциденте невозможно быстро найти конкретное "плохое" событие.
- Использовать `DEBUG` в проде постоянно — избыточный объём логов усложняет поиск действительно важного, увеличивает расходы на хранение логов.
- Логировать конфиденциальные данные (пароли, платёжные данные) без маскирования — риск утечки через систему логирования.
- Не логировать успешный старт/recovery агентов — при инциденте сложно понять, был ли restart вообще, и когда именно приложение "ожило".

---

## 🚀 Production

- Структурированное логирование (JSON) + централизованный сбор (ELK, Loki, Datadog) — стандарт для распределённых Kafka/Faust систем.
- Обязательно включать партицию/офсет/ключ в контекст ошибок — это единственный способ быстро найти "виновное" событие.
- Уровень `INFO` для обычной работы, `DEBUG` — временно, только при активной отладке конкретной проблемы.

---

## 🔗 Связанные концепции
- [[Monitoring]]
- [[Error Handling]]
- [[06 Troubleshooting]]
- [[Offsets]]

---

## 💡 Главное

Логирование в Faust должно всегда включать контекст события (партиция, офсет, ключ) — без этого лог об ошибке практически бесполезен для дебага распределённой stream processing системы. Структурированные логи и централизованный сбор — стандарт для прода.
