# 🔐 Certbot & TLS — Блок 1: Основы

#certbot #tls #ssl #letsencrypt #security #высоконагруженные-системы

> **Цель:** понять, что происходит под капотом при выдаче и обновлении сертификата.
> **Время:** ~2-3 часа

---

## 1. Как работает TLS/SSL

### Что такое TLS?

**TLS (Transport Layer Security)** — протокол шифрования, который защищает данные между клиентом и сервером. SSL — устаревшее название, сейчас используется TLS 1.2 и TLS 1.3.

### Рукопожатие (TLS Handshake)

```
Клиент                          Сервер
  |                               |
  |-- ClientHello --------------> |   (версия TLS, список cipher suites)
  |                               |
  |<-- ServerHello --------------|   (выбранный cipher suite)
  |<-- Certificate --------------|   (публичный сертификат сервера)
  |<-- ServerHelloDone ----------|
  |                               |
  |-- проверяет сертификат        |
  |-- ClientKeyExchange -------> |   (pre-master secret, зашифрован публичным ключом)
  |-- ChangeCipherSpec --------> |
  |-- Finished ----------------> |
  |                               |
  |<-- ChangeCipherSpec ----------|
  |<-- Finished -----------------|
  |                               |
  |====== зашифрованный канал ====|
```

**TLS 1.3** упростил этот процесс — рукопожатие занимает 1 RTT вместо 2.

### Цепочка доверия (Chain of Trust)

```
Root CA (корневой, встроен в ОС/браузер)
    └── Intermediate CA (промежуточный)
            └── Твой сертификат (leaf certificate)
```

- **Root CA** — доверенный центр сертификации (DigiCert, Let's Encrypt ISRG Root X1 и т.д.)
- **Intermediate CA** — промежуточный, подписан Root CA
- **Leaf** — сертификат твоего домена, подписан Intermediate CA

> 💡 Браузер доверяет сертификату потому, что вся цепочка ведёт к Root CA, которому он уже доверяет.

### Что содержит сертификат?

- Доменное имя (CN / SAN)
- Публичный ключ
- Срок действия (Not Before / Not After)
- Подпись CA
- Серийный номер

```bash
# Посмотреть содержимое сертификата
openssl x509 -in /etc/letsencrypt/live/example.com/cert.pem -text -noout
```

---

## 2. Что такое Let's Encrypt

**Let's Encrypt** — бесплатный, автоматизированный CA, созданный в 2015 году организацией ISRG (Internet Security Research Group). Поддерживается Mozilla, EFF, Cisco и другими.

### Ключевые характеристики

| Параметр         | Значение                                                    |
| ---------------- | ----------------------------------------------------------- |
| Стоимость        | Бесплатно                                                   |
| Срок сертификата | **90 дней** (намеренно — чтобы автоматизировать обновление) |
| Тип сертификатов | DV (Domain Validation) — только проверка владения доменом   |
| Wildcard         | ✅ Поддерживается (только через DNS-01)                      |
| OV / EV          | ❌ Не выдаёт                                                 |

### Rate Limits (важно знать!)

| Лимит                       | Значение                      |
| --------------------------- | ----------------------------- |
| Сертификатов на домен       | 50 в неделю                   |
| Дублирующих сертификатов    | 5 в неделю                    |
| Неудачных попыток валидации | 5 в час на аккаунт/хост/домен |
| Новых аккаунтов             | 10 в день с одного IP         |

> ⚠️ Если превысишь лимит — получишь ошибку `too many certificates already issued`. Для тестирования используй **staging окружение**:
> ```bash
> certbot --staging ...
> ```

### Staging vs Production

```bash
# Staging — для тестов, сертификаты не доверенные, но без rate limits
certbot certonly --staging --webroot -w /var/www/html -d example.com

# Production — боевые сертификаты
certbot certonly --webroot -w /var/www/html -d example.com
```

---

## 3. Протокол ACME

**ACME (Automatic Certificate Management Environment)** — протокол (RFC 8555), который позволяет автоматически получать и обновлять сертификаты. Certbot — это клиент ACME.

### Как работает процесс получения сертификата

```
Certbot                          Let's Encrypt (ACME сервер)
   |                                      |
   |-- 1. Создать аккаунт (JWK ключ) --> |
   |                                      |
   |-- 2. Запросить сертификат ---------->|
   |       (указываем домен)              |
   |                                      |
   |<-- 3. Получить challenge ------------|
   |       (задание для подтверждения)    |
   |                                      |
   |-- 4. Выполнить challenge             |
   |       (разместить токен)             |
   |                                      |
   |-- 5. Сообщить "готово" ------------>|
   |                                      |
   |       Let's Encrypt проверяет...     |
   |                                      |
   |<-- 6. Сертификат выдан -------------|
```

### Хранение ключей Certbot

```
/etc/letsencrypt/
├── accounts/          # Аккаунты ACME (приватные ключи аккаунта)
├── archive/           # Все версии сертификатов
│   └── example.com/
│       ├── cert1.pem, cert2.pem ...
│       ├── chain1.pem ...
│       ├── fullchain1.pem ...
│       └── privkey1.pem ...
├── live/              # Симлинки на актуальные сертификаты
│   └── example.com/
│       ├── cert.pem -> ../../archive/.../cert2.pem
│       ├── chain.pem
│       ├── fullchain.pem   ← используй этот в Nginx
│       └── privkey.pem     ← и этот
├── renewal/           # Конфиги автообновления
│   └── example.com.conf
└── renewal-hooks/     # Хуки
    ├── pre/
    ├── deploy/        ← сюда кладём скрипт перезапуска Nginx
    └── post/
```

---

## 4. Типы Challenge

Challenge — это способ доказать Let's Encrypt, что ты владеешь доменом.

### HTTP-01

```
Let's Encrypt делает GET запрос:
http://example.com/.well-known/acme-challenge/<token>

Certbot должен отдать: <token>.<thumbprint>
```

**Когда использовать:** самый простой вариант, сервер доступен из интернета на порту 80.

**Ограничения:**
- ❌ Не работает для wildcard (`*.example.com`)
- ❌ Порт 80 должен быть открыт
- ❌ Проблематично в Docker Swarm (запрос может попасть не на ту ноду)

---

### DNS-01

```
Certbot создаёт TXT запись:
_acme-challenge.example.com → <token>

Let's Encrypt проверяет DNS
```

**Когда использовать:** wildcard сертификаты, сервер не доступен из интернета, Docker Swarm.

**Ограничения:**
- ⚙️ Нужен API доступ к DNS провайдеру (Cloudflare, Route53 и т.д.)
- ⏱️ Небольшая задержка из-за TTL DNS записей

```bash
# Пример с Cloudflare
certbot certonly \
  --dns-cloudflare \
  --dns-cloudflare-credentials ~/.secrets/cloudflare.ini \
  -d example.com \
  -d "*.example.com"
```

---

### TLS-ALPN-01

```
Верификация через TLS на порту 443
(специальный ALPN протокол acme-tls/1)
```

**Когда использовать:** редко, когда доступен только 443 порт, но не 80.

---

### Сравнительная таблица

| | HTTP-01 | DNS-01 | TLS-ALPN-01 |
|---|---|---|---|
| Wildcard | ❌ | ✅ | ❌ |
| Нужен порт 80 | ✅ | ❌ | ❌ |
| Нужен порт 443 | ❌ | ❌ | ✅ |
| API DNS | ❌ | ✅ | ❌ |
| Docker Swarm | ⚠️ сложно | ✅ рекомендуется | ❌ |

---

## Связанные заметки

- [[02 Certbot TLS Certbot Изнутри]]
- [[03 Certbot TLS Диагностика]]
- [[04 Certbot TLS Причины Сбоев]]
- [[05 Certbot TLS Best_Practices]]
- [[Docker Swarm]]
- [[Высоконагруженные-системы]]

---

## Быстрые команды

```bash
# Проверить сертификат на сервере
openssl s_client -connect example.com:443 -servername example.com | openssl x509 -noout -dates

# Сколько дней осталось до истечения
echo | openssl s_client -connect example.com:443 2>/dev/null | openssl x509 -noout -enddate

# Dry-run обновления (без реального обновления)
certbot renew --dry-run

# Список всех сертификатов
certbot certificates
```

---

*📅 Создано по мотивам реального инцидента с истечением сертификата в Docker Swarm*
*🔗 Источник: RFC 8555 (ACME), Let's Encrypt документация*
