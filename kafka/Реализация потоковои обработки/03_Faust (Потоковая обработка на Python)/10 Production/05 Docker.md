# 🐳 Docker

> [!abstract] Кратко
> Faust-приложение в проде почти всегда запускается в контейнере — каждый worker-процесс как отдельный контейнер/под. Ключевые темы: правильный образ, graceful shutdown, persistent volume под RocksDB, и особенности деплоя в Docker Swarm/Kubernetes применительно к stateful природе Faust.

---

## 🎯 Зачем разбирать отдельно

Faust — не совсем обычный stateless-сервис для контейнеризации: у него есть локальное состояние (RocksDB), важен graceful shutdown (см. [[Lifecycle]]), и масштабирование связано с партициями, а не просто "добавить реплику". Эти особенности напрямую влияют на Dockerfile и деплой-конфигурацию.

---

## 🧠 Основная идея

```text
┌─────────────────────────────────────┐
│         Docker Container             │
│                                       │
│   Faust Worker Process                │
│     ├── Kafka Consumer/Producer       │
│     ├── RocksDB (на persistent volume)│
│     └── Web server (/health)          │
└─────────────────────────────────────┘
```

---

## 🔧 Базовый Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Не запускать от root
RUN useradd -m faustuser
USER faustuser

CMD ["faust", "-A", "myapp", "worker", "-l", "info"]
```

---

## 🔍 Docker Swarm: сервис с учётом партиций и state

```yaml
# docker-compose.yml для Swarm-стека
version: '3.8'

services:
  faust-worker:
    image: myregistry/faust-worker:latest
    environment:
      - FAUST_BROKER=kafka://kafka-1:9092;kafka-2:9092
      - FAUST_STORE=rocksdb:///data/state
    volumes:
      - faust-state:/data/state    # persistent volume для RocksDB
    deploy:
      replicas: 3                   # не больше числа партиций!
      restart_policy:
        condition: on-failure
      update_config:
        order: start-first          # минимизировать простой при деплое
        parallelism: 1              # обновлять по одному инстансу, не все сразу
        delay: 30s
      resources:
        limits:
          memory: 1G
    stop_grace_period: 60s          # время на graceful shutdown

volumes:
  faust-state:
    driver: local   # или сетевой драйвер для отказоустойчивости между нодами
```

---

## ⚙️ Ключевые Docker-специфичные моменты для Faust

| Момент | Почему важен |
|---|---|
| **`stop_grace_period` / `terminationGracePeriodSeconds`** | Faust должен успеть закоммитить офсеты и корректно завершиться (см. [[Lifecycle]]) — иначе риск дублей |
| **Persistent volume под RocksDB** | Без него каждый рестарт = полное recovery с нуля из changelog (см. [[State Recovery]]) |
| **`update_config: order: start-first`** (Swarm) / rolling update strategy (K8s) | Минимизирует окно, когда партиции временно недоступны при деплое |
| **`replicas` ≤ число партиций** | Больше реплик, чем партиций — лишние простаивают |
| **Не запускать от root** | Стандартная практика безопасности контейнеров |
| **Health-check эндпоинт** (`/health`) | Faust worker поднимает встроенный веб-сервер — использовать для readiness/liveness |

---

## 🏗️ Volume и привязка к ноде (Swarm-специфика)

В Docker Swarm при использовании **локального** volume-драйвера контейнер должен пересоздаваться **на той же ноде**, чтобы данные RocksDB были доступны (иначе recovery будет с нуля при каждом переносе на другую ноду). Это можно обеспечить через `placement constraints`, либо использовать сетевой volume-драйвер, доступный со всех нод кластера — выбор зависит от инфраструктуры.

```yaml
deploy:
  placement:
    constraints:
      - node.labels.faust-worker-id == worker-1   # закрепление за конкретной нодой
```

---

## ⚠️ Типичные ошибки

- Использовать `restart: always` без учёта `stop_grace_period` — контейнер убивается раньше, чем Faust успевает докоммитить офсеты.
- Не использовать persistent volume — recovery каждый раз с нуля, что особенно болезненно при частых деплоях.
- Обновлять все реплики одновременно (`parallelism` = все сразу) — временно теряется весь параллелизм обработки на время деплоя.
- Не устанавливать лимиты памяти — RocksDB может расти неконтролируемо и привести к OOM-килу ноды.

---

## 🚀 Production

- `stop_grace_period`/`terminationGracePeriodSeconds` — с запасом под реальное время graceful shutdown, протестированное под нагрузкой.
- Rolling update с `parallelism: 1` (или небольшим числом) — компромисс между скоростью деплоя и сохранением throughput.
- Мониторить использование диска под RocksDB volume — рост state со временем требует планирования capacity.

---

## 🔗 Связанные концепции
- [[Lifecycle]]
- [[State Recovery]]
- [[Worker]]
- [[Scaling]]
- [[Kafka + Docker Swarm infra]]

---

## 💡 Главное

Контейнеризация Faust требует особого внимания к трём вещам: graceful shutdown (grace period), персистентности RocksDB (volume) и правильному числу реплик относительно партиций. Это то, что отличает деплой Faust от обычного stateless-сервиса.
