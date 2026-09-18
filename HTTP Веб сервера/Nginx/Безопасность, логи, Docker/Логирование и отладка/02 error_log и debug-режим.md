# 02 error_log и debug-режим

**Тема:** Логирование и отладка  
**Раздел:** HTTP Веб серверы → Nginx → Безопасность, логи, Docker → Логирование  
**Теги:** #nginx #error_log #debug #stub_status #диагностика

---

## Теория

### error_log — уровни важности

```nginx
# Глобально (main-контекст)
error_log /var/log/nginx/error.log warn;

# Можно переопределить для конкретного server
server {
    error_log /var/log/nginx/site_error.log error;
}
```

Уровни ошибок (от наименее до наиболее детальных):

| Уровень | Когда пишется |
|---|---|
| `emerg` | система неработоспособна, нужна немедленная реакция |
| `alert` | требует немедленного вмешательства |
| `crit` | критические условия (нет свободного места, ошибка SSL) |
| `error` | ошибки при обработке запросов (proxy connect failed, file not found) |
| `warn` | предупреждения (upstream timeout, медленный backend) |
| `notice` | нормальные, но значимые события (reload конфига, старт/стоп) |
| `info` | информационные сообщения |
| `debug` | все детали обработки каждого запроса (очень много данных) |

> [!important] Уровень — это минимальный порог
> Если указан уровень `warn` — в лог пишутся `warn`, `error`, `crit`, `alert`, `emerg`. Все уровни "выше по важности" тоже включаются. Указав `debug` — получаешь абсолютно всё, это существенно снижает производительность и создаёт огромные файлы.

---

### debug — когда нужен и как включить безопасно

`debug` — самый детальный уровень, записывает каждый шаг обработки каждого запроса. Включать глобально в production нельзя — это:
- замедляет Nginx в несколько раз
- за минуту может создать гигабайты логов
- потенциально раскрывает чувствительные данные

#### debug_connection — debug только для одного IP

```nginx
events {
    debug_connection 192.168.1.100;   # включить debug только для этого IP
    debug_connection 10.0.0.0/24;     # или для подсети
}
```

Остальные запросы продолжают логироваться на обычном уровне (`warn` или `error`). Это позволяет диагностировать проблему с конкретным клиентом или тестовым инструментом, не перегружая систему.

> [!warning] Только с Nginx собранным с --with-debug
> `debug_connection` работает только если Nginx скомпилирован с флагом `--with-debug`. Проверить: `nginx -V 2>&1 | grep -o with-debug`. Большинство пакетных сборок (nginx из apt) включают этот флаг; проверить стоит перед использованием.

```bash
# Проверка что debug-поддержка есть в текущей сборке
nginx -V 2>&1 | grep -o with-debug
```

---

### Что видно в debug-логе

```bash
tail -f /var/log/nginx/error.log | grep "192.168.1.100"
```

Типичный вывод для одного запроса (сильно сокращено):
```
[debug] ... accept on 0.0.0.0:80, ready: 1
[debug] ... *1 http request line: "GET /api/users HTTP/1.1"
[debug] ... *1 http header: "Host: example.com"
[debug] ... *1 http header: "Authorization: Bearer ..."
[debug] ... *1 test location: "/api/"
[debug] ... *1 using configuration "/api/"
[debug] ... *1 http upstream connect: 10.0.0.1:8000
[debug] ... *1 http upstream send request
[debug] ... *1 http upstream process header
[debug] ... *1 http output filter "/api/users"
```

Видно весь путь запроса: принятие соединения → парсинг заголовков → выбор location → подключение к upstream → получение ответа. Это позволяет точно определить на каком шаге происходит проблема.

---

### stub_status — встроенная страница метрик

```nginx
server {
    listen 8080;                          # отдельный порт — только внутри сети
    server_name localhost;

    location /nginx_status {
        stub_status;
        allow 127.0.0.1;
        allow 10.0.0.0/8;
        deny all;
    }
}
```

```bash
curl http://localhost:8080/nginx_status
```

Вывод:
```
Active connections: 291
server accepts handled requests
 16630948 16630948 31070465
Reading: 6 Writing: 179 Waiting: 106
```

| Метрика | Значение |
|---|---|
| `Active connections` | текущее число активных соединений (включая waiting) |
| `accepts` | всего принято соединений с момента старта |
| `handled` | всего обработано соединений (обычно = accepts, разница = dropped) |
| `requests` | всего обработано запросов (больше handled если keep-alive) |
| `Reading` | соединения где Nginx читает заголовки запроса от клиента |
| `Writing` | соединения где Nginx отправляет ответ клиенту |
| `Waiting` | keep-alive соединения ожидающие следующего запроса |

> [!info] Мониторинг через Prometheus
> `stub_status` — базовый инструмент, отдающий лишь несколько метрик. Для полноценного мониторинга в Prometheus/Grafana используется `nginx-prometheus-exporter` — внешний экспортер, который читает `stub_status` и конвертирует данные в Prometheus-формат, добавляя детальные метрики по upstream, кодам ответов и т.д.

---

### log_not_found — отключить логирование 404 для отсутствующей статики

```nginx
location /favicon.ico {
    log_not_found off;
    access_log off;
}

location /robots.txt {
    log_not_found off;
    access_log off;
}
```

По умолчанию если браузер запрашивает `/favicon.ico` которого нет — Nginx пишет в `error_log` строку вида `open() "/var/www/favicon.ico" failed (2: No such file or directory)`. Если таких файлов много и запросов тысячи — error_log заполняется бесполезными записями. `log_not_found off` отключает именно эти предупреждения.

---

### Диагностический чек-лист — что смотреть при инциденте

```bash
# 1. Быстрый обзор последних ошибок
tail -100 /var/log/nginx/error.log | grep -E "error|crit|emerg"

# 2. Топ URL с ошибками из access_log
awk '$9 >= 400' /var/log/nginx/access.log | awk '{print $7}' | sort | uniq -c | sort -rn | head -20

# 3. Топ IP по числу запросов (возможный DDoS/abuse)
awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -20

# 4. Медленные запросы (если логируется $request_time)
awk '$NF > 2.0' /var/log/nginx/access.log | head -20  # запросы медленнее 2 секунд

# 5. Текущие активные соединения
curl -s http://localhost:8080/nginx_status

# 6. Быстрая проверка конфига без restart
nginx -t
```

---

## Практика

### Задание 1 — настроить stub_status и разобрать вывод

```nginx
server {
    listen 8081;
    location /nginx_status {
        stub_status;
        allow 127.0.0.1;
        deny all;
    }
}
```

```bash
sudo nginx -t && sudo nginx -s reload
curl http://localhost:8081/nginx_status

# Сгенерировать нагрузку и посмотреть как меняются метрики
for i in {1..50}; do curl -s http://localhost:8080/ & done; wait
curl http://localhost:8081/nginx_status
```

### Задание 2 — включить debug_connection для одного IP

```nginx
events {
    debug_connection 127.0.0.1;
}
```

```bash
# Поменять уровень логирования на debug
# error_log /var/log/nginx/error.log debug;

sudo nginx -t && sudo nginx -s reload

curl http://localhost:8080/api/test
tail -50 /var/log/nginx/error.log | grep "127.0.0.1"
# Видим детальный трейс обработки запроса
```

### Задание 3 — анализ логов при инциденте

```bash
# Сгенерировать ошибки искусственно
for i in {1..10}; do curl -s http://localhost:8080/nonexistent-page; done
for i in {1..5}; do curl -s http://localhost:8080/api/error-endpoint; done

# Применить диагностический чек-лист из теории
awk '$9 >= 400' /var/log/nginx/access.log | awk '{print $9, $7}' | sort | uniq -c | sort -rn
```

---

> [!question]- Вопросы для собеса
>
> **Q: Что означает уровень warn в error_log — будут ли писаться ошибки уровня error?**
> A: Да. Уровень в error_log — это минимальный порог: указав `warn`, получаешь записи уровня warn и всё, что выше по важности (error, crit, alert, emerg). Всё, что ниже warn (notice, info, debug) — не пишется.
>
> ---
>
> **Q: Почему нельзя включить error_log debug глобально в production?**
> A: Debug-режим генерирует запись для каждого шага обработки каждого запроса — под реальной нагрузкой это гигабайты логов за минуты, существенное замедление Nginx из-за I/O, и потенциальное раскрытие чувствительных данных (токены в заголовках, тела запросов). Безопасная альтернатива — `debug_connection` для конкретного IP.
>
> ---
>
> **Q: Что показывает метрика Waiting в stub_status?**
> A: Количество keep-alive соединений, которые в данный момент ожидают следующего запроса от клиента — соединение открыто, данные не передаются. Большое Waiting относительно Active connections при низком трафике — нормально (много idle keep-alive). Большое Waiting при высоком трафике и длинных ответах может указывать на медленных клиентов или слишком долгий keepalive_timeout.
>
> ---
>
> **Q: Зачем log_not_found off и для каких location это типично применяется?**
> A: Отключает запись в error_log о 404-ошибках файловой системы для этого location. Типично для `/favicon.ico`, `/robots.txt`, `/apple-touch-icon.png` — браузеры запрашивают их автоматически на любом сайте, и если их нет — error_log быстро заполняется бесполезными предупреждениями при тысячах запросов в день.
>
> ---
>
> **Q: Как определить из логов, что узкое место — в backend, а не в Nginx?**
> A: Сравнить `$request_time` и `$upstream_response_time` (при условии что они оба логируются в access_log). Если `$upstream_response_time` близко к `$request_time` — большую часть времени тратит backend. Если `$request_time` значительно больше `$upstream_response_time` — потери в сети между клиентом и Nginx, или в буферизации ответа на стороне Nginx.

---

## Связанные темы

- [[00 Логирование и отладка — Индекс]] — оглавление блока, блок закрыт полностью
- [[01 log_format и access_log]] — предыдущий топик
- [[01 Контекст main]] — error_log на глобальном уровне
- [[01 Тюнинг воркеров и системные лимиты]] — буферизация как часть тюнинга
