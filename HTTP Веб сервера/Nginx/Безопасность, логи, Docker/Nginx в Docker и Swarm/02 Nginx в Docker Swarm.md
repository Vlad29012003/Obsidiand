# 02 Nginx в Docker Swarm

**Тема:** Nginx в Docker и Swarm  
**Раздел:** HTTP Веб серверы → Nginx → Безопасность, логи, Docker → Docker  
**Теги:** #nginx #swarm #docker-configs #docker-secrets #rolling-update

---

## Теория

### Docker Swarm vs docker-compose — ключевые отличия для Nginx

```
docker-compose:
  Один хост, bind mount, файлы на диске хоста
  Конфиги — обычные файлы

Docker Swarm:
  Несколько нод, контейнер может запуститься на ЛЮБОЙ ноде
  Bind mount на конкретный файл хоста — не гарантирован
  Решение: Docker configs и Docker secrets — данные распределяются
            по кластеру автоматически через Raft consensus
```

---

### Docker configs — конфиг Nginx в кластере

```bash
# Создать config из файла
docker config create nginx_conf ./nginx.conf

# Обновить config — нельзя изменить существующий,
# нужно создать новую версию
docker config create nginx_conf_v2 ./nginx.conf.new
```

```yaml
# docker-stack.yml
version: "3.8"

services:
  nginx:
    image: nginx:1.25-alpine
    ports:
      - "80:80"
      - "443:443"
    configs:
      - source: nginx_conf
        target: /etc/nginx/nginx.conf
        mode: 0444
    secrets:
      - source: ssl_cert
        target: /etc/nginx/ssl/cert.pem
        mode: 0444
      - source: ssl_key
        target: /etc/nginx/ssl/key.pem
        mode: 0400
    deploy:
      replicas: 2
      update_config:
        parallelism: 1
        delay: 10s
        order: start-first
        failure_action: rollback

configs:
  nginx_conf:
    external: true

secrets:
  ssl_cert:
    external: true
  ssl_key:
    external: true
```

```bash
# Деплой стека
docker stack deploy -c docker-stack.yml web
```

---

### Docker secrets — SSL-сертификаты и ключи

```bash
# Создать secret из файла (например, SSL-сертификат)
docker secret create ssl_cert /etc/letsencrypt/live/example.com/fullchain.pem
docker secret create ssl_key /etc/letsencrypt/live/example.com/privkey.pem

# Посмотреть список
docker secret ls
```

> [!important] Secrets vs Configs — принципиальная разница
> `docker configs` — для несекретных данных (nginx.conf, mime.types). Значения можно просмотреть через `docker config inspect --pretty`.
>
> `docker secrets` — для чувствительных данных (SSL-ключи, пароли, токены). Значение **нельзя** извлечь обратно после создания — только перезаписать. Внутри контейнера монтируется в `/run/secrets/<name>` как файл (не переменная окружения).

```nginx
# nginx.conf — пути к секретам внутри контейнера
ssl_certificate     /run/secrets/ssl_cert;
ssl_certificate_key /run/secrets/ssl_key;
```

---

### Rolling update — обновление конфига без даунтайма

Сценарий: нужно обновить nginx.conf в работающем стеке.

```bash
# Шаг 1 — создать новую версию config
docker config create nginx_conf_v2 ./nginx.conf.new

# Шаг 2 — обновить сервис, указав новый config
docker service update \
  --config-rm nginx_conf \
  --config-add source=nginx_conf_v2,target=/etc/nginx/nginx.conf \
  web_nginx

# Swarm пересоздаёт реплики по одной (согласно update_config)
# Старые реплики со старым конфигом продолжают работать,
# пока новые с новым конфигом не пройдут health check
```

```yaml
# update_config в стек-файле
deploy:
  update_config:
    parallelism: 1         # обновлять по 1 реплике за раз
    delay: 10s             # пауза между обновлением реплик
    order: start-first     # сначала запустить новую, потом остановить старую
    failure_action: rollback  # откатить если health check не прошёл
  rollback_config:
    parallelism: 1
    delay: 5s
```

> [!info] start-first vs stop-first
> `order: start-first` — Swarm сначала запускает новую реплику и проверяет её health check, и только после успешного запуска останавливает старую. В этот момент есть replicas+1 контейнеров. Это zero-downtime обновление, но требует что сервис выдержит кратковременное увеличение числа реплик.
>
> `order: stop-first` (дефолт) — сначала останавливает старую реплику, потом запускает новую. Короткий даунтайм для этой конкретной реплики гарантирован, но меньше потребление ресурсов во время обновления.

---

### Health check в Swarm — интеграция с rolling update

```yaml
services:
  nginx:
    image: nginx:1.25-alpine
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/health"]
      interval: 10s
      timeout: 5s
      retries: 3
      start_period: 15s
    deploy:
      update_config:
        failure_action: rollback   # откат если health check не прошёл
```

Swarm использует health check для принятия решений при rolling update:
- Новая реплика запустилась → Swarm ждёт пока health check станет `healthy`
- Если health check не проходит за `retries × interval` → `failure_action: rollback`
- Весь стек автоматически откатывается на предыдущую рабочую версию

---

### Обновление SSL-сертификата в Swarm

Certbot в Docker Swarm — нетривиальная задача. Несколько подходов:

#### Подход 1 — пересоздание secret при обновлении сертификата

```bash
# Скрипт для обновления SSL (запускается на ноде-менеджере)
#!/bin/bash
set -e

# Продление через certbot на хосте
certbot renew --quiet

# Удалить старый secret
docker secret rm ssl_cert ssl_key 2>/dev/null || true

# Создать новые
docker secret create ssl_cert /etc/letsencrypt/live/example.com/fullchain.pem
docker secret create ssl_key /etc/letsencrypt/live/example.com/privkey.pem

# Форсировать rolling update сервиса (secrets не обновляются автоматически)
docker service update --force web_nginx
```

> [!warning] Docker secrets нельзя обновить "на месте"
> Уже примонтированный secret в контейнер **не обновляется автоматически** при изменении значения secret в Swarm. Для применения нового сертификата нужно либо пересоздать service (`--force update`), либо обновить сервис через `--secret-rm` + `--secret-add` с новым именем secret.

#### Подход 2 — внешний volume с сертификатами

```yaml
services:
  nginx:
    volumes:
      - certs:/etc/nginx/ssl:ro

  certbot:
    image: certbot/certbot
    volumes:
      - certs:/etc/letsencrypt
    entrypoint: ["certbot", "renew", "--webroot", "-w", "/var/www"]
    deploy:
      restart_policy:
        condition: none

volumes:
  certs:
    driver: local
```

Nginx и certbot разделяют volume с сертификатами. После обновления certbot — отправить nginx сигнал reload через `docker exec` или deployer-hook.

---

### nginx.conf.template + envsubst в Swarm

```yaml
# docker-stack.yml
services:
  nginx:
    image: my-nginx:latest
    environment:
      - BACKEND_SERVICE=api_service
      - BACKEND_PORT=8000
    configs:
      - source: nginx_template
        target: /etc/nginx/templates/default.conf.template

configs:
  nginx_template:
    external: true
```

Официальный образ при старте обрабатывает `*.template` через envsubst автоматически — можно хранить шаблон в Docker config (несекретные данные) и подставлять адреса сервисов через environment.

---

## Практика

### Задание 1 — инициализировать Swarm и создать первый стек

```bash
# Инициализация (если не инициализирован)
docker swarm init

# Создать config
docker config create nginx_conf ./nginx.conf

# Создать минимальный стек
cat << 'EOF' > stack.yml
version: "3.8"
services:
  nginx:
    image: nginx:1.25-alpine
    ports:
      - "8080:80"
    configs:
      - source: nginx_conf
        target: /etc/nginx/nginx.conf
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/health"]
      interval: 10s
      retries: 3
    deploy:
      replicas: 2
configs:
  nginx_conf:
    external: true
EOF

docker stack deploy -c stack.yml test_web

# Проверить статус
docker stack ps test_web
docker service ls
```

### Задание 2 — rolling update конфига

```bash
# Изменить конфиг
cp nginx.conf nginx.conf.v2
echo "# v2" >> nginx.conf.v2

# Создать новую версию config
docker config create nginx_conf_v2 ./nginx.conf.v2

# Применить rolling update
docker service update \
  --config-rm nginx_conf \
  --config-add source=nginx_conf_v2,target=/etc/nginx/nginx.conf \
  test_web_nginx

# Наблюдать за обновлением
docker service ps test_web_nginx
```

### Задание 3 — создать secret и использовать в сервисе

```bash
# Создать secret (например, API-ключ)
echo "my-secret-api-key" | docker secret create api_key -

# Обновить сервис
docker service update \
  --secret-add source=api_key,target=/run/secrets/api_key \
  test_web_nginx

# Проверить что secret смонтирован внутри контейнера
TASK=$(docker service ps test_web_nginx -q | head -1)
docker exec $(docker inspect $TASK --format='{{.Status.ContainerStatus.ContainerID}}') \
  cat /run/secrets/api_key
```

---

> [!question]- Вопросы для собеса
>
> **Q: В чём разница между Docker configs и Docker secrets, и что использовать для nginx.conf, а что для SSL-ключа?**
> A: Docker configs — для несекретных конфигурационных данных (nginx.conf, mime.types), значение можно прочитать через `docker config inspect`. Docker secrets — для чувствительных данных (SSL-ключи, пароли), значение нельзя извлечь после создания, монтируется в контейнер только в виде файла. Для nginx.conf — configs, для SSL-ключа — secrets.
>
> ---
>
> **Q: Почему при обновлении nginx.conf в Swarm нельзя просто изменить существующий Docker config?**
> A: Docker configs иммутабельны — значение существующего config нельзя изменить, только удалить и создать заново. Принятая практика — создавать новую версию config с другим именем (`nginx_conf_v2`) и обновлять сервис через `--config-rm` + `--config-add`, что запускает rolling update.
>
> ---
>
> **Q: Что такое order: start-first в update_config и почему это важно для zero-downtime деплоя Nginx?**
> A: `start-first` означает что Swarm сначала запускает новую реплику и проверяет её health check, и только после успешного прохождения проверки останавливает старую. В этот момент кратковременно работают обе реплики. Это гарантирует что входящий трафик всегда есть куда направить — нет момента когда старая уже остановлена, а новая ещё не готова.
>
> ---
>
> **Q: Как обновить SSL-сертификат в работающем Swarm-сервисе?**
> A: Поскольку примонтированные secrets не обновляются автоматически, нужно: создать новый secret с новым именем (или пересоздать под тем же именем через rm+create), затем форсировать rolling update сервиса через `docker service update --force` или через `--secret-rm` + `--secret-add`. Swarm пересоздаст реплики с новым секретом.
>
> ---
>
> **Q: Как безопасно передать адрес backend в конфиг Nginx в Swarm, если он может меняться?**
> A: Через комбинацию envsubst-шаблона и environment-переменных. Конфиг хранится как шаблон в Docker config (`*.template`), адрес backend задаётся через `environment` в stack-файле. Официальный образ nginx при старте автоматически обрабатывает шаблоны через envsubst, подставляя значения переменных окружения — при изменении адреса достаточно обновить environment сервиса и запустить rolling update.

---

## Связанные темы

- [[00 Nginx в Docker и Swarm — Индекс]] — оглавление блока, блок закрыт полностью
- [[01 Nginx в Docker-контейнере]] — предыдущий топик
- [[03 Редирект HTTP в HTTPS и Lets Encrypt]] — certbot в Swarm требует дополнительных решений
