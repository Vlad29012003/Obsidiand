# 🤖 Certbot & TLS — Блок 2: Certbot Изнутри

#certbot #tls #letsencrypt #nginx #docker #высоконагруженные-системы

> **Цель:** знать инструмент досконально — режимы, команды, хуки, автообновление.
> **Время:** ~2 часа
> **Предыдущий блок:** [[01 Certbot TLS Блок Основы]]

---

## 1. Структура `/etc/letsencrypt/`

```
/etc/letsencrypt/
├── accounts/                  # ACME аккаунты (приватные ключи)
│   └── acme-v02.api.letsencrypt.org/
│       └── directory/
│           └── <hash>/
│               ├── meta.json
│               ├── private_key.json
│               └── regr.json
│
├── archive/                   # ВСЕ версии сертификатов (исторические)
│   └── example.com/
│       ├── cert1.pem          # версия 1
│       ├── cert2.pem          # версия 2 (после обновления)
│       ├── chain1.pem
│       ├── chain2.pem
│       ├── fullchain1.pem
│       ├── fullchain2.pem
│       ├── privkey1.pem
│       └── privkey2.pem
│
├── live/                      # Симлинки → актуальные файлы из archive/
│   └── example.com/
│       ├── README
│       ├── cert.pem      -> ../../archive/example.com/cert2.pem
│       ├── chain.pem     -> ../../archive/example.com/chain2.pem
│       ├── fullchain.pem -> ../../archive/example.com/fullchain2.pem
│       └── privkey.pem   -> ../../archive/example.com/privkey2.pem
│
├── renewal/                   # Конфиги автообновления
│   └── example.com.conf       # параметры: webroot, плагин, домены
│
└── renewal-hooks/             # Скрипты-хуки
    ├── pre/                   # Запускается ДО получения сертификата
    ├── deploy/                # Запускается ПОСЛЕ успешного обновления
    └── post/                  # Запускается ПОСЛЕ (даже при ошибке)
```

### Что использовать в Nginx?

```nginx
ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;  # ← этот
ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;    # ← и этот
```

> 💡 `fullchain.pem` = `cert.pem` + `chain.pem` — содержит весь путь до Root CA. Всегда используй именно его.

---

## 2. Режимы работы (плагины)

Certbot имеет разные плагины для получения сертификата. Выбор зависит от окружения.

### `--nginx` (рекомендуется если используешь Nginx на хосте)

```bash
certbot --nginx -d example.com -d www.example.com
```

- Автоматически правит `nginx.conf`
- Сам перезапускает Nginx после обновления
- ✅ Самый удобный для системного Nginx

---

### `--apache`

```bash
certbot --apache -d example.com
```

- То же самое, но для Apache
- Автоматически настраивает VirtualHost

---

### `--webroot`

```bash
certbot certonly --webroot \
  -w /var/www/html \
  -d example.com \
  -d www.example.com
```

- Certbot кладёт токен в `/var/www/html/.well-known/acme-challenge/`
- Nginx/Apache должен отдавать эту директорию статически
- ✅ Подходит когда не хочешь давать Certbot права на изменение конфига

Nginx конфиг для webroot:
```nginx
location /.well-known/acme-challenge/ {
    root /var/www/html;
}
```

---

### `--standalone`

```bash
certbot certonly --standalone -d example.com
```

- Certbot поднимает **собственный временный HTTP сервер** на порту 80
- ⚠️ Nginx/Apache должен быть **остановлен** на время получения сертификата
- Используется когда веб-сервера ещё нет

---

### `--dns-*` (для Swarm и wildcard)

```bash
# Cloudflare
certbot certonly \
  --dns-cloudflare \
  --dns-cloudflare-credentials ~/.secrets/cloudflare.ini \
  -d "*.example.com" \
  -d example.com

# Route53
certbot certonly \
  --dns-route53 \
  -d "*.example.com"
```

- ✅ Единственный способ получить wildcard сертификат
- ✅ Рекомендуется для Docker Swarm
- Не требует открытого порта 80

---

### `--manual`

```bash
certbot certonly --manual -d example.com
```

- Интерактивный режим — Certbot показывает что нужно сделать, ты делаешь вручную
- ❌ Не подходит для автоматического обновления
- Полезно для отладки и понимания процесса

---

### Сравнение плагинов

| Плагин | Порт 80 | Порт 443 | Wildcard | Авто-обновление | Для Swarm |
|---|---|---|---|---|---|
| `--nginx` | ✅ | - | ❌ | ✅ | ❌ |
| `--apache` | ✅ | - | ❌ | ✅ | ❌ |
| `--webroot` | ✅ | - | ❌ | ✅ | ⚠️ |
| `--standalone` | ✅ (занимает) | - | ❌ | ⚠️ | ❌ |
| `--dns-*` | ❌ | ❌ | ✅ | ✅ | ✅ |
| `--manual` | - | - | ✅ | ❌ | ❌ |

---

## 3. Основные команды

### Получить сертификат

```bash
# С nginx плагином
certbot --nginx -d example.com

# Только получить сертификат (без правки конфига)
certbot certonly --webroot -w /var/www/html -d example.com
```

### Просмотр сертификатов

```bash
# Список всех сертификатов
certbot certificates

# Вывод:
# Found the following certs:
#   Certificate Name: example.com
#     Domains: example.com www.example.com
#     Expiry Date: 2024-12-01 (VALID: 89 days)
#     Certificate Path: /etc/letsencrypt/live/example.com/fullchain.pem
#     Private Key Path: /etc/letsencrypt/live/example.com/privkey.pem
```

### Обновление

```bash
# Обновить все сертификаты (если осталось < 30 дней)
certbot renew

# Тестовый прогон БЕЗ реального обновления (обязательно тестировать!)
certbot renew --dry-run

# Принудительное обновление (даже если > 30 дней)
certbot renew --force-renewal

# Обновить конкретный сертификат
certbot renew --cert-name example.com
```

### Удаление и отзыв

```bash
# Удалить сертификат (из /etc/letsencrypt, не отзывает у CA)
certbot delete --cert-name example.com

# Отозвать сертификат у Let's Encrypt (например при компрометации ключа)
certbot revoke --cert-path /etc/letsencrypt/live/example.com/cert.pem

# Отозвать и удалить
certbot revoke --cert-path /etc/letsencrypt/live/example.com/cert.pem --delete-after-revoke
```

### Расширить список доменов

```bash
# Добавить новый домен к существующему сертификату
certbot --nginx -d example.com -d www.example.com -d api.example.com
```

---

## 4. Автообновление: systemd timer vs cron

Certbot обновляет сертификат только если осталось **менее 30 дней** до истечения.

### Вариант А — systemd timer (современный способ)

```bash
# Проверить статус timer
systemctl status certbot.timer

# Посмотреть все таймеры
systemctl list-timers | grep certbot

# Включить если выключен
systemctl enable certbot.timer
systemctl start certbot.timer
```

Файл таймера (`/lib/systemd/system/certbot.timer`):
```ini
[Unit]
Description=Run certbot twice daily

[Timer]
OnCalendar=*-*-* 00,12:00:00   # запускается в 00:00 и 12:00
RandomizedDelaySec=43200        # случайная задержка до 12 часов
Persistent=true

[Install]
WantedBy=timers.target
```

> 💡 `RandomizedDelaySec` — важная настройка! Если все серверы Let's Encrypt обновятся одновременно — будет нагрузка на их серверы. Случайная задержка это предотвращает.

### Вариант Б — cron

```bash
# Посмотреть текущий crontab
crontab -l

# Типичная запись
0 0,12 * * * certbot renew --quiet
```

> ⚠️ Если используется systemd timer — cron не нужен, и наоборот. Проверь что оба не активны одновременно.

---

## 5. Хуки (Hooks)

Хуки — скрипты которые Certbot запускает в определённые моменты.

### Типы хуков

| Хук | Когда запускается | Применение |
|---|---|---|
| `pre-hook` | ДО получения/обновления | Остановить сервис (для standalone) |
| `post-hook` | ПОСЛЕ (даже при ошибке) | Запустить сервис обратно |
| `deploy-hook` | ПОСЛЕ успешного обновления | Перезапустить Nginx, уведомить |

### Где размещать хуки

```bash
# Глобальные хуки (для всех сертификатов)
/etc/letsencrypt/renewal-hooks/pre/
/etc/letsencrypt/renewal-hooks/post/
/etc/letsencrypt/renewal-hooks/deploy/

# Через флаги командной строки
certbot renew \
  --pre-hook "systemctl stop nginx" \
  --post-hook "systemctl start nginx" \
  --deploy-hook "systemctl reload nginx"
```

### Deploy-hook для Nginx (системный)

```bash
# /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
#!/bin/bash
systemctl reload nginx
echo "$(date): Nginx reloaded after cert renewal" >> /var/log/certbot-deploy.log
```

```bash
chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
```

### Deploy-hook для Docker контейнера

```bash
# /etc/letsencrypt/renewal-hooks/deploy/reload-nginx-docker.sh
#!/bin/bash
docker exec nginx_container nginx -s reload
echo "$(date): Docker Nginx reloaded" >> /var/log/certbot-deploy.log
```

### Deploy-hook для Docker Swarm сервиса

```bash
# /etc/letsencrypt/renewal-hooks/deploy/reload-swarm.sh
#!/bin/bash
# Принудительное обновление сервиса (пересоздаёт контейнеры с новым сертификатом)
docker service update --force nginx_service_name
echo "$(date): Swarm service updated" >> /var/log/certbot-deploy.log
```

> ⚠️ В Swarm `nginx -s reload` недостаточно если сертификат монтируется через volume — нужно пересоздать контейнер.

---

## 6. Файл конфига обновления

```bash
cat /etc/letsencrypt/renewal/example.com.conf
```

```ini
# renew_before_expiry = 30 days
version = 1.21.0
archive_dir = /etc/letsencrypt/archive/example.com
cert = /etc/letsencrypt/live/example.com/cert.pem
privkey = /etc/letsencrypt/live/example.com/privkey.pem
chain = /etc/letsencrypt/live/example.com/chain.pem
fullchain = /etc/letsencrypt/live/example.com/fullchain.pem

[renewalparams]
authenticator = webroot
webroot_path = /var/www/html
server = https://acme-v02.api.letsencrypt.org/directory
account = <hash>
```

> 💡 Именно этот файл определяет как будет обновляться сертификат. Если изначально использовался неправильный плагин — обновление упадёт.

---

## Чеклист настройки

- [ ] Сертификат получен (`certbot certificates`)
- [ ] В Nginx прописан `fullchain.pem` а не `cert.pem`
- [ ] `certbot renew --dry-run` проходит без ошибок
- [ ] systemd timer активен (`systemctl is-active certbot.timer`)
- [ ] deploy-hook создан и имеет права на выполнение (`chmod +x`)
- [ ] deploy-hook перезапускает нужный сервис (Nginx / Docker / Swarm)
- [ ] Логирование в deploy-hook настроено

---

## Связанные заметки

- [[01 Certbot TLS Блок Основы]]
- [[03 Certbot TLS Диагностика]]
- [[04 Certbot TLS Причины Сбоев]]
- [[05 Certbot TLS Best_Practices]]
- [[Docker Swarm]]

---

## Быстрые команды

```bash
# Статус автообновления
systemctl status certbot.timer

# Тест обновления
certbot renew --dry-run

# Список сертификатов с датами
certbot certificates

# Проверить хук вручную
run-parts /etc/letsencrypt/renewal-hooks/deploy/
```

---

*📅 Создано по мотивам реального инцидента с истечением сертификата в Docker Swarm*
