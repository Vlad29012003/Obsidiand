# 🔍 Certbot & TLS — Блок 3: Диагностика и Мониторинг

#certbot #tls #monitoring #nginx #диагностика #высоконагруженные-системы

> **Цель:** уметь найти проблему до того, как она случится + быстро диагностировать когда уже случилась.
> **Время:** ~2 часа
> **Предыдущий блок:** [[Certbot_TLS_Блок_2_Certbot_Изнутри]]

---

## 1. Логи Certbot

### Где искать

```bash
# Основной лог
/var/log/letsencrypt/letsencrypt.log

# Архивные логи (ротируются)
/var/log/letsencrypt/letsencrypt.log.1
/var/log/letsencrypt/letsencrypt.log.2.gz
```

### Как читать лог

```bash
# Последние события
tail -100 /var/log/letsencrypt/letsencrypt.log

# Только ошибки
grep -i "error\|fail\|warn" /var/log/letsencrypt/letsencrypt.log

# Последнее обновление конкретного домена
grep "example.com" /var/log/letsencrypt/letsencrypt.log | tail -50

# В реальном времени
tail -f /var/log/letsencrypt/letsencrypt.log
```

### Что искать в логах

```
# ✅ Успешное обновление выглядит так:
Cert is due for renewal, auto-renewing...
Renewing an existing certificate for example.com
Successfully received certificate.
Certificate is saved at: /etc/letsencrypt/live/example.com/fullchain.pem

# ❌ Провал challenge:
Challenge failed for domain example.com
http-01 challenge for example.com
Cleaning up challenges
IMPORTANT NOTES: Failed to renew certificate

# ❌ Rate limit:
Error: too many certificates already issued for exact set of domains

# ❌ Порт 80 недоступен:
Connection refused / Timeout during connect
```

---

## 2. `certbot renew --dry-run`

**Самая важная команда для диагностики.** Делает полный прогон обновления без реальных изменений.

```bash
# Базовый dry-run
certbot renew --dry-run

# С подробным выводом
certbot renew --dry-run -v

# Максимальная детализация
certbot renew --dry-run --debug

# Конкретный сертификат
certbot renew --dry-run --cert-name example.com
```

### Что проверяет dry-run

- Доступность портов (80 или 443)
- Работоспособность challenge
- Конфиг в `renewal/*.conf`
- Хуки (pre/post/deploy)
- Связь с ACME сервером

> ✅ Правило: запускай `--dry-run` после любых изменений в инфраструктуре (смена IP, изменение Nginx конфига, обновление Docker сервисов).

---

## 3. Проверка сертификата через OpenSSL

### Проверить сертификат на сервере (удалённо)

```bash
# Базовая проверка — дата истечения
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -dates

# Вывод:
# notBefore=Sep  1 00:00:00 2024 GMT
# notAfter=Nov 30 23:59:59 2024 GMT  ← смотришь сюда

# Полная информация о сертификате
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -text

# Только домены (CN + SAN)
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -subject -ext subjectAltName

# Цепочка сертификатов
openssl s_client -connect example.com:443 -servername example.com -showcerts 2>/dev/null
```

### Сколько дней осталось

```bash
# Показывает количество дней до истечения
domain="example.com"
expiry=$(echo | openssl s_client -connect $domain:443 -servername $domain 2>/dev/null \
  | openssl x509 -noout -enddate | cut -d= -f2)
expiry_epoch=$(date -d "$expiry" +%s)
now_epoch=$(date +%s)
days_left=$(( ($expiry_epoch - $now_epoch) / 86400 ))
echo "Дней до истечения: $days_left"
```

### Проверить локальный файл сертификата

```bash
# Прочитать сертификат из файла
openssl x509 -in /etc/letsencrypt/live/example.com/cert.pem -noout -text

# Только даты
openssl x509 -in /etc/letsencrypt/live/example.com/cert.pem -noout -dates

# Проверить что privkey соответствует сертификату (должны совпадать)
openssl x509 -noout -modulus -in /etc/letsencrypt/live/example.com/cert.pem | md5sum
openssl rsa  -noout -modulus -in /etc/letsencrypt/live/example.com/privkey.pem | md5sum
# ← оба вывода должны быть одинаковыми!

# Проверить цепочку
openssl verify -CAfile /etc/letsencrypt/live/example.com/chain.pem \
               /etc/letsencrypt/live/example.com/cert.pem
```

### Проверить конфиг Nginx

```bash
# Синтаксис конфига
nginx -t

# Какой сертификат использует Nginx
nginx -T | grep ssl_certificate
```

---

## 4. Внешние инструменты

### SSL Labs (детальный анализ)

```
https://www.ssllabs.com/ssltest/analyze.html?d=example.com
```

Показывает:
- Оценку (A+, A, B, F)
- Версии TLS
- Cipher suites
- Цепочку сертификатов
- Проблемы конфигурации

### check-host.net (проверка из разных стран)

```
https://check-host.net/check-tcp?host=example.com:443
```

Полезно когда сертификат не обновился только на части нод в Swarm.

### crt.sh (история сертификатов)

```
https://crt.sh/?q=example.com
```

Показывает все выданные сертификаты для домена — полезно для аудита и отладки rate limits.

### Команда `curl`

```bash
# Проверить что HTTPS работает
curl -I https://example.com

# Посмотреть детали сертификата
curl -vI https://example.com 2>&1 | grep -A5 "SSL certificate"

# Игнорировать ошибку сертификата (для диагностики)
curl -k https://example.com

# Проверить редирект HTTP → HTTPS
curl -I http://example.com
```

---

## 5. Мониторинг истечения сертификата

### Вариант А — Простой bash скрипт

```bash
#!/bin/bash
# /usr/local/bin/check-cert.sh

DOMAIN="example.com"
THRESHOLD=30        # алерт если меньше 30 дней
TELEGRAM_BOT_TOKEN="your_bot_token"
TELEGRAM_CHAT_ID="your_chat_id"

expiry=$(echo | openssl s_client -connect $DOMAIN:443 \
  -servername $DOMAIN 2>/dev/null \
  | openssl x509 -noout -enddate | cut -d= -f2)

expiry_epoch=$(date -d "$expiry" +%s)
now_epoch=$(date +%s)
days_left=$(( ($expiry_epoch - $now_epoch) / 86400 ))

echo "[$DOMAIN] Дней до истечения: $days_left"

if [ $days_left -lt $THRESHOLD ]; then
  MESSAGE="⚠️ ВНИМАНИЕ: Сертификат $DOMAIN истекает через $days_left дней!"
  curl -s -X POST "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/sendMessage" \
    -d chat_id="$TELEGRAM_CHAT_ID" \
    -d text="$MESSAGE"
fi
```

```bash
chmod +x /usr/local/bin/check-cert.sh

# Добавить в cron — проверять каждый день в 9:00
crontab -e
0 9 * * * /usr/local/bin/check-cert.sh >> /var/log/cert-check.log 2>&1
```

---

### Вариант Б — Проверка нескольких доменов

```bash
#!/bin/bash
# /usr/local/bin/check-all-certs.sh

DOMAINS=("example.com" "api.example.com" "admin.example.com")
THRESHOLD=30
TELEGRAM_BOT_TOKEN="your_bot_token"
TELEGRAM_CHAT_ID="your_chat_id"

send_alert() {
  curl -s -X POST "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/sendMessage" \
    -d chat_id="$TELEGRAM_CHAT_ID" \
    -d text="$1" \
    -d parse_mode="HTML"
}

for DOMAIN in "${DOMAINS[@]}"; do
  expiry=$(echo | openssl s_client -connect $DOMAIN:443 \
    -servername $DOMAIN 2>/dev/null \
    | openssl x509 -noout -enddate 2>/dev/null | cut -d= -f2)

  if [ -z "$expiry" ]; then
    send_alert "🔴 <b>$DOMAIN</b>: не удалось получить сертификат!"
    continue
  fi

  expiry_epoch=$(date -d "$expiry" +%s)
  now_epoch=$(date +%s)
  days_left=$(( ($expiry_epoch - $now_epoch) / 86400 ))

  echo "[$DOMAIN] Дней: $days_left"

  if [ $days_left -lt $THRESHOLD ]; then
    send_alert "⚠️ <b>$DOMAIN</b>: сертификат истекает через <b>$days_left дней</b>!"
  fi
done
```

---

### Вариант В — Prometheus + Alertmanager

```yaml
# prometheus.yml — scrape blackbox exporter
scrape_configs:
  - job_name: 'ssl_expiry'
    metrics_path: /probe
    params:
      module: [http_2xx]
    static_configs:
      - targets:
          - https://example.com
          - https://api.example.com
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: blackbox-exporter:9115
```

```yaml
# alertmanager rule
groups:
  - name: ssl
    rules:
      - alert: SSLCertExpiringSoon
        expr: probe_ssl_earliest_cert_expiry - time() < 86400 * 30
        for: 1h
        labels:
          severity: warning
        annotations:
          summary: "SSL сертификат истекает менее чем через 30 дней"
          description: "Домен {{ $labels.instance }}"

      - alert: SSLCertExpired
        expr: probe_ssl_earliest_cert_expiry - time() < 0
        labels:
          severity: critical
        annotations:
          summary: "SSL сертификат ИСТЁК"
```

---

## 6. Диагностика в Docker Swarm

```bash
# Проверить что все реплики сервиса используют новый сертификат
docker service ps nginx_service

# Посмотреть логи nginx сервиса
docker service logs nginx_service --tail 50

# Проверить volume с сертификатами
docker volume inspect letsencrypt_volume

# Зайти в контейнер и проверить сертификат изнутри
docker exec -it $(docker ps -q -f name=nginx) \
  openssl x509 -in /etc/letsencrypt/live/example.com/cert.pem -noout -dates

# Проверить что симлинки актуальны
docker exec -it $(docker ps -q -f name=nginx) \
  ls -la /etc/letsencrypt/live/example.com/
```

---

## Чеклист диагностики (когда что-то пошло не так)

```
1. Проверить статус сертификата
   □ certbot certificates
   □ openssl s_client -connect domain:443 | openssl x509 -noout -dates

2. Проверить логи
   □ tail -100 /var/log/letsencrypt/letsencrypt.log
   □ grep -i "error\|fail" /var/log/letsencrypt/letsencrypt.log

3. Запустить dry-run
   □ certbot renew --dry-run --debug

4. Проверить автообновление
   □ systemctl status certbot.timer
   □ systemctl list-timers | grep certbot

5. Проверить deploy-hook
   □ ls -la /etc/letsencrypt/renewal-hooks/deploy/
   □ run-parts /etc/letsencrypt/renewal-hooks/deploy/

6. Проверить Nginx
   □ nginx -t
   □ systemctl status nginx

7. В Swarm — проверить реплики
   □ docker service ps nginx_service
   □ docker service logs nginx_service
```

---

## Связанные заметки

- [[01 Certbot TLS Блок Основы]]
- [[02 Certbot TLS Certbot Изнутри]]
- [[04 Certbot TLS Причины Сбоев]]
- [[05 Certbot TLS Best_Practices]]
- [[Docker Swarm]]
- [[Мониторинг]]

---

*📅 Создано по мотивам реального инцидента с истечением сертификата в Docker Swarm*
