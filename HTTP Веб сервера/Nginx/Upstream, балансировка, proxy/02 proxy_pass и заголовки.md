# 02 proxy_pass и заголовки

**Тема:** Upstream, балансировка, proxy  
**Раздел:** HTTP Веб серверы → Nginx → Upstream, балансировка, proxy  
**Теги:** #nginx #proxy_pass #заголовки #reverse-proxy

---

## Теория

### Базовый синтаксис

```nginx
location /api/ {
    proxy_pass http://backend;
}

# или напрямую на IP:port, без upstream-группы
location /api/ {
    proxy_pass http://10.0.0.1:8000;
}
```

`proxy_pass` — директива, которая передаёт запрос на upstream (backend-сервер или группу серверов). Это содержимое фазы CONTENT (см. [[04 Фазы обработки запроса]]).

---

### Слеш в конце URI — самая частая ловушка proxy_pass

Это один из самых известных "гочей" в Nginx — поведение кардинально различается в зависимости от наличия `/` после адреса upstream в `proxy_pass`.

#### Без слеша на конце proxy_pass — URI передаётся целиком

```nginx
location /api/ {
    proxy_pass http://backend;
}
```

```
Запрос:  /api/users/42
Backend получает:  /api/users/42   (location-префикс /api/ НЕ убирается)
```

#### Со слешем на конце proxy_pass — location-префикс заменяется

```nginx
location /api/ {
    proxy_pass http://backend/;
}
```

```
Запрос:  /api/users/42
Backend получает:  /users/42   (префикс /api/ заменён на /, т.е. вырезан)
```

#### Наглядное сравнение

```nginx
# Вариант A — без слеша
location /api/ {
    proxy_pass http://backend;
}
# /api/users  →  backend получает /api/users

# Вариант B — со слешем
location /api/ {
    proxy_pass http://backend/;
}
# /api/users  →  backend получает /users

# Вариант C — слеш + дополнительный путь
location /api/ {
    proxy_pass http://backend/v2/;
}
# /api/users  →  backend получает /v2/users
```

> [!important] Правило для запоминания
> Если в `proxy_pass` после адреса backend указан **путь** (хотя бы `/`) — этот путь **заменяет** часть URI, совпавшую с `location`. Если пути нет вообще (`proxy_pass http://backend;`, без завершающего символа после имени upstream) — URI передаётся **полностью как есть**, без вырезания.

> [!warning] Особый случай — regex location
> Если `location` задан через regex (`~` или `~*`), Nginx **не может** автоматически вырезать совпавшую часть — в этом случае `proxy_pass` должен передавать URI целиком (без пути после адреса backend), а нужная трансформация делается через `rewrite` перед `proxy_pass`.
> ```nginx
> location ~ ^/api/(.*)$ {
>     rewrite ^/api/(.*)$ /$1 break;
>     proxy_pass http://backend;
> }
> ```

---

### proxy_pass с переменной — отдельное поведение

```nginx
location /api/ {
    set $backend_url "http://backend";
    proxy_pass $backend_url;
}
```

Если `proxy_pass` использует переменную — URI **всегда** передаётся полностью, без какого-либо автоматического вырезания префикса, независимо от наличия слеша. Это частый источник путаницы при динамическом выборе backend (как в [[04 Переменные и map]]).

---

### Стандартные заголовки, которые нужно прокидывать вручную

По умолчанию, когда Nginx проксирует запрос, backend видит соединение **от самого Nginx**, а не от реального клиента — IP, протокол, оригинальный Host теряются, если их явно не передать.

```nginx
location /api/ {
    proxy_pass http://backend;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

#### Разбор каждого заголовка

**`Host $host`**
Без этого backend увидит `Host: backend-internal-address` вместо реального домена, которым пользовался клиент. Критично для приложений, которые строят абсолютные URL на основе Host (редиректы, генерация ссылок).

**`X-Real-IP $remote_addr`**
Без этого backend видит IP самого Nginx как IP "клиента" — все запросы выглядят так, будто пришли с одного адреса (адреса Nginx). Ломает rate limiting, геолокацию, логирование на уровне приложения.

**`X-Forwarded-For $proxy_add_x_forwarded_for`**
```nginx
# $proxy_add_x_forwarded_for — это X-Forwarded-For от клиента + $remote_addr,
# через запятую. Если запрос прошёл через несколько прокси —
# в заголовке накапливается вся цепочка IP-адресов.

# Не путать с просто $remote_addr — если используешь
# несколько прокси один за другим, $proxy_add_x_forwarded_for
# сохраняет историю, а ручная подстановка $remote_addr её обрывает.
```

**`X-Forwarded-Proto $scheme`**
Без этого backend не знает, был ли изначальный запрос HTTP или HTTPS (потому что между Nginx и backend соединение часто обычный HTTP, даже если клиент использовал HTTPS — SSL termination на Nginx). Критично для логики типа "редиректить на https если не https" — без этого заголовка backend решит, что всё уже http, и создаст бесконечный редирект-луп.

---

### Готовый шаблон — вынести заголовки в отдельный файл

Поскольку один и тот же набор заголовков нужен почти в каждом proxy_pass location — стандартная практика вынести их в отдельный конфиг-файл и подключать через `include`.

```nginx
# /etc/nginx/snippets/proxy_params.conf
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
proxy_http_version 1.1;
```

```nginx
server {
    location /api/ {
        proxy_pass http://backend;
        include /etc/nginx/snippets/proxy_params.conf;
    }

    location /admin/ {
        proxy_pass http://admin_backend;
        include /etc/nginx/snippets/proxy_params.conf;
        # можно добавить что-то ещё специфичное для этого location
        proxy_set_header X-Admin-Zone "true";
    }
}
```

> [!info] Связь с ловушкой наследования
> Это прямое практическое решение проблемы, разобранной в [[05 Контекст location и наследование]] — наследование `proxy_set_header` работает "всё или ничего". Вынос в `include`-файл решает это: каждый location подключает один и тот же базовый набор явно, без риска что-то потерять при добавлении своего заголовка.

---

### WebSocket — отдельный случай проксирования

```nginx
location /ws/ {
    proxy_pass http://backend;

    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";

    # таймауты для долгоживущих соединений
    proxy_read_timeout 3600s;
}
```

WebSocket начинается как обычный HTTP-запрос с заголовками `Upgrade: websocket` и `Connection: Upgrade`, после чего соединение "переключается" в текущий протокол. Nginx должен явно прокинуть оба заголовка, иначе backend не поймёт, что клиент хочет апгрейд соединения, и WebSocket не установится.

> [!info] Актуально для твоего стека
> Раз ты настраивал WebSocket support для chat-service — это именно этот механизм. `proxy_read_timeout` тут особенно важен: дефолтный таймаут (60s) разорвёт долгоживущее WS-соединение, если нет активности дольше минуты.

---

## Практика

### Задание 1 — продемонстрировать разницу слеша на практике

```nginx
upstream test_backend { server 127.0.0.1:9000; }

server {
    listen 8080;

    location /no-slash/ {
        proxy_pass http://test_backend;
    }

    location /with-slash/ {
        proxy_pass http://test_backend/;
    }
}
```

```bash
# Echo-сервер, который печатает полученный путь
python3 -c "
import http.server
class H(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.end_headers()
        self.wfile.write(self.path.encode())
http.server.HTTPServer(('', 9000), H).serve_forever()
" &

sudo nginx -t && sudo nginx -s reload

curl http://localhost:8080/no-slash/users/42
# Backend получит: /no-slash/users/42

curl http://localhost:8080/with-slash/users/42
# Backend получит: /users/42
```

### Задание 2 — проверить какие заголовки реально доходят до backend

```nginx
location /api/ {
    proxy_pass http://test_backend;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

```bash
# Расширить echo-сервер, чтобы печатал все заголовки (или использовать httpbin локально)
curl -H "X-Test: hello" http://localhost:8080/api/ -v
```

### Задание 3 — собрать snippets/proxy_params.conf и переиспользовать в 2 location

Создать файл `proxy_params.conf` с базовым набором заголовков, подключить через `include` в двух разных `location`, убедиться через `nginx -T` что оба получили одинаковый набор директив.

---

> [!question]- Вопросы для собеса
>
> **Q: В чём разница между `proxy_pass http://backend;` и `proxy_pass http://backend/;` для location `/api/`?**
> A: Без слеша — URI передаётся backend'у полностью, включая префикс `/api/`. Со слешем — префикс `/api/`, совпавший с location, вырезается и заменяется на `/` (или на путь, указанный после слеша). Это одна из самых частых причин неработающего проксирования в проде.
>
> ---
>
> **Q: Почему нельзя использовать вырезание префикса (слеш в proxy_pass) с location, заданным через regex?**
> A: Потому что Nginx не может автоматически определить, какую часть URI "вырезать" при regex-совпадении — в отличие от префиксного location, где совпавшая часть однозначна. Для regex-location нужно явно использовать `rewrite` перед `proxy_pass`, и сам `proxy_pass` указывается без пути.
>
> ---
>
> **Q: Зачем нужен заголовок X-Forwarded-Proto и что будет, если его не передать?**
> A: Backend узнаёт, был ли изначальный запрос клиента по HTTP или HTTPS, даже если соединение между Nginx и backend идёт по обычному HTTP (SSL termination на Nginx). Без него логика "редиректить на https, если запрос не https" в приложении может создать бесконечный редирект-луп, потому что backend всегда видит соединение как http.
>
> ---
>
> **Q: В чём разница между X-Real-IP и X-Forwarded-For?**
> A: `X-Real-IP` обычно содержит один IP — реального клиента. `X-Forwarded-For` (через `$proxy_add_x_forwarded_for`) накапливает цепочку IP-адресов всех прокси, через которые прошёл запрос, через запятую — полезно когда запрос проходит через несколько слоёв проксирования (например CDN → Nginx → backend).
>
> ---
>
> **Q: Что нужно добавить в location, чтобы корректно проксировать WebSocket-соединение?**
> A: `proxy_http_version 1.1;`, `proxy_set_header Upgrade $http_upgrade;`, `proxy_set_header Connection "upgrade";`. Без них Nginx не передаст backend'у информацию о том, что клиент запрашивает апгрейд протокола, и WebSocket-handshake не пройдёт.

---

## Связанные темы

- [[00 Upstream, балансировка, proxy — Индекс]] — оглавление темы
- [[01 Upstream-блок и балансировка]] — предыдущий топик
- [[05 Контекст location и наследование]] — ловушка наследования proxy_set_header, которую решает include-снипет
- [[03 Буферизация и таймауты proxy]] — следующий топик
