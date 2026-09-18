# 04 Переменные и map

**Тема:** Директивы location  
**Раздел:** HTTP Веб серверы → Nginx → Директивы location  
**Теги:** #nginx #переменные #map #set #geo

---

## Теория

### Переменные в Nginx — общая идея

Переменные в Nginx начинаются с `$` и вычисляются **во время обработки запроса**, не при чтении конфига. Большинство из них — встроенные (предоставляются модулями), но можно создавать и свои через `set` или `map`.

```nginx
location / {
    add_header X-Debug-URI $request_uri;
    # $request_uri вычисляется заново для КАЖДОГО запроса
}
```

---

### Встроенные переменные — самые используемые

#### $request_uri — полный URI как пришёл от клиента

```nginx
# Запрос: GET /api/users?page=2&limit=10 HTTP/1.1

$request_uri      → /api/users?page=2&limit=10   (включая query string, НЕ декодированный)
$uri               → /api/users                   (без query string, после rewrite)
$args / $query_string → page=2&limit=10           (только query-параметры)
```

> [!warning] $uri может отличаться от $request_uri
> `$uri` — это URI **после** обработки rewrite-правил и нормализации (например, схлопывания `//` в `/`). `$request_uri` — оригинальный, как прислал клиент, **никогда не меняется** в течение обработки запроса, даже после rewrite. Полезно для логирования "что реально запросил клиент".

#### $host — какой хост запрашивал клиент

```nginx
$host          → значение из Host-заголовка, без порта,
                  в нижнем регистре, или server_name если Host отсутствует
$http_host     → сырое значение заголовка Host как есть (включая порт, если указан)
```

```nginx
server {
    server_name example.com;

    location / {
        add_header X-Host-Used $host;
        # Запрос с Host: EXAMPLE.com:8080 → $host = example.com
        # (порт отброшен, регистр приведён к нижнему)
    }
}
```

#### Другие часто используемые переменные

| Переменная | Значение |
|---|---|
| `$remote_addr` | IP клиента (либо реального клиента, либо ближайшего прокси) |
| `$scheme` | `http` или `https` |
| `$request_method` | `GET`, `POST`, и т.д. |
| `$status` | код ответа (доступен в log_format) |
| `$arg_NAME` | значение конкретного query-параметра, например `$arg_page` |
| `$cookie_NAME` | значение конкретного cookie |
| `$http_NAME` | значение произвольного заголовка запроса (`$http_user_agent`) |
| `$sent_http_NAME` | значение заголовка ответа |
| `$document_root` | путь из директивы `root` для текущего location |
| `$request_time` | время обработки запроса (для логов производительности) |

---

### set — создание собственной переменной

```nginx
location /api/ {
    set $backend_pool "default";

    if ($http_x_canary = "true") {
        set $backend_pool "canary";
    }

    proxy_pass http://$backend_pool;
}
```

`set` создаёт переменную в текущем контексте (и доступна она ниже по вложенности). Часто используется вместе с `if`, хотя сам по себе `if` в Nginx имеет [известные ограничения](https://nginx.org/en/docs/http/ngx_http_rewrite_module.html#if) — внутри него можно использовать не все директивы.

> [!warning] "if is evil" — известная особенность Nginx
> `if` внутри `location` ведёт себя не как обычный условный оператор — он может работать непредсказуемо в сочетании с некоторыми директивами (особенно с `proxy_pass`, `add_header`, `try_files`). Для условной логики **в большинстве случаев предпочтительнее `map`**, а не `if` — он быстрее (вычисляется один раз для пары "запрос → переменная", без нагрузки на каждую фазу) и не имеет этих ограничений.

---

### map — основной инструмент условной логики

`map` объявляется в контексте `http {}` (на уровень выше, чем server) и создаёт новую переменную на основе значения другой переменной.

```nginx
http {
    map $http_user_agent $is_mobile {
        default       0;
        ~*android     1;
        ~*iphone      1;
        ~*ipad        1;
    }

    server {
        location / {
            if ($is_mobile) {
                rewrite ^ /mobile$request_uri last;
            }
        }
    }
}
```

#### Синтаксис map

```nginx
map $source_variable $new_variable {
    default     значение_по_умолчанию;
    ключ1       значение1;
    ключ2       значение2;
    ~regex      значение3;    # ~ — regex-ключ, чувствителен к регистру
    ~*regex     значение4;    # ~* — regex без учёта регистра
}
```

#### Практический пример — выбор upstream по заголовку

```nginx
http {
    map $http_x_api_version $backend_pool {
        default   "backend_v1";
        "v2"      "backend_v2";
        "v3-beta" "backend_v3_canary";
    }

    upstream backend_v1 { server 10.0.0.1:8000; }
    upstream backend_v2 { server 10.0.0.2:8000; }
    upstream backend_v3_canary { server 10.0.0.3:8000; }

    server {
        location /api/ {
            proxy_pass http://$backend_pool;
        }
    }
}
```

#### Практический пример — управление CORS заголовками по origin

```nginx
http {
    map $http_origin $cors_origin {
        default                       "";
        "~^https://app\.example\.com$" $http_origin;
        "~^https://admin\.example\.com$" $http_origin;
    }

    server {
        location /api/ {
            add_header Access-Control-Allow-Origin $cors_origin;
            proxy_pass http://backend;
        }
    }
}
```

#### Практический пример — нормализация значений для логов

```nginx
http {
    map $status $loggable {
        ~^[23]  0;   # 2xx и 3xx — не логировать (успешные)
        default 1;   # всё остальное — логировать
    }

    server {
        access_log /var/log/nginx/errors_only.log combined if=$loggable;
    }
}
```

---

### geo — похожий механизм, но для IP-адресов

```nginx
http {
    geo $is_internal {
        default         0;
        10.0.0.0/8      1;
        192.168.0.0/16  1;
        127.0.0.1       1;
    }

    server {
        location /admin/ {
            if ($is_internal = 0) {
                return 403;
            }
        }
    }
}
```

`geo` работает аналогично `map`, но специализирован под IP-адреса (CIDR-нотация из коробки) и по умолчанию использует `$remote_addr` как источник, если не указана другая переменная явно.

```nginx
geo $remote_addr $country_hint {
    default        "unknown";
    1.2.3.0/24      "RU";
    5.6.7.0/24      "US";
}
```

> [!info] geo vs GeoIP-модуль
> `geo` — встроенный, работает только с диапазонами, которые ты сам прописал вручную. Для реального определения страны по IP по базе данных (MaxMind GeoLite2) используется отдельный модуль `ngx_http_geoip2_module` (динамический, см. [[05 Модульная архитектура]]), а не `geo`.

---

### map vs if — когда что использовать

| | `map` | `if` |
|---|---|---|
| Где объявляется | в `http {}`, один раз | в `server {}`/`location {}`, может повторяться |
| Производительность | быстрее — хэш-таблица или быстрый regex-поиск | медленнее, проверяется на каждый запрос внутри location |
| Ограничения | нет проблем совместимости | известные баги с proxy_pass/add_header/try_files внутри if |
| Применение | выбор значения из набора вариантов | как правило, лучше избегать в пользу map + переменная |

---

## Практика

### Задание 1 — map для определения мобильного клиента

```nginx
http {
    map $http_user_agent $is_mobile {
        default     0;
        ~*android   1;
        ~*iphone    1;
    }

    server {
        listen 8080;
        location / {
            add_header X-Is-Mobile $is_mobile;
            return 200 "mobile: $is_mobile\n";
        }
    }
}
```

```bash
sudo nginx -t && sudo nginx -s reload

curl -A "Mozilla/5.0 (iPhone; CPU iPhone OS 17_0)" http://localhost:8080/
curl -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64)" http://localhost:8080/
```

### Задание 2 — geo для внутренней сети

```nginx
http {
    geo $is_internal {
        default     0;
        127.0.0.1   1;
    }

    server {
        listen 8080;
        location /admin/ {
            if ($is_internal = 0) {
                return 403 "access denied\n";
            }
            return 200 "welcome, internal user\n";
        }
    }
}
```

```bash
sudo nginx -t && sudo nginx -s reload
curl http://localhost:8080/admin/   # должен пройти (127.0.0.1)
```

### Задание 3 — собственная переменная через set + map вместе

Реализовать выбор upstream-пула на основе заголовка `X-Api-Version` (как в теоретическом примере), проверить через `curl -H "X-Api-Version: v2"`.

---

> [!question]- Вопросы для собеса
>
> **Q: Чем `$uri` отличается от `$request_uri`?**
> A: `$request_uri` — оригинальный URI как пришёл от клиента, включая query string, никогда не меняется в процессе обработки запроса. `$uri` — текущий URI после возможных rewrite-правил и нормализации, без query string.
>
> ---
>
> **Q: Почему рекомендуется использовать `map` вместо `if` для условной логики?**
> A: `map` объявляется один раз на уровне http и вычисляется эффективно (как хэш-таблица или быстрый regex-поиск), не создавая нагрузки на каждой фазе обработки. `if` внутри location проверяется на каждый запрос и имеет известные проблемы совместимости с некоторыми директивами — например, непредсказуемое поведение в сочетании с `proxy_pass` или `add_header`.
>
> ---
>
> **Q: В каком контексте объявляется директива map и почему именно там?**
> A: В контексте `http {}`, а не `server` или `location`, потому что созданная переменная может переиспользоваться сразу в нескольких server-блоках — аналогично логике размещения `upstream` в http, разобранной в [[03 Контекст http]].
>
> ---
>
> **Q: Чем geo отличается от map?**
> A: `geo` — специализированная версия map именно для IP-адресов, поддерживает CIDR-нотацию из коробки и по умолчанию берёт значение из `$remote_addr`, если источник не указан явно. Для реального геолокационного определения страны по базе данных используется отдельный модуль geoip/geoip2, а не geo — geo работает только с вручную прописанными диапазонами.
>
> ---
>
> **Q: Приведи пример практического использования map в проксировании запросов.**
> A: Выбор upstream-пула на основе заголовка запроса — например, маршрутизация на canary-окружение по заголовку `X-Api-Version`, где `map` сопоставляет значение заголовка с именем upstream-группы, а затем `proxy_pass http://$backend_pool;` использует получившуюся переменную.

---

## Связанные темы

- [[00 Директивы location — Индекс]] — оглавление темы
- [[03 Named locations]] — предыдущий топик
- [[03 Контекст http]] — почему map/upstream объявляются именно в http
- [[05 Итоговая практика — конфиг с location и map]] — следующий, финальный топик темы
