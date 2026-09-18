# 01 Базовый hardening

**Тема:** Безопасность  
**Раздел:** HTTP Веб серверы → Nginx → Безопасность, логи, Docker → Безопасность  
**Теги:** #nginx #hardening #безопасность #server_tokens

---

## Теория

### server_tokens off — не раскрывать версию Nginx

```nginx
http {
    server_tokens off;
}
```

По умолчанию Nginx добавляет свою версию в заголовок `Server` и на страницы ошибок:

```
# С server_tokens on (дефолт):
Server: nginx/1.25.3

# С server_tokens off:
Server: nginx
```

Зачем это важно: атакующий, зная точную версию, может целенаправленно использовать известные уязвимости именно для этой версии. Это не серьёзная защита сама по себе (версию можно определить другими способами), но это убирает "бесплатную информацию" из каждого ответа сервера.

```nginx
# Дополнительно — убрать версию Nginx со страниц ошибок полностью
server_tokens off;

# Если нужен совсем кастомный заголовок Server (требует nginx-plus или модуль headers-more)
# more_set_headers "Server: MyApp";
```

---

### Скрыть заголовки от upstream — proxy_hide_header

```nginx
location /api/ {
    proxy_pass http://backend;

    proxy_hide_header X-Powered-By;     # убрать "X-Powered-By: Python/3.11"
    proxy_hide_header X-AspNet-Version; # убрать технологический стек backend
    proxy_hide_header Server;           # убрать заголовок Server от upstream
}
```

Backend часто добавляет заголовки, раскрывающие технологический стек (`X-Powered-By: Express`, `X-Powered-By: PHP/8.1`). Nginx как reverse proxy может скрыть их от клиента через `proxy_hide_header`.

---

### deny/allow по IP — ограничение доступа

```nginx
# Разрешить только внутреннюю сеть
location /admin/ {
    allow 10.0.0.0/8;
    allow 192.168.0.0/16;
    allow 127.0.0.1;
    deny all;
}
```

> [!important] Порядок имеет значение
> Nginx проверяет правила `allow`/`deny` **сверху вниз** и останавливается на первом совпадении. `deny all` в конце — это "отклонить всё, что не попало под предыдущие allow". Если поставить `deny all` первым — все будут отклонены, включая разрешённые IP.

```nginx
# Закрыть доступ к служебным файлам
location ~ /\. {
    deny all;  # запрещает доступ к .git, .env, .htpasswd и т.п.
}

location ~ ~$ {
    deny all;  # запрещает доступ к backup-файлам редакторов (*~)
}
```

---

### Ограничение HTTP-методов

```nginx
location /api/ {
    limit_except GET POST {
        deny all;
    }
}
```

`limit_except` разрешает только перечисленные методы, все остальные (`DELETE`, `PUT`, `PATCH`, `TRACE`, `OPTIONS`) получают `403 Forbidden`. Полезно для публичных эндпоинтов, которые должны принимать только конкретные типы запросов.

> [!warning] TRACE-метод — отдельная история
> HTTP TRACE можно использовать для Cross-Site Tracing (XST) атаки в сочетании с XSS. Хорошая практика — явно запрещать его через `limit_except` или на уровне backend.

---

### Защита от больших запросов

```nginx
http {
    client_max_body_size    10m;    # максимальный размер тела запроса
    client_body_timeout     10s;    # таймаут между кусками тела
    client_header_timeout   10s;    # таймаут на получение заголовков
    large_client_header_buffers 4 8k; # для запросов с большими заголовками (JWT)
}
```

Эти директивы не только про производительность, но и про защиту:
- `client_max_body_size` — защита от попытки загрузить огромный файл, исчерпав место на диске/память
- Таймауты — защита от Slowloris (атака медленными соединениями, разобрана в [[03 Буферизация и таймауты proxy]])

---

### Geo-блокировка — запрет по стране

```nginx
http {
    geo $blocked_country {
        default 0;
        # Диапазоны IP конкретных стран — вручную или через MaxMind GeoIP2
        # (подробнее про geo-модуль в [[05 Модульная архитектура]])
    }

    server {
        if ($blocked_country) {
            return 403;
        }
    }
}
```

Для реальной гео-блокировки по базе данных IP-адресов нужен модуль `ngx_http_geoip2_module` с базой MaxMind GeoLite2 — это тот же dynamic-module паттерн из [[05 Модульная архитектура]].

---

### Полный чек-лист базового hardening

```nginx
http {
    server_tokens off;

    # Клиентские буферы и таймауты
    client_max_body_size        10m;
    client_body_timeout         10s;
    client_header_timeout       10s;
    large_client_header_buffers 4 8k;
    send_timeout                10s;

    server {
        # Скрыть заголовки backend
        proxy_hide_header X-Powered-By;

        # Закрыть скрытые файлы
        location ~ /\. {
            deny all;
            access_log off;
            log_not_found off;
        }

        # Ограничить методы на API
        location /api/ {
            limit_except GET POST PUT DELETE PATCH {
                deny all;
            }
            proxy_pass http://backend;
        }

        # Закрыть admin
        location /admin/ {
            allow 10.0.0.0/8;
            deny all;
        }
    }
}
```

---

## Практика

### Задание 1 — убедиться что server_tokens скрывает версию

```bash
# С server_tokens on (дефолт)
curl -I http://localhost:8080/
# Server: nginx/1.XX.X  ← видна версия

# После server_tokens off
sudo nginx -t && sudo nginx -s reload
curl -I http://localhost:8080/
# Server: nginx  ← версия скрыта
```

### Задание 2 — проверить deny/allow на практике

```nginx
server {
    listen 8080;

    location /private/ {
        allow 127.0.0.1;
        deny all;
        return 200 "access granted\n";
    }
}
```

```bash
sudo nginx -t && sudo nginx -s reload

curl http://localhost:8080/private/     # 200 — 127.0.0.1 разрешён
curl -H "X-Real-IP: 1.2.3.4" http://localhost:8080/private/  # всё равно 200
# (X-Real-IP — это заголовок, allow/deny смотрит на реальный IP соединения)
```

### Задание 3 — заблокировать .git и проверить

```nginx
location ~ /\.git {
    deny all;
}
```

```bash
sudo mkdir -p /var/www/html/.git
sudo nginx -t && sudo nginx -s reload
curl -I http://localhost:8080/.git/config
# 403 Forbidden — директория закрыта
```

---

> [!question]- Вопросы для собеса
>
> **Q: Зачем server_tokens off, если версию Nginx можно определить другими способами?**
> A: Это принцип security through obscurity как дополнительный слой, не основная защита. Убирает "бесплатную" информацию из каждого ответа сервера — атакующий, знающий точную версию, может целенаправленно использовать именно её CVE без дополнительной разведки. Маленькое действие, которое усложняет жизнь автоматизированным сканерам.
>
> ---
>
> **Q: Что делает proxy_hide_header и зачем он нужен при reverse proxy?**
> A: Скрывает заголовки, которые backend добавляет в ответ, не передавая их клиенту. Используется для скрытия технологического стека — заголовков вроде `X-Powered-By: Express` или `X-AspNet-Version`, которые раскрывают используемые фреймворки и версии runtime.
>
> ---
>
> **Q: В чём смысл `location ~ /\. { deny all; }` и что именно это закрывает?**
> A: Regex-паттерн совпадает с любым путём, содержащим `/.` — то есть скрытыми файлами и директориями Unix (начинающимися с точки). Это закрывает случайно опубликованные `.git`, `.env`, `.htpasswd`, `.ssh` и другие файлы, которые могут оказаться в публичном webroot — довольно частая ошибка при деплое.
>
> ---
>
> **Q: Как работает limit_except и чем он отличается от простого if ($request_method)?**
> A: `limit_except` — специальная директива, разрешающая только перечисленные HTTP-методы и запрещающая все остальные. В отличие от `if ($request_method)`, `limit_except` поддерживает не только `deny`, но и полноценный вложенный блок с любыми директивами (например, `auth_basic` именно для нестандартных методов). Это более чистый, семантически верный способ ограничения методов.
>
> ---
>
> **Q: Почему порядок allow/deny важен и что будет если поставить deny all первым?**
> A: Nginx проверяет правила сверху вниз и останавливается на первом совпадении. Если `deny all` стоит первым — все запросы, включая разрешённые IP, будут отклонены, потому что `deny all` совпадёт с любым IP раньше, чем дойдёт до `allow`. `deny all` всегда должен идти последним как "catch-all" для всего, что не попало под явные `allow`.

---

## Связанные темы

- [[00 Безопасность — Индекс]] — оглавление блока
- [[02 Защита от типовых атак]] — следующий топик, HTTP-заголовки безопасности
- [[02 OCSP stapling и HSTS]] — HSTS тоже заголовок безопасности
- [[01 limit_req — ограничение частоты запросов]] — rate limiting как защита
