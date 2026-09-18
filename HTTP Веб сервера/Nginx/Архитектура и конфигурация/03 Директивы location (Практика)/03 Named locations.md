# 03 Named locations

**Тема:** Директивы location  
**Раздел:** HTTP Веб серверы → Nginx → Директивы location  
**Теги:** #nginx #location #namedlocations #internalredirect

---

## Теория

### Что такое named location

```nginx
location @fallback {
    proxy_pass http://backend;
}
```

Location с префиксом `@` — это **именованный location**, который нельзя достичь напрямую по URI запроса. Он не участвует в обычном алгоритме матчинга из [[02 Порядок обработки и приоритеты location]] вообще — на него можно попасть **только изнутри Nginx**, через директивы, которые делают internal redirect.

```bash
# Прямой запрос к named location всегда вернёт 404
curl http://example.com/@fallback
# 404 Not Found — @fallback не URI-путь, это просто имя
```

---

### Зачем нужны named locations

Они решают конкретную задачу: **"если в обычном location что-то пошло не так — перенаправить запрос на другую, заранее определённую логику"**, без редиректа клиенту (это происходит полностью внутри Nginx, клиент даже не узнает).

---

### Сценарий 1 — try_files с fallback

Самое частое применение — классический паттерн для SPA или поиска статических файлов с откатом на бэкенд.

```nginx
location / {
    root /var/www/html;
    try_files $uri $uri/ @backend;
    # если файл не найден на диске — уходим в @backend
}

location @backend {
    proxy_pass http://127.0.0.1:8000;
}
```

```
Запрос: /some/page

1. Nginx ищет файл /var/www/html/some/page       → не найден
2. Nginx ищет директорию /var/www/html/some/page/ → не найдена
3. Внутренний редирект на @backend                → proxy_pass на FastAPI
```

> [!info] Типичный паттерн для SPA (React/Vue)
> ```nginx
> location / {
>     try_files $uri $uri/ /index.html;
>     # не named location, а напрямую файл —
>     # любой не найденный путь отдаёт index.html,
>     # дальше роутингом занимается JS на клиенте
> }
> ```
> Named location тут не обязателен, если "fallback" — это просто статический файл. Named location нужен именно когда fallback — это **сложная логика** (proxy_pass, fastcgi_pass), а не просто другой файл.

---

### Сценарий 2 — error_page с осмысленной обработкой

```nginx
server {
    error_page 502 503 504 @maintenance;

    location @maintenance {
        root /var/www/errors;
        rewrite ^(.*)$ /maintenance.html break;
    }

    location / {
        proxy_pass http://backend;
    }
}
```

Если backend недоступен (502/503/504) — вместо стандартной страницы ошибки Nginx показывает кастомную maintenance-страницу через internal redirect на named location.

---

### Сценарий 3 — auth_request с кастомной обработкой отказа

```nginx
location /private/ {
    auth_request /auth-check;
    error_page 401 = @login_redirect;
    proxy_pass http://backend;
}

location = /auth-check {
    internal;
    proxy_pass http://auth-service/verify;
}

location @login_redirect {
    return 302 /login;
}
```

Если `auth_request` вернул 401 — вместо стандартной страницы 401 Nginx внутренне перенаправляет на `@login_redirect`, который уже делает видимый клиенту редирект на страницу логина.

---

### internal — соседняя, но другая концепция

```nginx
location /auth-check {
    internal;
    proxy_pass http://auth-service/verify;
}
```

`internal` — это **директива**, а не модификатор location (как `@`). Она запрещает прямой внешний доступ к обычному (не named) location — попасть туда можно только через internal redirect (`error_page`, `auth_request`, `X-Accel-Redirect`, `try_files`).

| | `@name` (named location) | `internal` (директива) |
|---|---|---|
| Применяется к | location с именем вместо URI | location с обычным URI-путём |
| Прямой доступ | в принципе невозможен (не URI вообще) | запрещён директивой, даже если URI выглядит обычно |
| Когда использовать | fallback-логика (try_files, error_page) | защита X-Accel-Redirect эндпоинтов, внутренних API |

```nginx
# X-Accel-Redirect — частый кейс с internal
location /protected-files/ {
    internal;
    alias /var/secure-storage/;
}

location /download/ {
    # backend проверяет права доступа, затем говорит nginx
    # отдать файл напрямую через X-Accel-Redirect: /protected-files/...
    proxy_pass http://backend;
}
```

---

### Named location нельзя вложить как обычный

```nginx
# НЕЛЬЗЯ — named location не может содержать вложенные обычные location
location @fallback {
    location /nested/ {  # ОШИБКА конфигурации
        ...
    }
}
```

Named locations — листовые узлы маршрутизации, предназначены для конкретного действия (обычно `proxy_pass`, `fastcgi_pass`, `return`, `rewrite`), не для дальнейшего ветвления.

---

## Практика

### Задание 1 — try_files с named location fallback

```nginx
server {
    listen 8080;
    root /var/www/test;

    location / {
        try_files $uri $uri/ @api;
    }

    location @api {
        return 200 "fallback to API logic\n";
    }
}
```

```bash
sudo mkdir -p /var/www/test
sudo nginx -t && sudo nginx -s reload

# Несуществующий файл — должен попасть в @api
curl http://localhost:8080/nonexistent
```

### Задание 2 — проверить что named location недостижим напрямую

```bash
curl -v http://localhost:8080/@api
# Ожидаем 404 — @api не воспринимается как URI вообще
```

### Задание 3 — кастомная страница для 502/503

```nginx
server {
    listen 8080;

    error_page 502 503 @maintenance;

    location @maintenance {
        return 503 "Сервис временно недоступен, идут технические работы\n";
    }

    location / {
        proxy_pass http://127.0.0.1:9999;  # заведомо недоступный порт
    }
}
```

```bash
sudo nginx -t && sudo nginx -s reload
curl http://localhost:8080/
# Должны увидеть кастомное сообщение, а не стандартную страницу 502
```

---

> [!question]- Вопросы для собеса
>
> **Q: Что такое named location и чем он принципиально отличается от обычного?**
> A: Named location (`location @name`) не привязан к URI и не участвует в обычном алгоритме матчинга по запросу. Попасть в него можно только изнутри Nginx через internal redirect — например, через `try_files`, `error_page`, `auth_request`. Прямой внешний запрос к нему всегда вернёт 404.
>
> ---
>
> **Q: Приведи практический пример использования named location.**
> A: Классический паттерн — `try_files $uri $uri/ @backend;` в location `/`, где `@backend` делает `proxy_pass` на приложение. Если статический файл с таким URI не найден на диске — Nginx внутренне перенаправляет запрос на проксирование, без видимого клиенту редиректа.
>
> ---
>
> **Q: В чём разница между named location (`@name`) и директивой `internal`?**
> A: `@name` — это location, у которого вместо URI стоит произвольное имя, в принципе недостижимый напрямую, потому что не является URI-путём. `internal` — директива, применяемая к location с обычным URI-путём, которая запрещает прямой внешний доступ к нему (доступ возможен только через internal redirect), хотя синтаксически он выглядит как обычный URI-based location.
>
> ---
>
> **Q: Можно ли вложить обычный location внутрь named location?**
> A: Нет, named location — листовой узел маршрутизации. Он предназначен для конкретного финального действия (proxy_pass, return, rewrite), а не для дальнейшего ветвления через вложенные location.
>
> ---
>
> **Q: Назови директивы, которые могут инициировать internal redirect на named location.**
> A: `try_files` (fallback при ненайденном файле), `error_page` (обработка кода ошибки), `auth_request` (после результата проверки авторизации, через `error_page 401 = @...`), `X-Accel-Redirect` (заголовок ответа от upstream, указывающий Nginx отдать другой внутренний ресурс).

---

## Связанные темы

- [[00 Директивы location — Индекс]] — оглавление темы
- [[02 Порядок обработки и приоритеты location]] — алгоритм матчинга, в котором named location не участвует
- [[04 Фазы обработки запроса]] — internal redirect повторно прогоняет запрос через фазы
- [[04 Переменные и map]] — следующий топик
