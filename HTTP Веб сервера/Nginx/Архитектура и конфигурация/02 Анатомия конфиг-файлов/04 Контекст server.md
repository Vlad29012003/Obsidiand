# 04 Контекст server

**Тема:** Анатомия конфиг-файлов  
**Раздел:** HTTP Веб серверы → Nginx → Анатомия конфиг-файлов  
**Теги:** #nginx #конфигурация #server #virtualhosting

---

## Теория

### Место server в иерархии

```
http { }
 │
 ├── server { }    ← виртуальный хост 1 (например api.example.com)
 │    └── location { }
 │
 ├── server { }    ← виртуальный хост 2 (например admin.example.com)
 │    └── location { }
 │
 └── server { }    ← виртуальный хост 3 (например example.com на другом порту)
      └── location { }
```

`server {}` — это **виртуальный хост**. Один физический Nginx-инстанс может обслуживать множество независимых "сайтов" — каждый в своём `server {}` блоке, со своими настройками, своим `server_name`, своими `location`.

---

### listen — на чём слушаем

```nginx
server {
    listen 80;                    # IPv4, любой интерфейс, порт 80
    listen 443 ssl;                # с TLS
    listen [::]:80;                # IPv6
    listen 127.0.0.1:8080;         # конкретный IP + порт
    listen 80 default_server;      # этот server — дефолтный для порта 80
}
```

**Что может идти после порта:**

| Параметр         | Значение                                                                                                    |
| ---------------- | ----------------------------------------------------------------------------------------------------------- |
| `ssl`            | этот listen принимает TLS-соединения                                                                        |
| `http2`          | включает HTTP/2 на этом listen (nginx ≥ 1.25 — синтаксис изменился, теперь отдельная директива `http2 on;`) |
| `default_server` | этот server обрабатывает запросы, если ни один server_name не совпал                                        |
| `backlog=511`    | размер очереди ожидающих accept() соединений на уровне ОС                                                   |

---

### server_name — как выбирается нужный хост

#### Шаг 1: Nginx сначала матчит по IP:port (listen)

Если на одном порту слушает несколько `server {}` блоков — отбираются только подходящие по `listen`.

#### Шаг 2: Среди них матчит по Host-заголовку (server_name)

```nginx
server {
    listen 80;
    server_name api.example.com;
    # обработает запросы с Host: api.example.com
}

server {
    listen 80;
    server_name admin.example.com;
    # обработает запросы с Host: admin.example.com
}
```

```bash
curl -H "Host: api.example.com" http://server-ip/
# Попадёт в первый server-блок, несмотря на то что IP один и тот же
```

#### Типы совпадений server_name

```nginx
server_name example.com;              # точное совпадение
server_name *.example.com;            # wildcard слева (любой поддомен)
server_name www.example.*;            # wildcard справа (любой TLD)
server_name ~^(?<subdomain>.+)\.example\.com$;  # regex с захватом группы
```

**Приоритет совпадений** (от высшего к низшему):
1. Точное совпадение (`example.com`)
2. Самый длинный wildcard слева (`*.example.com`)
3. Самый длинный wildcard справа (`www.example.*`)
4. Первое совпадение по regex (`~...`) в порядке объявления в файле

---

### default_server — что если ничего не совпало

```nginx
server {
    listen 80 default_server;
    server_name _;          # условное обозначение "поймать всё остальное"
    return 444;             # закрыть соединение без ответа (нестандартный код)
}

server {
    listen 80;
    server_name example.com;
    # обычная логика
}
```

Если флаг `default_server` нигде не указан явно — Nginx использует **первый** `server {}` блок, объявленный в конфиге для этого listen, как дефолтный.

> [!warning] Частая ошибка в production
> Если не настроить явный `default_server`, который отклоняет запрос (`return 444;`), при сканировании по голому IP (без правильного Host-заголовка) Nginx отдаст содержимое **первого попавшегося** сайта в конфиге — это может случайно "светить" один сайт под доменом другого при прямом обращении по IP.

---

### HTTPS и SNI — почему listen 443 ssl работает с несколькими server_name

```nginx
server {
    listen 443 ssl;
    server_name api.example.com;
    ssl_certificate /etc/ssl/api.crt;
    ssl_certificate_key /etc/ssl/api.key;
}

server {
    listen 443 ssl;
    server_name admin.example.com;
    ssl_certificate /etc/ssl/admin.crt;
    ssl_certificate_key /etc/ssl/admin.key;
}
```

Это работает благодаря **SNI (Server Name Indication)** — клиент передаёт желаемый `server_name` ещё на этапе TLS-handshake, до расшифровки запроса. Это позволяет Nginx выбрать правильный сертификат **до того**, как соединение полностью установлено, и обслуживать несколько HTTPS-сайтов с разными сертификатами на одном IP:порту.

> [!info] Без SNI это было бы невозможно
> До распространения SNI (старые клиенты, Windows XP + IE) на одном IP:443 мог висеть только один сертификат — поэтому raньше под каждый HTTPS-сайт требовался отдельный IP. Сейчас SNI поддерживается повсеместно.

---

### Несколько server_name на одном блоке

```nginx
server {
    listen 80;
    server_name example.com www.example.com;
    # оба домена обрабатываются одинаково этим блоком
}
```

---

### Редирект www → non-www (типичный паттерн)

```nginx
server {
    listen 80;
    server_name www.example.com;
    return 301 http://example.com$request_uri;
}

server {
    listen 80;
    server_name example.com;
    # основная логика
}
```

---

## Практика

### Задание 1 — посмотреть свои виртуальные хосты

```bash
# Все server-блоки в конфигурации
sudo nginx -T 2>/dev/null | grep -A2 "server {" | grep -E "server_name|listen"
```

### Задание 2 — настроить минимальный virtual hosting

```nginx
http {
    server {
        listen 8080;
        server_name site1.local;
        location / {
            return 200 "Это site1\n";
        }
    }

    server {
        listen 8080;
        server_name site2.local;
        location / {
            return 200 "Это site2\n";
        }
    }
}
```

```bash
# Добавить в /etc/hosts для локального теста
echo "127.0.0.1 site1.local site2.local" | sudo tee -a /etc/hosts

sudo nginx -t && sudo nginx -s reload

curl http://site1.local:8080/
curl http://site2.local:8080/
```

### Задание 3 — проверить поведение default_server

```nginx
server {
    listen 8080 default_server;
    server_name _;
    return 444;
}
```

```bash
# Запрос без правильного Host — должен оборваться без ответа
curl -v http://127.0.0.1:8080/ -H "Host: unknown-domain.test"
```

---

> [!question]- Вопросы для собеса
>
> **Q: Как Nginx выбирает нужный server-блок для входящего запроса?**
> A: Двухступенчато. Сначала по `listen` — отбираются server-блоки, слушающие на нужном IP:port. Затем среди них — по заголовку `Host` сопоставляется с `server_name`. Если совпадений несколько — приоритет: точное совпадение → wildcard слева → wildcard справа → regex по порядку объявления.
>
> ---
>
> **Q: Что произойдёт, если не указать ни один server_name как default_server?**
> A: Nginx использует первый объявленный в конфиге server-блок для данного listen как дефолтный. Это может привести к неожиданному поведению — при обращении по голому IP или с неизвестным Host-заголовком отдаётся содержимое первого по порядку сайта, что иногда нежелательно с точки зрения безопасности.
>
> ---
>
> **Q: Как Nginx умеет обслуживать несколько HTTPS-сайтов с разными сертификатами на одном IP:443?**
> A: Благодаря SNI (Server Name Indication) — клиент передаёт желаемое имя хоста ещё на этапе TLS handshake, до расшифровки трафика. Это позволяет Nginx выбрать правильный server-блок и соответствующий сертификат до того, как соединение полностью установлено.
>
> ---
>
> **Q: Зачем нужен `return 444` в default_server блоке?**
> A: 444 — нестандартный код Nginx, означающий закрытие соединения без отправки ответа клиенту. Используется как защита от сканеров и ботов, которые обращаются по IP напрямую без правильного Host-заголовка — вместо отдачи содержимого первого попавшегося сайта, соединение просто обрывается.
>
> ---
>
> **Q: В чём разница между wildcard слева (`*.example.com`) и wildcard справа (`example.*`) в server_name?**
> A: Wildcard слева матчит любой поддомен (`api.example.com`, `admin.example.com`), звёздочка стоит на месте поддомена. Wildcard справа матчит любой TLD домена (`example.com`, `example.org`), звёздочка на месте зоны. Приоритет при совпадении нескольких — wildcard слева выше, чем wildcard справа.

---

## Связанные темы

- [[00 Анатомия конфиг-файлов — Индекс]] — оглавление темы
- [[03 Контекст http]] — предыдущий уровень иерархии
- [[05 Контекст location и наследование]] — следующий уровень иерархии
