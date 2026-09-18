---
tags:
  - system-design
  - async
  - queues
  - s3
  - interview
  - python
  - django
date: 2026-05-25
---

# Async File Processing — Transcription Service

> Кейс с собеседования: сайт куда загружают аудио/видео и получают субтитры.

---

## 1. Наивное решение и почему оно плохое

```
[User] → [Django] → загружаем файл в память → whisper → отдаём субтитры
```

### Проблемы:

- **OOM Killer** убьёт процесс — большой файл (1-2 GB) в памяти + несколько параллельных запросов → инстанс падает
- **Request timeout** — транскрипция длинного файла занимает минуты, HTTP соединение рвётся
- **Не масштабируется** — пока один файл обрабатывается, другие ждут

---

## 2. Правильная архитектура

```
[User]
  │ (1) загружает файл
  ▼
[Django / FastAPI]
  │ (2) отдаёт presigned S3 URL или принимает файл и стримит в S3
  ▼
[S3 Bucket]  ←──────────────────────────────────┐
  │                                              │
  │ (3) пишем job_id в очередь                  │ сохранён файл
  ▼                                              │
[Queue: SQS / RabbitMQ / Celery]                │
  │                                              │
  │ (4) воркер берёт задачу                      │
  ▼                                              │
[Worker]  ──── читает файл из S3 ───────────────┘
  │
  │ (5) батчами отправляет в Whisper / иной STT
  ▼
[DB / S3]  ←── сохраняет субтитры
  │
  │ (6) polling или webhook
  ▼
[User получает результат]
```

---

## 3. Загрузка большого файла — стриминг в S3

### Вариант A: Presigned URL (лучший для больших файлов)

```python
# Django view — генерируем URL, файл идёт напрямую в S3
def get_upload_url(request):
    s3 = boto3.client("s3")
    url = s3.generate_presigned_url(
        "put_object",
        Params={"Bucket": "my-bucket", "Key": f"uploads/{uuid4()}"},
        ExpiresIn=300  # 5 минут
    )
    return JsonResponse({"upload_url": url, "job_id": job_id})
```

Файл **не проходит через Django** — экономим память и CPU.

### Вариант B: Стриминг через Django (если нужна авторизация на уровне сервера)

```python
import boto3
from django.views import View

class UploadView(View):
    def post(self, request):
        s3 = boto3.client("s3")
        # Стримим чанками, не грузим весь файл в память
        s3.upload_fileobj(
            request.FILES["file"],   # file-like object
            "my-bucket",
            f"uploads/{uuid4()}.mp4"
        )
        # После загрузки — кладём job в очередь
        enqueue_transcription_job(job_id)
        return JsonResponse({"job_id": job_id})
```

---

## 4. Проблемы Django и как обойти

| Проблема                        | Причина                                    | Решение                                         |
| ------------------------------- | ------------------------------------------ | ----------------------------------------------- |
| Блокирующий I/O                 | Django синхронный по умолчанию             | Gunicorn + threads или перейти на FastAPI/async |
| Worker занят на время обработки | long-running task в request/response цикле | Celery / Dramatiq / ARQ                         |
| Память (OOM)                    | файл целиком в `request.body`              | стриминг `upload_fileobj` или presigned URL     |
| Timeout reverse proxy           | Nginx по умолчанию 60s                     | убрать обработку из HTTP цикла в воркер         |

### Django + Celery — стандартная схема

```python
# tasks.py
@celery_app.task(bind=True, max_retries=3)
def transcribe_audio(self, job_id: str, s3_key: str):
    try:
        # Скачиваем из S3
        audio = download_from_s3(s3_key)
        # Батчами отправляем в STT
        subtitles = transcribe_in_chunks(audio, chunk_size=30)  # 30 сек чанки
        save_result(job_id, subtitles)
    except Exception as exc:
        raise self.retry(exc=exc, countdown=60)
```

---

## 5. Батчинг — зачем отправлять чанками

Файл на 1 час → ~3.6 GB аудио. В память целиком — OOM.

```python
def transcribe_in_chunks(audio_path: str, chunk_size_sec: int = 30):
    subtitles = []
    for chunk, timestamp in split_audio(audio_path, chunk_size_sec):
        result = whisper_model.transcribe(chunk)
        subtitles.append({
            "start": timestamp,
            "text": result["text"]
        })
    return subtitles
```

**Бонус:** упавший чанк можно перезапустить, не начиная с нуля.

---

## 6. Когда система деградирует?

### Метрики для наблюдения

```
Queue depth (длина очереди)
  ↑ растёт  →  воркеров не хватает → деградация

Worker processing time
  ↑ растёт  →  STT сервис тормозит → деградация

Error rate
  ↑ растёт  →  проблема с S3 / STT / DB

p95 / p99 latency
  ↑ растёт  →  система под давлением
```

### При N загрузках файлов

| Сценарий                             | Признак деградации      |
| ------------------------------------ | ----------------------- |
| Queue depth > N * avg_time / workers | воркеры не успевают     |
| Memory воркера > 80%                 | риск OOM                |
| STT API latency p95 > threshold      | внешний сервис тормозит |
| Retry rate > 5%                      | системная проблема      |

**Вывод:** деградация = очередь растёт быстрее, чем воркеры её разгребают.

---

## 7. Гарантия доставки в очередях

### At Most Once (максимум один раз)
```
Producer → Queue → Consumer
                   ack ДО обработки

Если воркер упал после ack — сообщение потеряно.
```
- ✅ Нет дублей
- ❌ Возможна потеря
- Пример: метрики, логи где потеря некритична

### At Least Once (минимум один раз)
```
Producer → Queue → Consumer
                   обработка → ack ПОСЛЕ

Если воркер упал после обработки но до ack — сообщение придёт снова.
```
- ✅ Нет потерь
- ❌ Возможны дубли → **обработчик должен быть идемпотентным**
- Пример: 99% очередей в продакшне (SQS по умолчанию)

```python
# Идемпотентность через job_id
def process_job(job_id: str):
    if Job.objects.filter(id=job_id, status="done").exists():
        return  # уже обработали — пропускаем
    # ... обработка
```

### Exactly Once (ровно один раз)
```
Producer → Queue → Consumer
           транзакционно на обоих концах
```
- ✅ Нет потерь, нет дублей
- ❌ Очень дорого, требует поддержки от брокера (Kafka + транзакции)
- На практике: **имитируют через at-least-once + идемпотентность**

---

## 8. Transactional Outbox Pattern

### Проблема без Outbox

```python
# ❌ Опасно — два отдельных действия
def upload_done(job_id):
    db.save(Job(id=job_id, status="pending"))  # 1. сохранили в БД
    queue.publish(job_id)                       # 2. отправили в очередь
    # Если упали между 1 и 2 — job в БД есть, в очереди нет → потеря
```

### Решение: Outbox

```python
# ✅ Атомарно — в одной транзакции
def upload_done(job_id):
    with transaction.atomic():
        Job.objects.create(id=job_id, status="pending")
        Outbox.objects.create(
            event="transcription_requested",
            payload={"job_id": job_id}
        )
    # Отдельный процесс читает Outbox и публикует в очередь
```

```
[Django]
  │ atomic transaction
  ├── INSERT INTO jobs
  └── INSERT INTO outbox
          │
          ▼
[Outbox Relay процесс]  — читает outbox, публикует в очередь, помечает как sent
          │
          ▼
[Queue → Worker]
```

**Гарантия:** если транзакция прошла — событие **точно попадёт** в очередь.  
Если упали до commit — ни job, ни outbox записи нет → clean state.

---

## 9. Как пользователь получает результат?

### Polling (проще)
```
GET /api/jobs/{job_id}/status
→ { "status": "processing", "progress": 45 }
→ { "status": "done", "subtitles_url": "..." }
```

### WebSocket / SSE (лучше UX)
```python
# Django Channels / FastAPI WebSocket
async def job_updates(websocket, job_id):
    async for event in redis_pubsub.subscribe(f"job:{job_id}"):
        await websocket.send_json(event)
```

---

## 10. Итоговая схема

```
[Browser]
  │ 1. POST /upload → получает presigned S3 URL + job_id
  │ 2. PUT file → S3 напрямую
  │ 3. POST /jobs/{job_id}/start → Django создаёт Job + Outbox (atomic)
  │
[Outbox Relay]
  │ 4. читает Outbox → публикует в SQS/RabbitMQ
  │
[Worker (Celery)]
  │ 5. берёт job → скачивает из S3 → батчами транскрибирует
  │ 6. сохраняет субтитры → обновляет job status
  │
[Browser]
  │ 7. polling или WebSocket → получает результат
```

---

## Corner Cases

| Кейс | Решение |
|---|---|
| Файл повреждён | валидация формата до постановки в очередь |
| STT сервис лежит | retry с exponential backoff + DLQ (Dead Letter Queue) |
| Очень длинный файл | ограничить размер (напр. 2GB) или разбить на части |
| Дублирующийся job | идемпотентность по job_id |
| S3 временно недоступен | retry на уровне boto3 |

---

## Связанные темы

- [[rate-limiting-distributed]]
- [[celery-django-setup]]
- [[s3-presigned-urls]]
- [[message-queues-patterns]]
- [[idempotency-patterns]]
