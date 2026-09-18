# 01 log_format и access_log

**Тема:** Логирование и отладка  
**Раздел:** HTTP Веб серверы → Nginx → Безопасность, логи, Docker → Логирование  
**Теги:** #nginx #access_log #log_format #логирование

---

## Теория

### Дефолтный формат combined и его состав

```nginx
# Встроенный формат "combined" — используется по умолчанию
log_format combined '$remote_addr - $remote_user [$time_local] '
                    '"$request" $status $body_bytes_sent '
                    '"$http_referer" "$http_user_agent"';
```

Пример строки в логе:
```
192.168.1.1 - john [22/Jun/2026:14:30:01 +0600] "GET /api/users HTTP/1.1" 200 1234 "https://example.com" "Mozilla/5.0..."
```

| Переменная | Значение |
|---|---|
| `$remote_addr` | IP клиента |
| `$remote_user` | пользователь (Basic Auth, иначе `-`) |
| `$time_local` | время запроса в локальном формате |
| `$request` | метод + URI + протокол |
| `$status` | HTTP-код ответа |
| `$body_bytes_sent` | размер тела ответа в байтах |
| `$http_referer` | заголовок Referer |
| `$http_user_agent` | User-Agent клиента |

---

### Кастомный log_format — что стоит добавить в production

Стандартный `combined` не содержит важных для диагностики полей. Вот что обычно добавляют:

```nginx
http {
    log_format detailed '$remote_addr - $remote_user [$time_local] '
                        '"$request" $status $body_bytes_sent '
                        '$request_time $upstream_response_time '
                        '$upstream_addr $upstream_cache_status '
                        '"$http_referer" "$http_user_agent" '
                        '"$http_x_forwarded_for"';
}
```

**Ключевые дополнения:**

| Переменная | Почему важна |
|---|---|
| `$request_time` | общее время обработки запроса — видно "медленные" запросы |
| `$upstream_response_time` | время ответа от backend — сравнение с `$request_time` показывает, где потери: в Nginx или в backend |
| `$upstream_addr` | какой именно backend из пула обработал запрос — важно при балансировке |
| `$upstream_cache_status` | HIT/MISS/EXPIRED — анализ эффективности кэша (разобрано в [[01 proxy_cache механизм и настройка]]) |
| `$http_x_forwarded_for` | реальный IP клиента если запрос пришёл через CDN/прокси |

---

### JSON-формат — для ELK/Loki/Grafana

```nginx
log_format json_combined escape=json
    '{'
        '"time":"$time_iso8601",'
        '"remote_addr":"$remote_addr",'
        '"request":"$request",'
        '"status":$status,'
        '"body_bytes_sent":$body_bytes_sent,'
        '"request_time":$request_time,'
        '"upstream_response_time":"$upstream_response_time",'
        '"upstream_addr":"$upstream_addr",'
        '"cache_status":"$upstream_cache_status",'
        '"http_referer":"$http_referer",'
        '"http_user_agent":"$http_user_agent"'
    '}';
```

`escape=json` — автоматически экранирует специальные символы в значениях переменных (кавычки, слеши), чтобы JSON оставался валидным даже если User-Agent содержит нестандартные символы.

> [!info] Связь с твоим стеком
> Если на Tele2 используется централизованное логирование (ELK или Loki+Grafana) — JSON-формат значительно упрощает парсинг. Не нужно прописывать regex-парсер для кастомного текстового формата, Logstash/Promtail берёт JSON напрямую.

---

### access_log — где и как писать

```nginx
# В конкретный файл с конкретным форматом
access_log /var/log/nginx/access.log detailed;

# Несколько назначений одновременно (например, файл + syslog)
access_log /var/log/nginx/access.log detailed;
access_log syslog:server=unix:/dev/log,facility=local7,tag=nginx combined;

# Отключить логирование полностью для конкретного location
location /health {
    access_log off;
}
```

---

### Буферизация записи в лог — для производительности

```nginx
access_log /var/log/nginx/access.log detailed buffer=512k flush=5s;
```

| Параметр | Назначение |
|---|---|
| `buffer=512k` | накапливать записи в памяти до 512 КБ прежде чем сбросить на диск |
| `flush=5s` | принудительно сбрасывать буфер каждые 5 секунд (даже если не заполнен) |

Без буферизации каждая строка лога — отдельная операция записи на диск. При тысячах RPS это становится узким местом I/O. Буферизация группирует множество записей в одну дисковую операцию — существенная оптимизация при высокой нагрузке.

> [!warning] Риск потери логов при аварийном завершении
> Данные в буфере теряются при падении процесса или сервера до сброса. Для критически важных аудит-логов буферизацию лучше не включать или сделать буфер маленьким с частым `flush`.

---

### Условное логирование — не писать лишнее

```nginx
http {
    # Не логировать успешные запросы — только ошибки
    map $status $loggable {
        ~^[23]  0;
        default 1;
    }

    # Не логировать health-check запросы
    map $request_uri $log_it {
        "~*/health"   0;
        "~*/metrics"  0;
        default        1;
    }

    server {
        access_log /var/log/nginx/access.log detailed if=$loggable;
        access_log /var/log/nginx/all.log    detailed if=$log_it;
    }
}
```

`if=` позволяет логировать запрос только если переменная не ноль и не пустая строка. Комбинация с `map` даёт гибкое условное логирование — это прямое применение [[04 Переменные и map]] к теме логов.

**Практический смысл:** health-check и metrics-эндпоинты могут генерировать десятки тысяч строк в лог в день, засоряя его и усложняя поиск реальных проблем. Разумно или отключить их логирование, или отправить в отдельный файл.

---

### logrotate — ротация логов

```bash
# /etc/logrotate.d/nginx
/var/log/nginx/*.log {
    daily
    missingok
    rotate 14
    compress
    delaycompress
    notifempty
    create 0640 www-data adm
    sharedscripts
    postrotate
        [ -f /var/run/nginx.pid ] && kill -USR1 $(cat /var/run/nginx.pid)
    endscript
}
```

После ротации (переименования файла) Nginx продолжает писать в старый файловый дескриптор (уже переименованного файла). Сигнал `USR1` (`nginx -s reopen`) заставляет Nginx переоткрыть лог-файл — создаётся новый файл с тем же именем, и дальнейшие записи идут уже туда.

> [!info] Связь с сигналами master-процесса
> Это именно тот USR1-сигнал, который разобрали в самом первом топике курса — [[01 Master и worker процессы]]. Логично, что к концу курса это всё замкнулось в одну связанную картину.

---

## Практика

### Задание 1 — настроить кастомный формат и посмотреть upstream_response_time

```nginx
http {
    log_format detailed '$remote_addr [$time_local] "$request" '
                        '$status $request_time $upstream_response_time';

    server {
        listen 8080;
        access_log /var/log/nginx/detailed.log detailed;

        location / {
            proxy_pass http://127.0.0.1:9000;
        }
    }
}
```

```bash
sudo nginx -t && sudo nginx -s reload
curl http://localhost:8080/
tail -5 /var/log/nginx/detailed.log
# Видно: request_time vs upstream_response_time
```

### Задание 2 — включить JSON-формат и проверить парсинг

```bash
sudo nginx -t && sudo nginx -s reload
curl http://localhost:8080/api/test
tail -1 /var/log/nginx/access.log | python3 -m json.tool
# Проверить что JSON валидный
```

### Задание 3 — настроить условное логирование (не писать health-check)

```nginx
map $request_uri $log_it {
    "~*/health" 0;
    default      1;
}

server {
    access_log /var/log/nginx/access.log detailed if=$log_it;

    location /health { return 200 "ok\n"; }
    location /       { return 200 "main\n"; }
}
```

```bash
sudo nginx -t && sudo nginx -s reload

for i in {1..5}; do curl -s http://localhost:8080/health; done
for i in {1..5}; do curl -s http://localhost:8080/; done

wc -l /var/log/nginx/access.log
# Должно быть 5, а не 10 — health-check запросы не залогированы
```

---

> [!question]- Вопросы для собеса
>
> **Q: Чем $request_time отличается от $upstream_response_time и как их сравнение помогает при диагностике?**
> A: `$request_time` — полное время от получения первого байта запроса клиента до отправки последнего байта ответа ему. `$upstream_response_time` — только время, которое backend тратил на формирование ответа. Если `$request_time` значительно больше `$upstream_response_time` — узкое место в сети или в буферизации на стороне Nginx. Если они примерно равны — проблема в самом backend.
>
> ---
>
> **Q: Зачем нужен escape=json в log_format и что будет без него?**
> A: `escape=json` автоматически экранирует специальные символы JSON (кавычки, обратные слеши) в значениях переменных. Без него если User-Agent или Referer содержит кавычку — итоговая строка будет невалидным JSON, что сломает парсинг в Logstash/Promtail.
>
> ---
>
> **Q: Как работает буферизация access_log и какой у неё риск?**
> A: С параметрами `buffer=` и `flush=` Nginx накапливает строки лога в памяти и сбрасывает на диск группами, сокращая число дисковых операций. Риск — при аварийном завершении процесса данные в незброшенном буфере теряются. Для критичных аудит-логов буферизацию лучше не использовать.
>
> ---
>
> **Q: Как настроить логирование только ошибок, без успешных запросов?**
> A: Через `map` и условный `if=` в `access_log`: создать переменную через `map $status $loggable` где коды 2xx и 3xx дают значение 0, остальные — 1, затем `access_log /path/file.log format if=$loggable;`.
>
> ---
>
> **Q: Почему после logrotate Nginx продолжает писать в переименованный файл и как это исправить?**
> A: Nginx открывает файл лога при старте и держит открытый файловый дескриптор. Когда logrotate переименовывает файл — Nginx всё равно пишет через старый дескриптор в уже переименованный файл. Исправление — послать сигнал USR1 (`nginx -s reopen`), который заставляет Nginx закрыть старый дескриптор и открыть лог-файл заново по имени, создав свежий файл.

---

## Связанные темы

- [[00 Логирование и отладка — Индекс]] — оглавление блока
- [[01 Master и worker процессы]] — сигнал USR1 для logrotate
- [[04 Переменные и map]] — map для условного логирования
- [[01 proxy_cache механизм и настройка]] — $upstream_cache_status в логах
- [[02 error_log и debug-режим]] — следующий топик
