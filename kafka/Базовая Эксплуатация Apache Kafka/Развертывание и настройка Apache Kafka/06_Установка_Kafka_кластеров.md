# 06 Установка и настройка Kafka кластеров

**Курс:** Базовая эксплуатация Apache Kafka
**Модуль:** Развертывание и настройка кластера Kafka

---

## Кластер Kafka

Kafka работает на уровне **кластера** — группы серверов-брокеров, которые вместе хранят, обрабатывают и передают данные.

**Преимущества кластера:**
- **Отказоустойчивость** — если один брокер упал, остальные продолжают работать
- **Масштабируемость** — можно добавлять новые брокеры под нагрузку

---

## ZooKeeper vs KRaft

|                    | ZooKeeper                          | KRaft                                          |
| ------------------ | ---------------------------------- | ---------------------------------------------- |
| **Суть**           | Внешний сервис управляет брокерами | Kafka управляет собой сама                     |
| **Зависимости**    | Требует отдельный ZooKeeper        | Ничего лишнего                                 |
| **Восстановление** | Медленнее                          | Быстрее                                        |
| **Статус**         | Устаревает, но ещё распространён   | Современный стандарт                           |
| **Совместимость**  | Kafka Connect, Flink, Hadoop       | Может быть нестабилен в некоторых инструментах |

> **KRaft** использует Raft-протокол: изменения считаются успешными, когда большинство узлов их подтвердили (кворум).

---

## Установка через Docker

**Требования:**
- Docker + Docker Compose
- Минимум 8 ГБ RAM выделено для Docker
- Доступ в интернет

---

### Вариант 1: ZooKeeper

> ⚠️ **Версии в курсе** (`cp-kafka:7.0.1`, `cp-zookeeper:7.0.1`) рабочие для учёбы, но устарели. Актуальная версия Confluent Platform — **8.2** (Kafka 4.2). Для практики курса используй версии из материала.

```yaml
version: '3'
services:
  zookeeper:
    image: confluentinc/cp-zookeeper:7.0.1
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000
    ports:
      - "2181:2181"

  kafka:
    image: confluentinc/cp-kafka:7.0.1
    depends_on:
      - zookeeper
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
    ports:
      - "9092:9092"
```

**Ключевые переменные:**

| Переменная | Описание |
|---|---|
| `ZOOKEEPER_CLIENT_PORT` | Порт для подключений (стандарт: 2181) |
| `ZOOKEEPER_TICK_TIME` | Базовый интервал (мс) для тайм-аутов и сессий |
| `KAFKA_BROKER_ID` | Уникальный ID брокера в кластере |
| `KAFKA_ZOOKEEPER_CONNECT` | Адрес ZooKeeper для подключения брокера |
| `KAFKA_ADVERTISED_LISTENERS` | Адрес, который брокер сообщает клиентам |
| `KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR` | Кол-во реплик топика смещений (1 = без резерва) |

**Запуск:**
```bash
docker-compose up -d   # запустить
docker ps              # проверить статус
```

Ожидаемый результат — два работающих контейнера: ZooKeeper (порт 2181) и Kafka (порт 9092).

```bash
# подключиться к контейнеру Kafka
docker exec -it <container_id> /bin/sh
```

---

### Вариант 2: KRaft

> ⚠️ **Устаревшие моменты в конфиге курса:**
> - `KAFKA_ENABLE_KRAFT=yes` — переменная **удалена** в новых версиях bitnami. Вместо неё KRaft включается автоматически через `KAFKA_CFG_PROCESS_ROLES`
> - `ALLOW_PLAINTEXT_LISTENER` — также **удалена**
> - Образ `bitnamilegacy/kafka` — перемещён в deprecated-репозиторий с августа 2025, обновлений не получает
>
> Конфиг из курса (`bitnamilegacy/kafka:3.4`) **работает для учёбы**, но для реальных проектов используй актуальный `bitnami/kafka` с обновлённым синтаксисом.

```yaml
version: "3.9"
services:
  kafka-0:
    image: bitnamilegacy/kafka:3.4
    ports:
      - "9094:9094"
    environment:
      - KAFKA_ENABLE_KRAFT=yes           # устарело, но работает в 3.4
      - ALLOW_PLAINTEXT_LISTENER=yes     # устарело, но работает в 3.4
      - KAFKA_CFG_NODE_ID=0
      - KAFKA_CFG_PROCESS_ROLES=broker,controller
      - KAFKA_CFG_CONTROLLER_LISTENER_NAMES=CONTROLLER
      - KAFKA_CFG_CONTROLLER_QUORUM_VOTERS=0@kafka-0:9093
      - KAFKA_KRAFT_CLUSTER_ID=abcdefghijklmnopqrstuv
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093,EXTERNAL://:9094
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://kafka-0:9092,EXTERNAL://127.0.0.1:9094
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=CONTROLLER:PLAINTEXT,EXTERNAL:PLAINTEXT,PLAINTEXT:PLAINTEXT
    volumes:
      - kafka_0_data:/bitnami/kafka

volumes:
  kafka_0_data:
```

**Ключевые переменные:**

| Переменная | Описание |
|---|---|
| `KAFKA_CFG_PROCESS_ROLES` | Роли узла: `broker`, `controller` или обе |
| `KAFKA_CFG_CONTROLLER_QUORUM_VOTERS` | Список контроллеров кластера (id@host:port) |
| `KAFKA_KRAFT_CLUSTER_ID` | Уникальный ID кластера, одинаковый для всех узлов |
| `KAFKA_CFG_LISTENERS` | Порты для внутренних и внешних соединений |
| `KAFKA_CFG_ADVERTISED_LISTENERS` | Адреса, которые брокер «рекламирует» клиентам |
| `KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP` | Протокол безопасности для каждого listener'а |

**Слушатели в конфиге:**
```
PLAINTEXT://:9092   → внутренние коммуникации Docker
CONTROLLER://:9093  → связь между контроллерами
EXTERNAL://:9094    → внешние подключения с хост-машины
```

**UI для управления Kafka** (добавить в docker-compose):
```yaml
  ui:
    image: provectuslabs/kafka-ui:v0.7.0
    ports:
      - "8080:8080"
    environment:
      - KAFKA_CLUSTERS_0_BOOTSTRAP_SERVERS=kafka-0:9092
      - KAFKA_CLUSTERS_0_NAME=kraft
```

После запуска UI доступен на `http://localhost:8080`

---

## Связанные темы

- [[05_Сравнение_брокеров]]
- [[07 Практическая работа]]
