# 02 OCSP stapling и HSTS

**Тема:** SSL/TLS  
**Раздел:** HTTP Веб серверы → Nginx → SSL/TLS, кэш, производительность → SSL/TLS  
**Теги:** #nginx #ssl #ocsp #hsts

---

## Теория

### Проблема, которую решает OCSP — отзыв сертификатов

Сертификат может быть скомпрометирован раньше срока истечения (украден приватный ключ, ошибка выдачи) — тогда CA должен **отозвать** его досрочно. Но как клиент узнаёт, что сертификат, который ему предъявили, уже отозван?

#### Старый способ — CRL (Certificate Revocation List)

```
Клиент скачивает у CA ПОЛНЫЙ список всех отозванных сертификатов
→ список огромный, растёт постоянно, медленно скачивать на каждое подключение
```

#### OCSP (Online Certificate Status Protocol) — точечная проверка

```
Клиент: "Сертификат с серийным номером X — он валиден?"
CA OCSP-responder: "Да, валиден" / "Нет, отозван"
```

Быстрее CRL, но добавляет **дополнительный сетевой запрос** к CA при каждом TLS handshake — клиент должен сходить к OCSP-серверу прежде чем закончить проверку сертификата. Это замедляет handshake и создаёт зависимость от доступности OCSP-сервера CA.

---

### OCSP Stapling — решение проблемы лишнего round-trip

Идея: вместо того чтобы **клиент** сам спрашивал CA "сертификат ещё валиден?" — **сервер** заранее периодически сам запрашивает у CA подписанный OCSP-ответ и "прикрепляет" (staples) его прямо к TLS handshake.

```
БЕЗ OCSP stapling:
  Клиент → Сервер: handshake, получает сертификат
  Клиент → CA: "сертификат валиден?"      ← лишний round-trip
  CA → Клиент: "да"
  Handshake завершён

С OCSP stapling:
  Сервер (заранее, в фоне) → CA: "дай подписанный статус для моего сертификата"
  CA → Сервер: подписанный OCSP-ответ (кэшируется на сервере)

  Клиент → Сервер: handshake, получает сертификат + УЖЕ ПРИЛОЖЕННЫЙ
                    подписанный OCSP-ответ от CA
  Handshake завершён БЕЗ дополнительного запроса клиента к CA
```

**Выгода:** быстрее (нет лишнего round-trip на клиенте), приватнее (CA не видит, какие именно клиенты подключаются к конкретному сайту — видит только сам сервер, который периодически обновляет статус), надёжнее (нет зависимости от доступности OCSP-сервера CA в момент подключения клиента).

---

### Настройка OCSP stapling в Nginx

```nginx
server {
    listen 443 ssl;
    server_name example.com;

    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    ssl_stapling on;
    ssl_stapling_verify on;
    ssl_trusted_certificate /etc/letsencrypt/live/example.com/chain.pem;

    resolver 8.8.8.8 1.1.1.1 valid=300s;  # для запросов к OCSP-responder CA
}
```

| Директива | Назначение |
|---|---|
| `ssl_stapling on` | включить механизм |
| `ssl_stapling_verify on` | проверять подлинность OCSP-ответа от CA |
| `ssl_trusted_certificate` | цепочка сертификатов для верификации OCSP-ответа (обычно `chain.pem`, без приватного ключа) |
| `resolver` | DNS-resolver, нужен Nginx чтобы самому сходить к OCSP-серверу CA — без него stapling не заработает |

> [!warning] Частая причина "не работает"
> Без явно указанного `resolver` Nginx физически не может разрешить домен OCSP-responder'а CA и сходить туда за статусом — `ssl_stapling on` без `resolver` просто молча не работает (stapling не происходит, но ошибки тоже нет).

#### Проверка что stapling реально работает

```bash
echo | openssl s_client -connect example.com:443 -status 2>&1 | grep -A 5 "OCSP Response"
# Должна быть строка "OCSP Response Status: successful"
```

---

### HSTS — форсирование HTTPS на уровне браузера

#### Проблема, которую решает HSTS

Даже с настроенным редиректом 301 с HTTP на HTTPS остаётся уязвимое окно: **первый** запрос пользователя может пойти по обычному `http://`, и атакующий в позиции "человек посередине" (например, на публичном Wi-Fi) может перехватить именно этот первый запрос до того, как сработает редирект — классическая SSL-stripping атака.

#### Как работает HSTS

```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
```

```
1. Пользователь один раз заходит на https://example.com
2. Сервер отдаёт заголовок Strict-Transport-Security
3. Браузер ЗАПОМИНАЕТ: "example.com — только HTTPS, на max-age секунд вперёд"
4. Все последующие попытки зайти на http://example.com
   браузер САМ, без сетевого запроса, переписывает на https://
   (то есть запрос на http:// в открытом виде вообще не уходит в сеть)
```

#### Разбор параметров

| Параметр | Значение |
|---|---|
| `max-age=31536000` | на сколько секунд браузер запоминает правило (31536000 = 1 год) |
| `includeSubDomains` | применить правило также ко всем поддоменам |
| `preload` | согласие на включение в специальный preload-список браузеров (см. ниже) |
| `always` (не часть заголовка, а флаг Nginx) | добавлять заголовок даже к ответам с кодами ошибок |

#### HSTS preload — устранение даже самого первого захода

Даже с HSTS остаётся уязвимость в **самый первый раз**: пока браузер ни разу не видел заголовок `Strict-Transport-Security` для этого домена — он ничего не знает и не защищает от первого http-запроса.

```
Решение: HSTS Preload List

Сайт подаёт заявку на https://hstspreload.org
Список зашит ПРЯМО В БРАУЗЕР (Chrome, Firefox, Safari)
Браузер форсирует HTTPS для этого домена ДАЖЕ ДО первого визита,
потому что список заранее встроен в код браузера
```

```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
```

> [!warning] preload — необратимое почти решение
> Попадание в preload-список затрагивает **все** поддомены без исключений. Удаление из списка занимает месяцы (список встроен в уже выпущенные версии браузеров) — добавлять `preload` стоит только когда уверен, что HTTPS настроен абсолютно везде, включая все поддомены, навсегда.

---

### Чек-лист полноценной HTTPS-конфигурации

```nginx
server {
    listen 443 ssl;
    server_name example.com;

    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;

    ssl_stapling on;
    ssl_stapling_verify on;
    ssl_trusted_certificate /etc/letsencrypt/live/example.com/chain.pem;
    resolver 8.8.8.8 1.1.1.1 valid=300s;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    location / {
        proxy_pass http://backend;
    }
}

server {
    listen 80;
    server_name example.com;
    return 301 https://$host$request_uri;
}
```

---

## Практика

### Задание 1 — проверить OCSP stapling на реальном сайте

```bash
echo | openssl s_client -connect google.com:443 -status 2>&1 | grep -A 10 "OCSP"
```

### Задание 2 — настроить HSTS и проверить заголовок

```nginx
server {
    listen 8443 ssl;
    server_name localhost;
    ssl_certificate /home/$USER/ssl-test/test.crt;
    ssl_certificate_key /home/$USER/ssl-test/test.key;

    add_header Strict-Transport-Security "max-age=3600" always;

    location / {
        return 200 "ok\n";
    }
}
```

```bash
sudo nginx -t && sudo nginx -s reload
curl -kI https://localhost:8443/
# Смотрим заголовок Strict-Transport-Security в ответе
```

### Задание 3 — проверить always для кодов ошибок

```nginx
location /missing {
    return 404;
}
```

```bash
curl -kI https://localhost:8443/missing
# Без "always" в add_header заголовок HSTS НЕ появился бы на 404-ответе
```

---

> [!question]- Вопросы для собеса
>
> **Q: В чём разница между CRL и OCSP для проверки отзыва сертификата?**
> A: CRL — клиент скачивает полный список всех отозванных сертификатов от CA, что медленно и тяжеловесно. OCSP — клиент делает точечный запрос "этот конкретный сертификат валиден?" к OCSP-responder'у CA, получая быстрый ответ да/нет без скачивания всего списка.
>
> ---
>
> **Q: Что решает OCSP stapling по сравнению с обычным OCSP?**
> A: Убирает дополнительный round-trip клиента к CA во время handshake. Сервер сам заранее периодически запрашивает подписанный OCSP-статус у CA и прикладывает («staples») его прямо к TLS handshake — клиенту не нужно самому ходить к CA, что быстрее и не зависит от доступности OCSP-сервера CA в момент подключения.
>
> ---
>
> **Q: Почему OCSP stapling не работает, если в конфиге нет директивы resolver?**
> A: Потому что Nginx сам должен сходить к OCSP-responder'у CA, чтобы получить и закэшировать подписанный статус сертификата, а для этого ему нужен DNS-resolver для разрешения адреса этого responder'а. Без resolver Nginx физически не может выполнить этот запрос, и stapling молча не срабатывает.
>
> ---
>
> **Q: Какую уязвимость закрывает HSTS, если редирект с HTTP на HTTPS уже настроен?**
> A: SSL stripping — атаку, при которой злоумышленник в позиции "человек посередине" перехватывает именно самый первый запрос пользователя, который идёт по обычному http:// до того, как сработает 301-редирект на https. HSTS заставляет браузер запоминать "только HTTPS" и переписывать http-запросы на https локально, без отправки в сеть в открытом виде — но только начиная со второго визита.
>
> ---
>
> **Q: Чем HSTS preload отличается от обычного заголовка Strict-Transport-Security?**
> A: Обычный HSTS защищает только начиная со второго визита — первый запрос всё ещё уязвим, пока браузер не увидел заголовок. Preload устраняет и эту уязвимость — список доменов с принудительным HTTPS зашивается прямо в код браузера, поэтому защита действует даже до самого первого визита пользователя на сайт.
>
> ---
>
> **Q: Почему стоит быть осторожным с добавлением preload в HSTS-заголовок?**
> A: Потому что включение в preload-список затрагивает абсолютно все поддомены без исключений, и удаление из списка занимает месяцы, так как список уже встроен в выпущенные версии браузеров у пользователей. Добавлять стоит только когда HTTPS гарантированно настроен везде и постоянно.

---

## Связанные темы

- [[00 SSL-TLS — Индекс]] — оглавление блока
- [[01 TLS handshake и термины]] — предыдущий топик
- [[03 Редирект HTTP в HTTPS и Lets Encrypt]] — следующий, практический топик
