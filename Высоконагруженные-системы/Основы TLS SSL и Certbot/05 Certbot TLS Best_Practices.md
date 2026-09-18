# 🏆 Certbot & TLS — Блок 5: Best Practices

#certbot #tls #nginx #docker #swarm #bestpractices #высоконагруженные-системы

> **Цель:** выстроить надёжную систему на будущее — чтобы сертификат никогда больше не истёк незаметно.
> **Время:** ~2 часа
> **Предыдущий блок:** [[Certbot_TLS_Блок_4_Причины_Сбоев]]

---

## 5.1 Архитектуры: где живёт Certbot?

Прежде чем настраивать — определись с архитектурой. От неё зависит всё остальное.

```
┌─────────────────────────────────────────────────────────────┐
│                    Выбор архитектуры                        │
│                                                             │
│  Системный Nginx ──→ Certbot на хосте (классика)           │
│  Docker Compose  ──→ Certbot контейнер + volume            │
│  Docker Swarm    ──→ Traefik (рекомендуется)               │
│                   или Certbot на хосте + DNS-01            │
│  Kubernetes      ──→ cert-manager                          │
└─────────────────────────────────────────────────────────────┘
```

---

## 5.2 Вариант А: Системный Nginx (классика)

Самый простой и предсказуемый подход. Certbot установлен прямо на сервер.

### Установка

```bash
# Ubuntu/Debian
apt update
apt install certbot python3-certbot-nginx

# Получить сертификат
certbot --nginx -d example.com -d www.example.com

# Проверить автообновление
certbot renew --dry-run
```

### Конфиг Nginx

```nginx
# /etc/nginx/sites-available/example.com
server {
    listen 80;
    server_name example.com www.example.com;

    # Нужно для HTTP-01 challenge
    location /.well-known/acme-challenge/ {
        root /var/www/html;
    }

    # Редирект всего остального на HTTPS
    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl http2;
    server_name example.com www.example.com;

    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    # Рекомендуемые настройки TLS
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;

    # HSTS (раскомментировать после проверки что всё работает)
    # add_header Strict-Transport-Security "max-age=63072000" always;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Deploy-hook

```bash
# /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
#!/bin/bash
set -e

echo "$(date): Starting deploy hook" >> /var/log/certbot-deploy.log

# Проверить конфиг перед reload
nginx -t >> /var/log/certbot-deploy.log 2>&1

# Reload (не restart — без даунтайма)
systemctl reload nginx

echo "$(date): Nginx reloaded successfully" >> /var/log/certbot-deploy.log
```

```bash
chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
```

---

## 5.3 Вариант Б: Docker Compose + Certbot контейнер

### Структура проекта

```
project/
├── docker-compose.yml
├── nginx/
│   └── conf.d/
│       └── default.conf
└── certbot/
    └── www/          # webroot для challenge
```

### docker-compose.yml

```yaml
version: '3.8'

services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - /etc/letsencrypt:/etc/letsencrypt:ro   # ← вся папка целиком!
      - ./certbot/www:/var/www/certbot:ro
    depends_on:
      - certbot
    restart: unless-stopped

  certbot:
    image: certbot/certbot
    volumes:
      - /etc/letsencrypt:/etc/letsencrypt
      - ./certbot/www:/var/www/certbot
    # Обновлять каждые 12 часов
    entrypoint: >
      sh -c "trap exit TERM;
             while :; do
               certbot renew --webroot -w /var/www/certbot --quiet;
               sleep 12h & wait $${!};
             done"
```

### Nginx конфиг для webroot

```nginx
# nginx/conf.d/default.conf
server {
    listen 80;
    server_name example.com;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl http2;
    server_name example.com;

    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;

    location / {
        proxy_pass http://app:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Первоначальное получение сертификата

```bash
# 1. Сначала запустить nginx (он отдаёт challenge)
docker-compose up -d nginx

# 2. Получить сертификат
docker-compose run --rm certbot certonly \
  --webroot -w /var/www/certbot \
  -d example.com \
  --email admin@example.com \
  --agree-tos \
  --no-eff-email

# 3. Перезапустить nginx с сертификатом
docker-compose restart nginx
```

> ⚠️ После обновления сертификата Nginx нужно перезапустить. Добавь cron на хосте:
> ```bash
> 0 0,12 * * * docker exec nginx_container nginx -s reload
> ```

---

## 5.4 Вариант В: Docker Swarm + Traefik (рекомендуется)

Traefik — edge прокси который сам получает и обновляет сертификаты через Let's Encrypt. Certbot не нужен вообще.

### Архитектура

```
Internet
    │
    ▼
[Traefik] ←──── автоматически получает сертификаты от Let's Encrypt
    │            хранит в /letsencrypt/acme.json
    │            обновляет за 30 дней до истечения
    ├──▶ [сервис A]
    ├──▶ [сервис B]
    └──▶ [сервис C]
```

### docker-compose для Swarm

```yaml
version: '3.8'

services:
  traefik:
    image: traefik:v3.0
    command:
      # Включить dashboard (только для разработки!)
      - "--api.insecure=false"
      - "--api.dashboard=true"

      # Docker Swarm провайдер
      - "--providers.swarm.endpoint=unix:///var/run/docker.sock"
      - "--providers.swarm.exposedByDefault=false"

      # Entrypoints
      - "--entrypoints.web.address=:80"
      - "--entrypoints.websecure.address=:443"

      # Редирект HTTP → HTTPS глобально
      - "--entrypoints.web.http.redirections.entryPoint.to=websecure"
      - "--entrypoints.web.http.redirections.entryPoint.scheme=https"

      # Let's Encrypt
      - "--certificatesresolvers.letsencrypt.acme.email=admin@example.com"
      - "--certificatesresolvers.letsencrypt.acme.storage=/letsencrypt/acme.json"
      - "--certificatesresolvers.letsencrypt.acme.tlschallenge=true"
      # Для staging раскомментируй:
      # - "--certificatesresolvers.letsencrypt.acme.caserver=https://acme-staging-v02.api.letsencrypt.org/directory"

    ports:
      - target: 80
        published: 80
        mode: host
      - target: 443
        published: 443
        mode: host

    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - traefik_letsencrypt:/letsencrypt

    networks:
      - traefik_public

    deploy:
      placement:
        constraints:
          - node.role == manager   # Traefik только на manager ноде
      restart_policy:
        condition: on-failure

  # Пример вашего сервиса
  myapp:
    image: myapp:latest
    networks:
      - traefik_public
    deploy:
      labels:
        - "traefik.enable=true"
        - "traefik.http.routers.myapp.rule=Host(`example.com`)"
        - "traefik.http.routers.myapp.entrypoints=websecure"
        - "traefik.http.routers.myapp.tls=true"
        - "traefik.http.routers.myapp.tls.certresolver=letsencrypt"
        - "traefik.http.services.myapp.loadbalancer.server.port=3000"

volumes:
  traefik_letsencrypt:

networks:
  traefik_public:
    driver: overlay
    attachable: true
```

### Деплой в Swarm

```bash
# Деплой стека
docker stack deploy -c docker-compose.yml traefik_stack

# Проверить что Traefik запустился
docker service ls | grep traefik
docker service logs traefik_stack_traefik --tail 50

# Проверить что сертификат получен
docker exec $(docker ps -q -f name=traefik) \
  cat /letsencrypt/acme.json | python3 -m json.tool | grep "main"
```

### Бэкап acme.json (критично!)

```bash
# acme.json содержит ВСЕ сертификаты и приватные ключи
# При потере — придётся заново получать (с учётом rate limits)

# Бэкап через cron
0 3 * * * docker exec $(docker ps -q -f name=traefik) \
  cat /letsencrypt/acme.json > /backup/acme-$(date +%Y%m%d).json
```

---

## 5.5 Deploy-hook: перезапуск после обновления

Уже рассматривали в Блоке 2 — здесь полные продакшн версии.

### Для системного Nginx с алертом в Telegram

```bash
#!/bin/bash
# /etc/letsencrypt/renewal-hooks/deploy/deploy.sh
set -e

TELEGRAM_BOT_TOKEN="your_token"
TELEGRAM_CHAT_ID="your_chat_id"
LOG="/var/log/certbot-deploy.log"

send_telegram() {
  curl -s -X POST "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/sendMessage" \
    -d chat_id="$TELEGRAM_CHAT_ID" \
    -d text="$1" \
    -d parse_mode="HTML" > /dev/null
}

echo "$(date): Deploy hook started for: $RENEWED_DOMAINS" >> $LOG

# Проверить конфиг Nginx
if nginx -t >> $LOG 2>&1; then
  systemctl reload nginx
  echo "$(date): ✅ Nginx reloaded" >> $LOG
  send_telegram "✅ <b>Сертификат обновлён</b>
Домены: <code>$RENEWED_DOMAINS</code>
Nginx перезапущен успешно."
else
  echo "$(date): ❌ Nginx config test FAILED" >> $LOG
  send_telegram "❌ <b>ОШИБКА после обновления сертификата</b>
Домены: <code>$RENEWED_DOMAINS</code>
Nginx config test провалился! Требуется ручное вмешательство."
  exit 1
fi
```

```bash
chmod +x /etc/letsencrypt/renewal-hooks/deploy/deploy.sh
```

---

## 5.6 Алерты на Telegram при неудаче

### Скрипт мониторинга сертификатов

```bash
#!/bin/bash
# /usr/local/bin/cert-monitor.sh

DOMAINS=("example.com" "api.example.com" "admin.example.com")
WARN_DAYS=30      # предупреждение
CRITICAL_DAYS=7   # критический алерт
TELEGRAM_BOT_TOKEN="your_token"
TELEGRAM_CHAT_ID="your_chat_id"
LOG="/var/log/cert-monitor.log"

send_telegram() {
  local message="$1"
  curl -s -X POST "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/sendMessage" \
    -d chat_id="$TELEGRAM_CHAT_ID" \
    -d text="$message" \
    -d parse_mode="HTML" > /dev/null
}

get_days_left() {
  local domain="$1"
  local expiry
  expiry=$(echo | openssl s_client -connect "$domain:443" \
    -servername "$domain" 2>/dev/null \
    | openssl x509 -noout -enddate 2>/dev/null | cut -d= -f2)

  if [ -z "$expiry" ]; then
    echo "-1"  # ошибка
    return
  fi

  local expiry_epoch now_epoch
  expiry_epoch=$(date -d "$expiry" +%s)
  now_epoch=$(date +%s)
  echo $(( (expiry_epoch - now_epoch) / 86400 ))
}

echo "$(date): Starting cert monitor check" >> $LOG

for domain in "${DOMAINS[@]}"; do
  days=$(get_days_left "$domain")

  if [ "$days" -eq -1 ]; then
    msg="🔴 <b>ОШИБКА</b>: не удалось проверить сертификат <code>$domain</code>"
    echo "$(date): ERROR checking $domain" >> $LOG
    send_telegram "$msg"

  elif [ "$days" -lt 0 ]; then
    msg="🔴 <b>СЕРТИФИКАТ ИСТЁК</b>: <code>$domain</code>
Истёк <b>${days#-} дней назад</b>! Срочно требуется вмешательство!"
    echo "$(date): EXPIRED $domain ($days days)" >> $LOG
    send_telegram "$msg"

  elif [ "$days" -lt "$CRITICAL_DAYS" ]; then
    msg="🔴 <b>КРИТИЧНО</b>: сертификат <code>$domain</code>
Истекает через <b>$days дней</b>!"
    echo "$(date): CRITICAL $domain ($days days left)" >> $LOG
    send_telegram "$msg"

  elif [ "$days" -lt "$WARN_DAYS" ]; then
    msg="⚠️ <b>Предупреждение</b>: сертификат <code>$domain</code>
Истекает через <b>$days дней</b>"
    echo "$(date): WARNING $domain ($days days left)" >> $LOG
    send_telegram "$msg"

  else
    echo "$(date): OK $domain ($days days left)" >> $LOG
  fi
done
```

```bash
chmod +x /usr/local/bin/cert-monitor.sh

# Запускать каждый день в 9:00
crontab -e
0 9 * * * /usr/local/bin/cert-monitor.sh
```

---

## 5.7 Проверка сертификата в CI/CD (GitLab)

```yaml
# .gitlab-ci.yml

stages:
  - check_ssl

check_ssl_cert:
  stage: check_ssl
  image: alpine:latest
  before_script:
    - apk add --no-cache openssl curl
  script:
    - |
      DOMAIN="example.com"
      THRESHOLD=30

      # Получить дату истечения
      EXPIRY=$(echo | openssl s_client -connect $DOMAIN:443 \
        -servername $DOMAIN 2>/dev/null \
        | openssl x509 -noout -enddate | cut -d= -f2)

      # Посчитать дни
      EXPIRY_EPOCH=$(date -d "$EXPIRY" +%s)
      NOW_EPOCH=$(date +%s)
      DAYS_LEFT=$(( ($EXPIRY_EPOCH - $NOW_EPOCH) / 86400 ))

      echo "Сертификат $DOMAIN: $DAYS_LEFT дней до истечения"

      if [ $DAYS_LEFT -lt $THRESHOLD ]; then
        echo "⚠️ ВНИМАНИЕ: менее $THRESHOLD дней!"
        exit 1
      fi

      echo "✅ Сертификат в порядке"

  rules:
    # Запускать каждый день по расписанию
    - if: '$CI_PIPELINE_SOURCE == "schedule"'
    # И при каждом пуше в main
    - if: '$CI_COMMIT_BRANCH == "main"'

  allow_failure: false
```

```bash
# Настроить в GitLab: CI/CD → Schedules → New schedule
# Cron: 0 9 * * * (каждый день в 9:00)
```

---

## 5.8 Резервное копирование `/etc/letsencrypt/`

### Почему это критично

```
/etc/letsencrypt/ содержит:
├── Приватные ключи (privkey.pem)     ← КРИТИЧНО
├── Сертификаты                        ← можно перевыпустить
├── ACME аккаунт                       ← можно пересоздать
└── Конфиги обновления                 ← можно восстановить
```

### Скрипт бэкапа

```bash
#!/bin/bash
# /usr/local/bin/backup-certs.sh

BACKUP_DIR="/backup/letsencrypt"
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="$BACKUP_DIR/letsencrypt_$DATE.tar.gz"
KEEP_DAYS=30

# Создать папку бэкапа
mkdir -p $BACKUP_DIR

# Создать зашифрованный архив
tar -czf - /etc/letsencrypt/ 2>/dev/null \
  | gpg --symmetric --cipher-algo AES256 \
        --passphrase "your_strong_password" \
        --batch \
  > "$BACKUP_FILE.gpg"

echo "$(date): Backup created: $BACKUP_FILE.gpg"

# Удалить старые бэкапы
find $BACKUP_DIR -name "*.gpg" -mtime +$KEEP_DAYS -delete
echo "$(date): Old backups cleaned up"

# Проверить размер (если 0 — что-то пошло не так)
SIZE=$(stat -c%s "$BACKUP_FILE.gpg" 2>/dev/null || echo 0)
if [ "$SIZE" -eq 0 ]; then
  echo "ERROR: Backup file is empty!"
  exit 1
fi

echo "$(date): Backup size: $SIZE bytes. Done."
```

```bash
chmod +x /usr/local/bin/backup-certs.sh

# Запускать каждую ночь в 3:00
0 3 * * * /usr/local/bin/backup-certs.sh >> /var/log/cert-backup.log 2>&1
```

### Восстановление из бэкапа

```bash
# Расшифровать архив
gpg --decrypt --passphrase "your_strong_password" \
    --batch letsencrypt_20241001.tar.gz.gpg \
  | tar -xzf - -C /

# Проверить что симлинки на месте
ls -la /etc/letsencrypt/live/example.com/

# Убедиться что Nginx стартует
nginx -t && systemctl reload nginx
```

---

## 5.9 Документирование конфигурации

Шаблон для вашей инфраструктуры — заполни и положи рядом с этой заметкой.

```markdown
## Конфигурация сертификатов — [Название проекта]

### Окружение
- ОС: Ubuntu 22.04
- Оркестратор: Docker Swarm / Docker Compose / Системный Nginx
- Edge прокси: Traefik v3.0 / Nginx

### Домены
| Домен | Тип challenge | Плагин | Wildcard |
|---|---|---|---|
| example.com | HTTP-01 | --nginx | ❌ |
| *.example.com | DNS-01 | dns-cloudflare | ✅ |

### Автообновление
- Метод: systemd timer / cron / Traefik встроенный
- Расписание: каждые 12 часов
- Deploy-hook: /etc/letsencrypt/renewal-hooks/deploy/deploy.sh

### Мониторинг
- Скрипт: /usr/local/bin/cert-monitor.sh
- Расписание: 0 9 * * *
- Алерты: Telegram @yourbot → chat_id: 123456

### Бэкап
- Скрипт: /usr/local/bin/backup-certs.sh
- Папка: /backup/letsencrypt/
- Расписание: 0 3 * * *
- Хранить: 30 дней

### Контакты
- Email Let's Encrypt аккаунта: admin@example.com
- Ответственный: @username

### Последние изменения
| Дата | Изменение |
|---|---|
| 2024-10-01 | Первичная настройка |
| 2024-10-15 | Добавлен Telegram алерт |
```

---

## Итоговый чеклист

```
Получение сертификата
  □ Использовал staging для тестов
  □ Проверил dry-run перед production
  □ Сертификат получен для всех нужных доменов

Nginx конфиг
  □ Используется fullchain.pem (не cert.pem)
  □ TLS 1.2 и 1.3 включены
  □ HTTP редиректит на HTTPS
  □ nginx -t проходит без ошибок

Автообновление
  □ systemd timer активен (is-active + is-enabled)
  □ certbot renew --dry-run проходит
  □ deploy-hook создан и исполняемый (chmod +x)
  □ deploy-hook перезапускает нужный сервис

Мониторинг
  □ Скрипт проверки запущен в cron
  □ Telegram алерты работают (протестированы вручную)
  □ GitLab schedule настроен

Бэкап
  □ Скрипт бэкапа запущен в cron
  □ Восстановление протестировано хотя бы раз
  □ Бэкапы хранятся в надёжном месте

Документация
  □ Шаблон документации заполнен
  □ Ответственный назначен
  □ Контакты актуальны
```

---

## Связанные заметки

- [[01 Certbot TLS Блок Основы]]
- [[02 Certbot TLS Certbot Изнутри]]
- [[03 Certbot TLS Диагностика]]
- [[Certbot_TLS_Блок_4_Причины_Сбоев]]
- [[Docker Swarm]]
- [[Traefik]]
- [[Gitlab CI CD]]

---

*📅 Создано по мотивам реального инцидента с истечением сертификата в Docker Swarm*
