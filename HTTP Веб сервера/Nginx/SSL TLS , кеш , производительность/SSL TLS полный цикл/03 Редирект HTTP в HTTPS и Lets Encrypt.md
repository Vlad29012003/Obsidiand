# 03 Редирект HTTP в HTTPS и Let's Encrypt

**Тема:** SSL/TLS  
**Раздел:** HTTP Веб серверы → Nginx → SSL/TLS, кэш, производительность → SSL/TLS  
**Теги:** #nginx #ssl #letsencrypt #certbot #redirect

---

## Теория

### Редирект HTTP → HTTPS — базовый паттерн

```nginx
server {
    listen 80;
    server_name example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name example.com;

    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    location / {
        proxy_pass http://backend;
    }
}
```

**Почему `return 301`, а не `rewrite`:**

```nginx
# Так тоже работает, но менее эффективно
rewrite ^ https://$host$request_uri? permanent;

# return — предпочтительнее: завершает обработку немедленно,
# не запускает лишний цикл фаз rewrite-модуля
return 301 https://$host$request_uri;
```

`return` останавливает обработку сразу на этой директиве. `rewrite` — часть более тяжёлого модуля с собственной логикой (см. [[04 Фазы обработки запроса]], фаза REWRITE) — для простого безусловного редиректа это избыточно.

**Почему 301, а не 302:**

`301 Moved Permanently` говорит браузерам и поисковикам, что редирект постоянный — кэшируется агрессивнее, передаёт SEO-вес на https-версию. `302 Found` — временный редирект, не кэшируется так же активно. Для перехода на HTTPS редирект почти всегда постоянный (301), кроме случаев временной отладки.

---

### Let's Encrypt — бесплатный CA с автоматизацией

Let's Encrypt — некоммерческий CA, выдающий бесплатные сертификаты через автоматизированный протокол **ACME** (Automatic Certificate Management Environment). Сертификаты действуют **90 дней** — намеренно короткий срок, чтобы стимулировать автоматизацию продления вместо ручного управления раз в год.

```
Логика короткого срока:
  Длинный срок (например, 2 года) → люди забывают продлевать вручную
                                    → если ключ скомпрометирован,
                                      окно уязвимости огромное

  Короткий срок (90 дней) → ВЫНУЖДАЕТ настроить автоматизацию
                            → если автоматика сломалась — заметишь
                              быстро (через недели, а не годы)
```

---

### Certbot — основной клиент ACME

```bash
# Установка (Debian/Ubuntu)
sudo apt install certbot python3-certbot-nginx
```

#### Способ 1 — certbot сам редактирует конфиг Nginx

```bash
sudo certbot --nginx -d example.com -d www.example.com
```

Certbot подключается к Nginx-плагину, сам находит подходящий `server` блок по `server_name`, добавляет SSL-директивы, настраивает редирект с HTTP. Удобно для быстрого старта, но даёт меньше контроля над итоговым конфигом.

#### Способ 2 — webroot (более предсказуемо, под кастомные конфиги)

```bash
sudo certbot certonly --webroot \
  -w /var/www/letsencrypt \
  -d example.com -d www.example.com
```

```nginx
server {
    listen 80;
    server_name example.com;

    # Certbot кладёт challenge-файлы сюда для верификации владения доменом
    location /.well-known/acme-challenge/ {
        root /var/www/letsencrypt;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}
```

`certonly` только получает сертификат, не трогает конфиг Nginx сам — нужно вручную прописать `ssl_certificate`/`ssl_certificate_key`. Предпочтительнее в production, где конфиг управляется явно (особенно если используется паттерн с `sites-enabled`, см. [[03 Контекст http]]).

---

### Domain validation — как ACME проверяет владение доменом

#### HTTP-01 challenge (самый частый)

```
1. Certbot генерирует уникальный токен
2. Кладёт файл с этим токеном в /.well-known/acme-challenge/<token>
3. Сообщает Let's Encrypt: "проверь файл по этому пути на example.com"
4. Let's Encrypt делает HTTP-запрос на http://example.com/.well-known/acme-challenge/<token>
5. Если файл там и содержимое совпадает — домен подтверждён,
   сертификат выпускается
```

**Важно:** это значит, что **порт 80 должен быть открыт и доступен** для HTTP-01 challenge — частая причина неудачного получения сертификата на новом сервере (firewall блокирует 80-й порт).

#### DNS-01 challenge (для wildcard-сертификатов)

```
1. Certbot просит создать TXT-запись в DNS:
   _acme-challenge.example.com → уникальный токен
2. Let's Encrypt проверяет эту DNS-запись
3. Подтверждено → сертификат выпускается
```

Используется, когда нужен **wildcard**-сертификат (`*.example.com`) — HTTP-01 не подходит, потому что нельзя подтвердить владение сразу всеми возможными поддоменами через HTTP. Также полезен, когда порт 80 закрыт или сервер вообще не имеет публичного HTTP-доступа.

---

### Автопродление — то, с чем у тебя уже был реальный инцидент

```bash
# Certbot ставит systemd timer / cron job автоматически при установке
sudo systemctl list-timers | grep certbot

# Проверить вручную, сработает ли продление (без реального продления)
sudo certbot renew --dry-run
```

#### Deploy hook — критичный момент

```bash
# /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
#!/bin/bash
systemctl reload nginx
```

```bash
sudo chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
```

> [!warning] Именно та проблема, которую ты уже чинил на практике
> Certbot **обновляет файлы сертификата на диске**, но Nginx **уже держит старый сертификат в памяти** работающего процесса (прочитан один раз при старте/последнем reload). Без deploy hook, который делает `nginx -s reload` (или `systemctl reload nginx`) **после** успешного продления — сертификат на диске свежий, но Nginx продолжает отдавать клиентам старый, скоро истекающий сертификат из памяти, пока кто-то не перезапустит/не сделает reload вручную.
>
> Deploy hook запускается **только при реальном продлении**, не при каждом запуске таймера — поэтому ошибку легко не заметить месяцами, пока сертификат не истечёт фактически.

```
Без deploy hook:
  Certbot обновляет файл на диске → Nginx не знает об этом →
  → продолжает отдавать старый сертификат из памяти →
  → через N дней старый сертификат истекает →
  → клиенты видят ошибку "сертификат просрочен"

С deploy hook:
  Certbot обновляет файл на диске → срабатывает deploy hook →
  → nginx -s reload → Nginx перечитывает новый сертификат с диска →
  → клиенты продолжают видеть валидный сертификат, без ручного вмешательства
```

---

### Проверка срока действия сертификата

```bash
# Локально, по файлу
openssl x509 -in /etc/letsencrypt/live/example.com/cert.pem -noout -dates

# Удалённо, по живому соединению
echo | openssl s_client -connect example.com:443 2>/dev/null | openssl x509 -noout -dates
```

```bash
# Мониторинг — частый практический паттерн: алёрт за N дней до истечения
EXPIRY=$(echo | openssl s_client -connect example.com:443 2>/dev/null | openssl x509 -noout -enddate | cut -d= -f2)
echo "Сертификат истекает: $EXPIRY"
```

---

## Практика

### Задание 1 — настроить редирект и проверить через curl

```nginx
server {
    listen 8080;
    server_name localhost;
    return 301 https://$host:8443$request_uri;
}
```

```bash
sudo nginx -t && sudo nginx -s reload
curl -I http://localhost:8080/some/path
# Смотрим заголовок Location: https://localhost:8443/some/path
```

### Задание 2 — симулировать HTTP-01 challenge вручную

```bash
mkdir -p /var/www/letsencrypt/.well-known/acme-challenge
echo "test-token-content" | sudo tee /var/www/letsencrypt/.well-known/acme-challenge/test-token
```

```nginx
location /.well-known/acme-challenge/ {
    root /var/www/letsencrypt;
}
```

```bash
sudo nginx -t && sudo nginx -s reload
curl http://localhost:8080/.well-known/acme-challenge/test-token
# Должны увидеть: test-token-content
```

### Задание 3 — написать и протестировать deploy hook

```bash
sudo mkdir -p /etc/letsencrypt/renewal-hooks/deploy
cat << 'EOF' | sudo tee /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
#!/bin/bash
nginx -t && systemctl reload nginx
EOF
sudo chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh

# Проверить что dry-run проходит без ошибок
sudo certbot renew --dry-run
```

---

> [!question]- Вопросы для собеса
>
> **Q: Почему для редиректа HTTP → HTTPS рекомендуют `return 301`, а не `rewrite`?**
> A: `return` сразу останавливает обработку запроса на этой директиве. `rewrite` — директива более тяжёлого rewrite-модуля с собственной логикой обработки и фазами — для простого безусловного редиректа это избыточно и менее эффективно.
>
> ---
>
> **Q: Почему Let's Encrypt выдаёт сертификаты на короткий срок (90 дней), а не на год или больше?**
> A: Намеренное архитектурное решение — короткий срок вынуждает настраивать автоматическое продление вместо редкого ручного управления. Это снижает риски: если приватный ключ скомпрометирован, окно уязвимости меньше, а если автоматизация продления сломалась — это будет замечено в течение недель, а не года.
>
> ---
>
> **Q: В чём разница между HTTP-01 и DNS-01 challenge в ACME?**
> A: HTTP-01 требует, чтобы CA мог сделать HTTP-запрос на сам домен и найти специальный challenge-файл — для этого нужен открытый и доступный порт 80. DNS-01 требует создания TXT-записи в DNS-зоне домена — используется для wildcard-сертификатов (где HTTP-01 в принципе не применим) или когда порт 80 недоступен публично.
>
> ---
>
> **Q: Certbot успешно продлил сертификат, но клиенты всё равно видят старый, скоро истекающий сертификат. В чём может быть причина?**
> A: Скорее всего, не настроен или не сработал deploy hook. Certbot обновляет файл сертификата на диске, но работающий процесс Nginx держит старый сертификат в памяти (прочитанный при последнем старте/reload) и не узнаёт об изменении файла автоматически. Нужен deploy hook, который делает `nginx -s reload` после успешного продления, чтобы Nginx перечитал обновлённый файл.
>
> ---
>
> **Q: Когда срабатывает deploy hook у Certbot — при каждом запуске таймера или только при реальном продлении?**
> A: Только при реальном продлении сертификата. Это важно понимать — если в hook-скрипте ошибка, она не будет видна в обычных, "холостых" запусках таймера (когда продление ещё не требуется), и проявится только когда сертификат реально подойдёт к продлению — то есть проблема может оставаться незамеченной месяцами.
>
> ---
>
> **Q: Чем отличается `certbot --nginx` от `certbot certonly --webroot` с точки зрения управления конфигом?**
> A: `--nginx` — плагин сам редактирует конфигурацию Nginx, добавляя SSL-директивы и редирект автоматически, что удобно но даёт меньше контроля. `certonly --webroot` только получает и сохраняет сертификат на диск, не трогая конфиг Nginx — все SSL-директивы прописываются вручную, что предпочтительнее для production-окружений с явно управляемой конфигурацией.

---

## Связанные темы

- [[00 SSL-TLS — Индекс]] — оглавление блока, блок SSL/TLS закрыт полностью
- [[02 OCSP stapling и HSTS]] — предыдущий топик
- [[01 TLS handshake и термины]] — базовая теория, на которой строится этот топик
- [[04 Контекст server]] — где живут listen/server_name директивы, используемые в редиректе
