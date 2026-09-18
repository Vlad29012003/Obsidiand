# 💥 Certbot & TLS — Блок 4: Частые Причины Сбоев

#certbot #tls #troubleshooting #nginx #docker #высоконагруженные-системы

> **Цель:** знать врага в лицо — разобрать все типичные причины почему сертификат не обновляется.
> **Время:** ~1-2 часа
> **Предыдущий блок:** [[Certbot_TLS_Блок_3_Диагностика]]

---

## Карта причин сбоев

```
Сертификат не обновился
│
├── 1. Порт 80 закрыт / недоступен
├── 2. Nginx не перезапустился после обновления
├── 3. systemd timer отключён или упал
├── 4. Rate limits Let's Encrypt
├── 5. DNS проблемы
├── 6. Права доступа на файлы
├── 7. Docker / Swarm специфика
└── 8. Certbot обновился — изменилось поведение
```

---

## 1. Порт 80 закрыт — HTTP-01 не проходит

### Симптомы

```
Challenge failed for domain example.com
Timeout during connect (likely firewall problem)
Connection refused
```

### Причины

```bash
# Firewall закрыл порт 80
ufw status | grep 80
iptables -L | grep 80

# Nginx не слушает порт 80
ss -tlnp | grep :80
netstat -tlnp | grep :80

# В Docker — порт не проброшен
docker ps | grep nginx
# Должно быть: 0.0.0.0:80->80/tcp
```

### Решение

```bash
# Открыть порт в ufw
ufw allow 80/tcp
ufw allow 443/tcp

# Открыть в iptables
iptables -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# Проверить что Nginx слушает 80
nginx -t && systemctl reload nginx

# Проверить снаружи
curl -I http://example.com
```

### Альтернатива — перейти на DNS-01

Если порт 80 намеренно закрыт (политика безопасности) — используй DNS-01 challenge:

```bash
certbot certonly \
  --dns-cloudflare \
  --dns-cloudflare-credentials ~/.secrets/cloudflare.ini \
  -d example.com
```

---

## 2. Nginx не перезапустился после обновления

### Симптомы

```
Сертификат обновился (certbot certificates показывает новую дату)
Но браузер всё равно видит старый истёкший сертификат
```

### Причина

Certbot обновил файлы в `/etc/letsencrypt/live/` но Nginx продолжает держать в памяти старый сертификат. Нужен reload.

### Диагностика

```bash
# Когда Nginx последний раз перезапускался?
systemctl status nginx | grep "Active:"

# Какой сертификат видит Nginx прямо сейчас (из памяти)
echo | openssl s_client -connect localhost:443 2>/dev/null \
  | openssl x509 -noout -dates

# Какой сертификат лежит на диске
openssl x509 -in /etc/letsencrypt/live/example.com/cert.pem -noout -dates

# Если даты разные — Nginx не перезагрузился!
```

### Решение — убедиться что deploy-hook работает

```bash
# Проверить наличие хука
ls -la /etc/letsencrypt/renewal-hooks/deploy/

# Проверить содержимое
cat /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh

# Должно быть:
#!/bin/bash
systemctl reload nginx

# Проверить права (должен быть executable)
chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh

# Запустить хук вручную
run-parts /etc/letsencrypt/renewal-hooks/deploy/
```

### Для Docker контейнера

```bash
# deploy-hook для Docker
#!/bin/bash
CONTAINER=$(docker ps -q -f name=nginx)
if [ -n "$CONTAINER" ]; then
  docker exec $CONTAINER nginx -s reload
  echo "$(date): Nginx reloaded in container $CONTAINER"
else
  echo "$(date): ERROR — nginx container not found!"
  exit 1
fi
```

### Для Docker Swarm

```bash
# В Swarm reload недостаточно — нужно обновить сервис
#!/bin/bash
docker service update --force nginx_stack_nginx
echo "$(date): Swarm service force-updated"
```

> ⚠️ `nginx -s reload` в Swarm перезагружает только один контейнер на одной ноде. Остальные реплики продолжают использовать старый сертификат!

---

## 3. systemd timer отключён или упал

### Симптомы

```
Сертификат давно не обновлялся
certbot renew --dry-run работает, но автоматически не запускается
```

### Диагностика

```bash
# Статус timer
systemctl status certbot.timer

# Когда последний раз запускался и когда следующий запуск
systemctl list-timers | grep certbot

# Вывод должен быть примерно такой:
# NEXT                         LEFT     LAST                         PASSED  UNIT
# Mon 2024-10-14 12:00:00 UTC  5h left  Mon 2024-10-14 00:00:00 UTC  7h ago  certbot.timer

# Статус самого сервиса (не timer)
systemctl status certbot.service

# Посмотреть историю запусков
journalctl -u certbot.service --since "30 days ago"
```

### Решение

```bash
# Включить и запустить timer
systemctl enable certbot.timer
systemctl start certbot.timer

# Проверить что включился
systemctl is-active certbot.timer   # должно быть: active
systemctl is-enabled certbot.timer  # должно быть: enabled

# Если используешь cron вместо timer
crontab -l | grep certbot
# Должна быть запись типа:
# 0 0,12 * * * certbot renew --quiet
```

### Частая ловушка

```bash
# После обновления системы timer мог сброситься
# После apt upgrade — всегда проверяй:
systemctl is-active certbot.timer
```

---

## 4. Rate Limits Let's Encrypt

### Симптомы

```
Error: too many certificates already issued for exact set of domains
Error: too many failed authorizations recently
```

### Лимиты (повторение из Блока 1)

| Лимит | Значение | Сброс |
|---|---|---|
| Сертификатов на домен | 50 в неделю | Скользящее окно 7 дней |
| Дублирующих сертификатов | 5 в неделю | Скользящее окно 7 дней |
| Неудачных попыток | 5 в час | 1 час |
| Новых аккаунтов | 10 в день / IP | 1 день |

### Диагностика

```bash
# Посмотреть историю выданных сертификатов
# Заходим на: https://crt.sh/?q=example.com
# Смотрим сколько сертификатов выдано за последние 7 дней

# Локально — смотрим логи
grep "too many" /var/log/letsencrypt/letsencrypt.log
grep "rate limit" /var/log/letsencrypt/letsencrypt.log
```

### Решение

```bash
# 1. Подождать сброса лимита (до 7 дней)

# 2. Пока ждёшь — использовать staging для тестов
certbot renew --staging --dry-run

# 3. Если нужен сертификат прямо сейчас — 
#    можно использовать существующий если он ещё не истёк
certbot certificates

# 4. Для предотвращения в будущем — НЕ запускать certbot вручную
#    без --dry-run в тестах, использовать staging окружение
```

### Как не попасть в rate limit

```bash
# ВСЕГДА тестировать через staging
certbot certonly --staging -d example.com

# Только убедившись что всё работает — production
certbot certonly -d example.com
```

---

## 5. DNS проблемы

### Симптомы

```
DNS problem: NXDOMAIN looking up A for example.com
DNS problem: query timed out looking up CAA for example.com
Incorrect TXT record for DNS-01 challenge
```

### Диагностика

```bash
# Проверить A запись домена
dig A example.com
nslookup example.com

# Проверить что домен резолвится в правильный IP
curl -I http://example.com
# Сравнить IP с IP сервера: hostname -I

# Для DNS-01 — проверить TXT запись
dig TXT _acme-challenge.example.com

# Проверить CAA записи (могут блокировать Let's Encrypt)
dig CAA example.com
# Если есть CAA — должна быть запись разрешающая letsencrypt.org:
# example.com. CAA 0 issue "letsencrypt.org"
```

### Частые ситуации

#### Домен указывает на старый IP

```bash
# Домен ещё указывает на старый сервер после миграции
dig A example.com    # показывает старый IP
hostname -I          # показывает новый IP

# Решение: обновить A запись в DNS и подождать TTL
# Проверить TTL: dig A example.com | grep TTL
```

#### CAA запись блокирует Let's Encrypt

```bash
# Проверить CAA
dig CAA example.com

# Если видишь только другой CA (например Comodo):
# example.com. CAA 0 issue "comodoca.com"
# — Let's Encrypt не сможет выдать сертификат

# Решение: добавить запись для Let's Encrypt
# example.com. CAA 0 issue "letsencrypt.org"
```

#### DNS-01: TXT запись не успела применится

```bash
# После создания TXT записи нужно подождать TTL
# Проверить TTL записи
dig TXT _acme-challenge.example.com | grep TTL

# Certbot для DNS плагинов имеет параметр задержки
certbot certonly \
  --dns-cloudflare \
  --dns-cloudflare-propagation-seconds 60 \  # ждать 60 сек
  -d example.com
```

---

## 6. Права доступа на файлы

### Симптомы

```
Permission denied: '/etc/letsencrypt/...'
FileNotFoundError
Error: Could not read cert file
```

### Диагностика

```bash
# Проверить права на папку letsencrypt
ls -la /etc/letsencrypt/
ls -la /etc/letsencrypt/live/
ls -la /etc/letsencrypt/live/example.com/

# Правильные права:
# drwx------ root root  /etc/letsencrypt/
# drwxr-xr-x root root  /etc/letsencrypt/live/
# lrwxrwxrwx root root  /etc/letsencrypt/live/example.com/cert.pem -> ...

# Проверить что Nginx может читать сертификат
sudo -u www-data cat /etc/letsencrypt/live/example.com/cert.pem
```

### Решение

```bash
# Восстановить правильные права
chmod 755 /etc/letsencrypt/
chmod 755 /etc/letsencrypt/live/
chmod 755 /etc/letsencrypt/archive/
chmod 644 /etc/letsencrypt/live/example.com/*.pem
chmod 600 /etc/letsencrypt/live/example.com/privkey.pem

# Владелец должен быть root
chown -R root:root /etc/letsencrypt/

# Если Nginx запущен под другим пользователем
# добавить пользователя в группу или настроить ACL
```

### В Docker — проблема с volume

```bash
# Проверить маппинг volume
docker inspect nginx_container | grep -A20 "Mounts"

# Частая ошибка — volume смонтирован в неправильную папку
# Должно быть: /etc/letsencrypt -> /etc/letsencrypt

# Проверить что симлинки работают внутри контейнера
docker exec nginx_container ls -la /etc/letsencrypt/live/example.com/
# Симлинки должны резолвиться — если указывают на ../archive/
# и archive не смонтирован — сертификат не прочитается!
```

> ⚠️ Частая ловушка в Docker: монтируют только `/etc/letsencrypt/live/` но забывают `/etc/letsencrypt/archive/`. Симлинки из `live/` указывают на `archive/` — без него файлы недоступны!

```yaml
# Правильный docker-compose.yml
volumes:
  - /etc/letsencrypt:/etc/letsencrypt:ro  # монтировать ВСЮ папку
  # НЕ делай так:
  # - /etc/letsencrypt/live:/etc/letsencrypt/live  # симлинки сломаются!
```

---

## 7. Docker / Swarm специфика

### Проблема: запрос Let's Encrypt попадает не на ту ноду

```
В Swarm с несколькими нодами HTTP-01 challenge может упасть
потому что балансировщик отправил запрос на ноду
где нет файла challenge
```

```bash
# Диагностика: смотреть на какой ноде запущен сервис
docker service ps nginx_service

# Решение 1: Перейти на DNS-01 (рекомендуется)
certbot certonly --dns-cloudflare ...

# Решение 2: Запустить certbot только на manager ноде
# и ограничить nginx сервис той же нодой для challenge
```

### Проблема: сертификат обновился но контейнер не видит изменений

```bash
# Причина: Docker кеширует volume, reload не помогает
# Решение: force update сервиса

docker service update --force nginx_stack_nginx

# Или пересоздать контейнер
docker-compose up -d --force-recreate nginx
```

### Проблема: Certbot внутри контейнера не имеет доступа к порту 80

```yaml
# docker-compose.yml — certbot контейнер должен иметь порт 80
services:
  certbot:
    image: certbot/certbot
    volumes:
      - /etc/letsencrypt:/etc/letsencrypt
      - /var/www/html:/var/www/html
    # ports НЕ нужны если используется webroot через nginx
```

---

## 8. Certbot обновился — изменилось поведение

### Симптомы

```
После apt upgrade certbot перестал работать
Изменились пути или параметры команд
Конфликт плагинов
```

### Диагностика

```bash
# Версия certbot
certbot --version

# Версия плагинов
pip show certbot-dns-cloudflare
apt list --installed | grep certbot

# Логи после обновления
journalctl -u certbot.service --since "yesterday"
```

### Решение

```bash
# Зафиксировать версию certbot через apt
apt-mark hold certbot

# Или использовать snap (самообновляемый, более стабильный)
snap install --classic certbot
snap set certbot trust-plugin-with-root=ok
snap install certbot-dns-cloudflare

# Проверить после обновления
certbot renew --dry-run
```

---

## Алгоритм диагностики сбоя

```
Сертификат не обновился автоматически
│
├── Шаг 1: certbot certificates
│   └── Смотрим дату — когда истёк и когда последнее обновление
│
├── Шаг 2: grep -i "error\|fail" /var/log/letsencrypt/letsencrypt.log
│   ├── "timeout / connection refused" → причина 1 (порт 80)
│   ├── "too many certificates"        → причина 4 (rate limit)
│   ├── "DNS problem"                  → причина 5 (DNS)
│   └── "Permission denied"            → причина 6 (права)
│
├── Шаг 3: systemctl status certbot.timer
│   └── inactive / failed → причина 3 (timer)
│
├── Шаг 4: certbot renew --dry-run
│   └── Если dry-run проходит но сертификат старый → причина 2 (hook)
│
└── Шаг 5: В Docker/Swarm
    ├── docker service ps nginx_service
    └── docker exec nginx ls -la /etc/letsencrypt/live/
```

---

## Связанные заметки

- [[01 Certbot TLS Блок Основы]]
- [[02 Certbot TLS Certbot Изнутри]]
- [[02 Certbot TLS Certbot Изнутри]]
- [[05 Certbot TLS Best_Practices]]
- [[Docker Swarm]]

---
