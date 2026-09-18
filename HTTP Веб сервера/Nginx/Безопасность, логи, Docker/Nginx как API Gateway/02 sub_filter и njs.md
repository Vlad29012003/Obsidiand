# 02 sub_filter и njs

**Тема:** Nginx как API Gateway  
**Раздел:** HTTP Веб серверы → Nginx → Безопасность, логи, Docker → API Gateway  
**Теги:** #nginx #sub_filter #njs #api-gateway

---

## Теория

### Когда стандартных директив не хватает

`proxy_pass`, `limit_req`, `map`, `auth_request` — мощные инструменты, но иногда нужно что-то, чего стандартные директивы не поддерживают:

- Заменить URL в теле HTML-ответа (например, при смене домена backend)
- Добавить кастомный заголовок на основе сложной бизнес-логики
- Агрегировать данные из нескольких upstream в один ответ
- Парсить тело ответа и принимать решения о маршрутизации на основе его содержимого

Для таких случаев есть два инструмента: `sub_filter` (простая замена строк) и `njs` (полноценный JavaScript в Nginx).

---

### sub_filter — замена строк в ответе

```nginx
location /legacy-api/ {
    proxy_pass http://old-backend;

    sub_filter 'http://internal.corp.example' 'https://api.example.com';
    sub_filter 'old-domain.com' 'new-domain.com';
    sub_filter_once off;           # заменить ВСЕ вхождения, не только первое
    sub_filter_types text/html application/json;  # в каких типах делать замену
}
```

`sub_filter` выполняет простой текстовый поиск-и-замену в теле ответа от backend. Это делается **на лету**, на уровне Nginx, без изменений в backend.

#### Когда полезно

**Замена URL при реверс-проксировании:**
```nginx
# Backend отдаёт ссылки с внутренними адресами,
# нужно заменить их на публичные
sub_filter 'href="http://internal:8080/' 'href="https://public.example.com/';
sub_filter 'action="http://internal:8080/' 'action="https://public.example.com/';
sub_filter_once off;
```

**Добавление аналитики в HTML:**
```nginx
location / {
    proxy_pass http://backend;
    sub_filter '</head>' '<script>window.ANALYTICS_ID="GA-12345"</script></head>';
    sub_filter_once on;  # только первое вхождение </head>
}
```

#### Ограничения sub_filter

- Работает только с **несжатым** контентом — если backend присылает gzip, нужно или отключить сжатие (`proxy_set_header Accept-Encoding "";`), или раздавать сжатие уже после замены
- Только простая замена строк, без regex
- Не подходит для сложной логики

```nginx
location /api/ {
    proxy_pass http://backend;

    # Отключить сжатие от backend (sub_filter работает с plaintext)
    proxy_set_header Accept-Encoding "";

    sub_filter '"version":"v1"' '"version":"v2"';
    sub_filter_once off;
    sub_filter_types application/json;
}
```

---

### njs — JavaScript в Nginx

njs (Nginx JavaScript) — встроенный JavaScript-движок для написания кастомной логики обработки запросов и ответов прямо в Nginx. Это не Node.js — это лёгкий JavaScript-движок, специально написанный для Nginx.

> [!info] njs — dynamic-модуль
> njs не встроен в стандартную сборку Nginx — нужен dynamic-модуль (см. [[05 Модульная архитектура]]):
> ```bash
> apt install nginx-module-njs
> ```
> ```nginx
> load_module modules/ngx_http_js_module.so;
> ```

#### Базовая структура njs-скрипта

```javascript
// /etc/nginx/njs/auth.js

// Функция для генерации подписи запроса
function signRequest(r) {
    const ts = Math.floor(Date.now() / 1000);
    const signature = ts + ':' + r.uri;

    r.headersOut['X-Timestamp'] = ts;
    r.headersOut['X-Signature'] = signature;

    r.return(200);
}

// Функция для маршрутизации на основе тела запроса
function routeByBody(r) {
    r.requestText().then(body => {
        try {
            const data = JSON.parse(body);
            if (data.priority === 'high') {
                r.internalRedirect('/api/priority/');
            } else {
                r.internalRedirect('/api/normal/');
            }
        } catch(e) {
            r.return(400, 'Invalid JSON');
        }
    });
}

export default { signRequest, routeByBody };
```

```nginx
# nginx.conf
load_module modules/ngx_http_js_module.so;

http {
    js_import main from /etc/nginx/njs/auth.js;

    server {
        # Использование функции как content-handler
        location /sign/ {
            js_content main.signRequest;
        }

        # Использование функции для маршрутизации
        location /route/ {
            js_content main.routeByBody;
        }
    }
}
```

---

### njs: практические сценарии

#### Сценарий 1 — добавить HMAC-подпись к запросам на backend

```javascript
// /etc/nginx/njs/hmac.js
import crypto from 'crypto';

function addHmacSignature(r) {
    const secret = process.env.BACKEND_SECRET || 'fallback-secret';
    const ts = Math.floor(Date.now() / 1000).toString();
    const payload = ts + ':' + r.uri;

    const hmac = crypto.createHmac('sha256', secret);
    hmac.update(payload);
    const signature = hmac.digest('hex');

    r.headersOut['X-Timestamp'] = ts;
    r.headersOut['X-Signature'] = signature;

    r.return(200);
}

export default { addHmacSignature };
```

#### Сценарий 2 — валидация JWT без внешнего auth-сервиса

```javascript
// /etc/nginx/njs/jwt.js
function validateJWT(r) {
    const authHeader = r.headersIn.Authorization || '';
    if (!authHeader.startsWith('Bearer ')) {
        r.return(401, 'Missing token');
        return;
    }

    const token = authHeader.slice(7);
    const parts = token.split('.');

    if (parts.length !== 3) {
        r.return(401, 'Invalid token format');
        return;
    }

    try {
        // Декодируем payload (без верификации подписи — для примера)
        const payload = JSON.parse(Buffer.from(parts[1], 'base64url').toString());

        if (payload.exp && payload.exp < Date.now() / 1000) {
            r.return(401, 'Token expired');
            return;
        }

        // Передаём данные из токена дальше
        r.headersOut['X-User-Id'] = String(payload.sub || '');
        r.headersOut['X-User-Role'] = String(payload.role || '');
        r.return(200);
    } catch(e) {
        r.return(401, 'Invalid token');
    }
}

export default { validateJWT };
```

```nginx
location = /jwt-check {
    internal;
    js_content main.validateJWT;
}

location /api/ {
    auth_request /jwt-check;      # комбинация auth_request + njs
    auth_request_set $user_id   $upstream_http_x_user_id;
    auth_request_set $user_role $upstream_http_x_user_role;
    proxy_set_header X-User-Id   $user_id;
    proxy_set_header X-User-Role $user_role;
    proxy_pass http://backend;
}
```

> [!info] auth_request + njs = мощная комбинация
> njs-функция через `js_content` в `internal` location + `auth_request` — позволяет реализовать валидацию JWT прямо в Nginx без отдельного auth-сервиса. Это быстрее (нет network round-trip к auth-сервису) и проще в операционном плане (один сервис меньше).

---

### njs vs Lua — почему njs

В экосистеме Nginx есть также OpenResty (Nginx + Lua-модуль), который традиционно использовался для кастомной логики. njs — более новый, официальный ответ от самого Nginx:

|                    | njs                           | OpenResty (Lua)              |
| ------------------ | ----------------------------- | ---------------------------- |
| Официальность      | официальный модуль Nginx      | сторонний проект             |
| Язык               | JavaScript (ECMAScript 5.1+)  | Lua                          |
| Производительность | немного медленнее Lua         | быстрее                      |
| Простота освоения  | JS знают все                  | Lua — нишевый язык           |
| API                | Nginx-специфичный             | богатый OpenResty API        |
| Пакеты             | ограниченный набор встроенных | обширная LuaRocks экосистема |

Для простых случаев (валидация заголовков, генерация подписей, кастомная маршрутизация) njs достаточен. Для сложного (WebSockets, стриминг, обширная работа с данными) — OpenResty всё ещё сильнее.

---

## Практика

### Задание 1 — базовый sub_filter: замена строки в ответе

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:9000;
    proxy_set_header Accept-Encoding "";   # отключить gzip от backend
    sub_filter '"status":"old"' '"status":"new"';
    sub_filter_once off;
    sub_filter_types application/json;
}
```

```bash
# Backend, возвращающий JSON со "старым" статусом
python3 -c "
import http.server
class H(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.send_header('Content-Type', 'application/json')
        self.end_headers()
        self.wfile.write(b'{\"status\":\"old\", \"data\":\"test\"}')
http.server.HTTPServer(('', 9000), H).serve_forever()
" &

sudo nginx -t && sudo nginx -s reload
curl http://localhost:8080/api/test
# Ожидаем: {"status":"new", "data":"test"}
```

### Задание 2 — установить njs и написать первый скрипт

```bash
apt install nginx-module-njs
```

```nginx
load_module modules/ngx_http_js_module.so;
```

```javascript
// /etc/nginx/njs/hello.js
function hello(r) {
    r.return(200, JSON.stringify({
        message: "Hello from njs!",
        uri: r.uri,
        method: r.method,
        timestamp: Math.floor(Date.now() / 1000)
    }));
}
export default { hello };
```

```nginx
http {
    js_import main from /etc/nginx/njs/hello.js;
    server {
        location /njs-hello {
            js_content main.hello;
        }
    }
}
```

```bash
sudo nginx -t && sudo nginx -s reload
curl http://localhost:8080/njs-hello
```

---

> [!question]- Вопросы для собеса
>
> **Q: Для чего нужна директива sub_filter и какое у неё ключевое ограничение?**
> A: `sub_filter` делает текстовую замену строк в теле ответа от backend на лету — полезно для замены внутренних URL на публичные или добавления кода аналитики в HTML. Ключевое ограничение — работает только с несжатым контентом: если backend отдаёт gzip, нужно отключить сжатие через `proxy_set_header Accept-Encoding ""` перед применением sub_filter.
>
> ---
>
> **Q: Что такое njs и чем он отличается от Node.js?**
> A: njs (Nginx JavaScript) — лёгкий JavaScript-движок, встроенный в Nginx как dynamic-модуль, для написания кастомной логики обработки запросов прямо в Nginx. Не Node.js — нет event loop, нет npm-пакетов, ограниченный API (только то, что нужно для обработки HTTP). Поддерживает ECMAScript 5.1+ с отдельными возможностями более новых версий.
>
> ---
>
> **Q: В чём преимущество использования njs для валидации JWT по сравнению с отдельным auth-сервисом через auth_request?**
> A: Нет дополнительного network round-trip — валидация происходит прямо в Nginx, не нужно ждать ответа от отдельного сервиса. Это снижает latency каждого запроса на время сетевого обращения к auth-сервису (несколько миллисекунд, но при высокой нагрузке ощутимо). Также упрощает инфраструктуру — один сервис меньше для поддержки.
>
> ---
>
> **Q: Можно ли комбинировать auth_request и njs?**
> A: Да, это мощная комбинация — njs-функция через `js_content` в `internal` location используется как обработчик для `auth_request`. Это позволяет реализовать сложную авторизационную логику (декодирование JWT, проверка claims, генерация данных о пользователе) прямо в Nginx без отдельного сервиса, при этом используя стандартный механизм `auth_request` для интеграции с остальными location.

---

## Связанные темы

- [[00 Nginx как API Gateway — Индекс]] — оглавление блока, блок закрыт полностью
- [[01 auth_request — делегированная авторизация]] — предыдущий топик, часто комбинируется с njs
- [[05 Модульная архитектура]] — njs как dynamic-модуль, та же логика load_module
