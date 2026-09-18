# 01 Master и worker процессы

**Тема:** Внутренняя архитектура Nginx  
**Раздел:** HTTP Веб серверы → Nginx → Внутренняя архитектура  
**Теги:** #nginx #архитектура #процессы

---

## Теория

### Общая модель

Nginx запускается как **два типа процессов**: один master и несколько worker'ов.

```
┌─────────────────────────────────────┐
│           Master Process            │
│  (root, PID хранится в nginx.pid)   │
└────────────────┬────────────────────┘
                 │ fork()
        ┌────────┼────────┐
        ▼        ▼        ▼
   Worker 0  Worker 1  Worker 2
   (CPU 0)   (CPU 1)   (CPU 2)
```

---

### Master процесс

**Что делает:**
- Читает и валидирует конфигурацию при старте
- Запускает (fork) worker процессы
- Перезапускает упавшие worker'ы
- Обрабатывает системные сигналы
- **Не обрабатывает клиентские запросы**

**Привилегии:** запускается от root (нужен для bind на порт < 1024), worker'ы потом дропают привилегии.

---

### Worker процесс

**Что делает:**
- Принимает входящие соединения
- Обрабатывает HTTP-запросы
- Читает файлы с диска (sendfile)
- Проксирует запросы на upstream
- Пишет логи

**Ключевое:** один worker = один поток = тысячи одновременных соединений (через event loop + epoll).

---

### Сигналы управления

| Сигнал  | Команда           | Что происходит                                          |
| ------- | ----------------- | ------------------------------------------------------- |
| `HUP`   | `nginx -s reload` | Перечитать конфиг, плавно перезапустить worker'ы        |
| `QUIT`  | `nginx -s quit`   | Graceful shutdown — дождаться конца всех запросов       |
| `TERM`  | `nginx -s stop`   | Немедленная остановка                                   |
| `USR1`  | `nginx -s reopen` | Переоткрыть лог-файлы (используется при logrotate)      |
| `USR2`  | —                 | Обновить бинарник без простоя (binary upgrade)          |
| `WINCH` | —                 | Плавно остановить worker'ы (master продолжает работать) |

**Как отправить сигнал:**
```bash
# Через nginx -s (удобно)
nginx -s reload

# Через kill напрямую
kill -HUP $(cat /var/run/nginx.pid)
```

---

### Горячее обновление бинарника (zero-downtime upgrade)

```bash
# 1. Отправить USR2 — запустится новый master со старым конфигом
kill -USR2 $(cat /var/run/nginx.pid)

# 2. Новый master запустит своих worker'ов
# 3. Старый master продолжает работать параллельно

# 4. Отправить WINCH старому master — его worker'ы плавно завершатся
kill -WINCH <old_master_pid>

# 5. Если всё ок — завершить старый master
kill -QUIT <old_master_pid>
```

---

### Конфигурация

```nginx
# nginx.conf

worker_processes auto;       # = кол-во CPU ядер (nproc)
# worker_processes 4;        # или явно

events {
    worker_connections 1024; # соединений на один worker
    use epoll;               # явно указать механизм (Linux)
}
```

**Максимум клиентов:**
```
max_clients = worker_processes × worker_connections
```

**Посмотреть сколько ядер:**
```bash
nproc
# или
grep -c processor /proc/cpuinfo
```

---

### Файл PID

```bash
# Где живёт PID master процесса
cat /var/run/nginx.pid

# Посмотреть все процессы nginx
ps aux | grep nginx

# Вывод:
# root      1234  master process /usr/sbin/nginx
# www-data  1235  worker process
# www-data  1236  worker process
```

---

## Практика

### Задание 1 — наблюдение за процессами

```bash
# Запустить nginx и посмотреть процессы
sudo nginx
ps aux | grep nginx

# Перезагрузить конфиг и убедиться что PID master не изменился
sudo nginx -s reload
ps aux | grep nginx
```

### Задание 2 — graceful reload

```bash
# Изменить что-нибудь в конфиге
sudo nano /etc/nginx/nginx.conf

# Проверить конфиг перед применением (обязательно!)
sudo nginx -t

# Применить
sudo nginx -s reload
```

### Задание 3 — logrotate-сценарий

```bash
# Переименовать лог
mv /var/log/nginx/access.log /var/log/nginx/access.log.1

# Сказать nginx открыть новый файл
sudo nginx -s reopen

# Теперь новые запросы пишутся в свежий access.log
```

---

> [!question]- Вопросы для собеса
>
> **Q: Сколько master процессов у Nginx?**
> A: Всегда один. Он управляет всеми worker'ами, читает конфиг, обрабатывает сигналы. Клиентские запросы не обрабатывает.
>
> ---
>
> **Q: Что происходит с активными запросами при `nginx -s reload`?**
> A: Master форкает новых worker'ов с новым конфигом. Старые worker'ы продолжают обрабатывать текущие соединения до конца, потом завершаются. Простоя нет — это graceful reload.
>
> ---
>
> **Q: Что произойдёт если убить worker процесс?**
> A: Master автоматически заметит смерть воркера (через waitpid) и поднимет новый. Сервис не упадёт.
>
> ---
>
> **Q: Зачем master запускается от root если worker'ы работают от www-data?**
> A: Потому что bind на порты ниже 1024 (80, 443) требует root. После bind master дропает привилегии у воркеров через setuid/setgid.
>
> ---
>
> **Q: Чем `nginx -s stop` отличается от `nginx -s quit`?**
> A: `stop` — TERM, немедленная остановка, текущие запросы обрываются. `quit` — QUIT, graceful: ждёт завершения всех активных запросов, потом выходит.
>
> ---
>
> **Q: Как обновить бинарник Nginx без единой потери запроса?**
> A: Через сигнал USR2 — запускается новый master параллельно со старым. Затем WINCH старому master'у — его воркеры плавно завершаются. Затем QUIT старому master'у. Оба master'а работают параллельно на этапе перехода.
>
> ---
>
> **Q: Как посчитать максимальное количество клиентов которое выдержит Nginx?**
> A: `max_clients = worker_processes × worker_connections`. При `worker_processes auto` (4 ядра) и `worker_connections 1024` — максимум 4096 одновременных соединений.

---

## Связанные темы

- [[02 Event loop и epoll]] — как один worker держит тысячи соединений
- [[03 worker_processes и worker_connections]] — тюнинг конфигурации
- [[04 Фазы обработки запроса]] — что worker делает с каждым запросом
