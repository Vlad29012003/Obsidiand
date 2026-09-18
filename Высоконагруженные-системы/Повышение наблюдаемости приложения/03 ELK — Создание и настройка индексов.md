---
title: "ELK — Создание и настройка индексов c помощью Elasticsearch"
tags: [highload, elk, elasticsearch, logstash, kibana, devops, logging]
date: 2026-05-27
status: in-progress
topic: Высоконагруженные системы
---

# ELK — Создание и настройка индексов c помощью Elasticsearch

> [!INFO] Контекст
> Урок из курса по высоконагруженным системам. Продолжение темы наблюдаемости (observability) — после метрик переходим к логированию.

## Зачем нужен ELK

В большой инфраструктуре могут быть тысячи серверов. Подключаться к каждому и изучать логи вручную — слишком долго. Стек ELK ускоряет этот процесс и помогает быстрее найти проблему.

**Типичный сценарий:** онлайн-магазин в сезон распродаж → рост нагрузки → отказы и ошибки → нужно быстро найти «больной» компонент → помогают логи.

---

## Что такое ELK

> [!NOTE] Определение
> **ELK** — аббревиатура от **E**lasticsearch, **L**ogstash, **K**ibana. Вместе с Beats образуют «стек Elastic» — набор инструментов для извлечения, поиска, анализа и визуализации данных.

### Архитектура стека

```
Сервисы
   ↓↓↓↓↓
Filebeat  →  Logstash  →  Elasticsearch  ↔  Kibana
 (1)агрег.   (2)измен.    (3)хранение        (4)визуал.
```

| Инструмент        | Роль                                    | Тип                |
| ----------------- | --------------------------------------- | ------------------ |
| **Filebeat**      | Агрегация данных, слежение за логами    | Агент на серверах  |
| **Logstash**      | Изменение и сохранение данных, конвейер | Серверный pipeline |
| **Elasticsearch** | Хранение, поиск, анализ                 | NoSQL БД           |
| **Kibana**        | Визуализация и управление               | Web UI             |

> [!WARNING] Антипаттерны использования ELK
> - ❌ Не используй ELK как основную базу данных — слишком дорого («забивать гвозди микроскопом»)
> - ❌ Не храни бинарные данные — стек не предназначен для файлового хранилища

---

## Инструменты стека

### Filebeat
Агент на серверах, который отправляет оперативные данные (специализируется на логах). Входит в семью утилит [[Beats]]. Может подключаться к Kubernetes, Jenkins, Redis и др.

### Logstash
Серверный конвейер обработки данных. Собирает данные из разных источников (чаще всего через Beats) и отправляет в Elasticsearch.

### Elasticsearch
Документоориентированная распределённая **NoSQL** БД, основана на поисковом движке [[Lucene]]. Предоставляет RESTful API. Хранит данные в виде документов JSON.

> [!TIP] OpenSearch — альтернатива
> В 2021 году Amazon сделала форк — [OpenSearch](https://opensearch.org/) с лицензией **Apache 2.0** (у оригинала лицензия Elastic). Популярен в России. Функционально почти идентичен Elasticsearch.

### Kibana
Инструмент визуализации документов Elasticsearch. Предоставляет интерактивные диаграммы, геопространственные данные, временные графики.

---

## Как работает Elasticsearch

### Сравнение с реляционными БД

| Elasticsearch | PostgreSQL  | MongoDB       |
| ------------- | ----------- | ------------- |
| Индекс        | База данных | База данных   |
| Маппинг/тип   | Таблица     | Коллекция     |
| Поле          | Колонка     | Поле          |
| Объект (JSON) | JSONB       | Объект (BSON) |

### Структура документа

```json
{
  "_index": "index-2024.06.06",
  "_type": "_doc",
  "_id": "yvNZcWwBygdfsdsdss",
  "_version": 1,
  "_score": null,
  "_source": {
    "user_uuids": [
      "dae7f01c-4c98-db35-a643-bfbb8fcf40f0",
      "db6e3718-cf2f-4ae0-8681-529cb75be9a6"
    ]
  }
}
```

> [!INFO] Индекс
> **Индекс** — сердце стека Elastic. Реализован через библиотеку Lucene. Представляет собой оптимизированную коллекцию документов (набор полей = пары ключ-значение).

### Типы полей

| Тип            | Описание                                | Когда использовать         |
| -------------- | --------------------------------------- | -------------------------- |
| **Текстовое**  | «полный текст» или «по ключевым словам» | Аналитика / точный поиск   |
| **Числовое**   | integer, long, float, double            | Точное число или диапазон  |
| **Дата**       | С поддержкой диапазонов и арифметики    | Временны́е запросы         |
| **Геопозиция** | Точки, фигуры, границы                  | Геопространственные данные |

---

## Шардирование

Индекс можно шардировать — разбивать на несколько частей (шардов).

```yaml
index.number_of_shards: 1  # по умолчанию
```

- Максимум **1024 сегмента** на индекс
- Каждый шард хранит до **2³² записей**

> [!TIP] Рекомендуемый размер шарда: 10–50 ГБ
> - Большие сегменты → затрудняют восстановление после сбоя
> - Много мелких сегментов → проблемы с производительностью и OOM

Посмотреть текущий размер шардов:
```
GET _cat/shards?v=true&h=index,prirep,shard,store&s=prirep,store&bytes=gb
```

---

## Рекомендации по работе с индексами

1. **Удаляй индексы, а не документы** — удалённый документ физически остаётся до слияния сегментов. Удаление индекса сразу освобождает ресурсы.
2. **Распределяй шарды по нодам** — не допускай скопления на одной ноде.
3. **Явно настраивай маппинг** — используй статическое сопоставление вместо динамического, чтобы избежать лишних полей.
4. **Используй ILM** — политику управления жизненным циклом индекса.

---

## ILM — Index Lifecycle Management

Политика, которая автоматизирует управление индексами: удаление, объединение и другие операции.

### 4 этапа жизненного цикла индекса

```
Создание → Ролловер → Хранение → Удаление
```

| Этап         | Описание                                                                                                                      |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| **Создание** | Установка начальных параметров: количество сегментов, реплики, маппинг. Обычно через шаблон.                                  |
| **Ролловер** | Когда индекс достигает max размера — ILM создаёт новый. Условия: `max_primary_shard_size`, `max_age`, `max_docs`, `max_size`. |
| **Хранение** | Определение срока хранения. По истечении — пометить на удаление или перенести на дешёвый уровень (HDD вместо SSD).            |
| **Удаление** | Автоматическое удаление по истёкшему сроку или другим критериям. Помогает соблюдать законы о хранении персональных данных.    |

---

## Рекомендации по работе с данными

- **Анализаторы и токенизаторы** — выбирай под язык и требования: учитывай стоп-слова, нормализацию регистра, n-граммы.
- **Интервал обновления** — по умолчанию Elasticsearch обновляется каждую секунду. При массовой загрузке — временно отключи обновление, потом включи снова.

---

## Практика: разворачиваем ELK через Docker Compose

### Целевая архитектура

```
nginx  ↔  Filebeat  →  Logstash  →  Elasticsearch  ↔  Kibana
```

### Шаг 1: docker-compose.yaml

```yaml
version: "3"

services:
  elasticsearch:
    image: elasticsearch:8.14.3
    volumes:
      - ./conf/elasticsearch/conf.yml:/usr/share/elasticsearch/config/elasticsearch.yml:ro
      - ./elasticsearch/data:/usr/share/elasticsearch/data
    environment:
      ES_JAVA_OPTS: "-Xmx1G"
      ELASTIC_USERNAME: "elastic"
      ELASTIC_PASSWORD: "sampleELK"
      discovery.type: single-node
    networks:
      - elknet
    ports:
      - "9200:9200"
      - "9300:9300"

  logstash:
    image: logstash:8.14.3
    volumes:
      - ./conf/logstash/conf.yml:/usr/share/logstash/config/logstash.yml:ro
      - ./conf/logstash/pipelines.yml:/usr/share/logstash/config/pipelines.yml:ro
      - ./conf/logstash/pipelines:/usr/share/logstash/config/pipelines:ro
    environment:
      LS_JAVA_OPTS: "-Xmx512m -Xms512m"
    ports:
      - "5044:5044"
      - "5010:5000"
      - "9600:9600"
    networks:
      - elknet
    depends_on:
      - elasticsearch

  kibana:
    image: kibana:8.14.3
    depends_on:
      - elasticsearch
    volumes:
      - ./conf/kibana/conf.yml:/usr/share/kibana/config/kibana.yml:ro
    networks:
      - elknet
    ports:
      - "5601:5601"

  nginx:
    image: nginx:latest
    volumes:
      - ./conf/nginx/nginx.conf:/etc/nginx/nginx.conf
      - ./var/log/nginx:/var/log/nginx
    networks:
      - elknet
    ports:
      - 80:80

  beats:
    image: elastic/filebeat:8.14.3
    volumes:
      - ./conf/filebeat/conf.yml:/usr/share/filebeat/filebeat.yml:ro
      - ./var/log/nginx:/var/log/nginx
    networks:
      - elknet
    depends_on:
      - nginx
      - elasticsearch

networks:
  elknet:
    driver: bridge
```

### Шаг 2: Конфиги сервисов

**conf/elasticsearch/conf.yml:**
```yaml
cluster.name: "sample-elk"
network.host: 0.0.0.0
xpack.security.enabled: false   # отключить аутентификацию
xpack.license.self_generated.type: basic
```

**conf/kibana/conf.yml:**
```yaml
server.name: kibana
server.host: 0.0.0.0
server.publicBaseUrl: "http://localhost:5601"
monitoring.ui.container.elasticsearch.enabled: true
elasticsearch.hosts: ["http://elasticsearch:9200"]
```

**conf/logstash/conf.yml:**
```yaml
http.host: "0.0.0.0"
```

**conf/logstash/pipelines.yml:**
```yaml
- pipeline.id: nginx_logs
  pipeline.workers: 1
  pipeline.batch.size: 1
  path.config: "/usr/share/logstash/config/pipelines/nginx.conf"
```

**conf/logstash/pipelines/nginx.conf:**
```
input {
  beats {
    port => 5044
  }
}

filter {
  json {
    source => "message"
  }
  mutate {
    add_field => { "sample" => "Hello world, from %{host}" }
  }
}

output {
  stdout { codec => json }
  elasticsearch {
    hosts => ["http://elasticsearch:9200"]
    index => "%{[@metadata][beat]}-%{+YYYY.MM.dd}"
  }
}
```

**conf/filebeat/conf.yml:**
```yaml
filebeat.inputs:
  - type: log
    enabled: true
    paths:
      - /var/log/nginx/*.json
    json.keys_under_root: true
    json.overwrite_keys: false
    json.add_error_key: true

output.logstash:
  enabled: true
  hosts: ["logstash:5044"]

setup.kibana:
  host: "http://kibana:5601"
```

**conf/nginx/nginx.conf** — ключевая часть (формат логов):
```nginx
log_format json '{"@timestamp":"$time_iso8601",'
       '"host":"$server_addr",'
       '"ipaddr":"$remote_addr",'
       '"login_user":"$remote_user",'
       '"size":$body_bytes_sent,'
       '"responsetime":$request_time,'
       '"upstreamtime":"$upstream_response_time",'
       '"upstreamhost":"$upstream_addr",'
       '"http_host":"$host",'
       '"url":"$uri",'
       '"domain":"$host",'
       '"xff":"$http_x_forwarded_for",'
       '"referer":"$http_referer",'
       '"status":"$status"}';

access_log /var/log/nginx/access.json json;
```

### Шаг 3: Запуск

```bash
# Поднять базовые сервисы
docker-compose up elasticsearch -d
docker-compose up nginx -d
docker-compose up kibana -d

# Подождать 1-3 минуты, проверить:
# Elasticsearch: http://localhost:9200/
# Kibana:        http://localhost:5601/app/home#/

# Поднять pipeline
docker-compose up logstash -d
docker-compose up beats -d

# Проверить статус
docker ps -a
# При проблемах: docker logs -f <id_контейнера>
# Сбросить всё: docker-compose down
```

### Шаг 4: Настройка шаблона индекса в Kibana

Открыть: `http://localhost:5601/app/management/data/index_management/indices`

1. Перейти в **Index Templates** → **Create template**
2. **Logistics:**
   - Name: `nginx_logs`
   - Index patterns: `filebeat-*`
   - Create data stream: **OFF**
   - Allow auto create: **True**
3. **Component templates, Index settings** — оставить по умолчанию, жать Next
4. **Mappings → Advanced options:**
   - Enable dynamic mapping: **OFF**
5. **Mappings → Mapped fields** — добавить поля из лога nginx:

| Поле | Тип |
|---|---|
| `ipaddr` | IP |
| `sample` | Text |
| `domain` | Text |
| `url` | Text |
| `@timestamp` | Date |
| `status` | Integer |

6. Нажать **Next → Create template**

### Шаг 5: Создать Data View в Kibana

После появления индекса (`http://localhost:5601/app/management/data/index_management/indices`):

1. Нажать **Discover index** на индексе `filebeat-YYYY.MM.DD`
2. Выбрать **Create data view**
3. Заполнить:
   - Name: `nginx_logs`
   - Index pattern: `filebeat-*`
   - Timestamp field: `@timestamp`
4. Нажать **Create**

После этого в **Discover** будут доступны логи с поиском по полям: `ipaddr`, `status`, `url`, `domain`, `sample`.

### Шаг 6: Создать дашборд

Analytics → **Dashboards** → **Create a dashboard** → **Create visualization**

---

## Итоги

- [ ] **ELK** = Filebeat + Logstash + Elasticsearch + Kibana
- [ ] **Elasticsearch** — NoSQL БД на базе Lucene, хранит JSON-документы
- [ ] **Индекс** = оптимизированная коллекция документов с типизированными полями
- [ ] **4 типа полей:** текстовое, числовое, дата, геопозиция
- [ ] **Шардирование** — рекомендуется 10–50 ГБ на шард
- [ ] **ILM** — автоматизация жизненного цикла: создание → ролловер → хранение → удаление
- [ ] Практика: Docker Compose с nginx → Filebeat → Logstash → Elasticsearch → Kibana

---

## Полезные ссылки

- [Настройка Logstash (Хабр)](https://habr.com/ru/articles/165059/)
- [Пример дашборда Kibana (Хабр)](https://habr.com/ru/companies/citymobil/articles/521802/)
- [Конфиги ELK на GitHub](https://github.com/db-exp/elka)
- [Hot-Warm-Cold архитектура с ILM (Elastic Blog)](https://www.elastic.co/blog/implementing-hot-warm-cold-in-elasticsearch-with-index-lifecycle-management)
- [Обзор OpenSearch (Yandex Cloud)](https://yandex.cloud/ru/blog/posts/2023/04/managed-opensearch-overview)
- [Установка OpenSearch (Хабр)](https://habr.com/ru/articles/662527/)
- [Географические типы данных Elasticsearch](https://programmersought.com/article/92224903019/)

---

## Связанные заметки

- [[Метрики и мониторинг]] — предыдущий урок (Prometheus, Grafana)
- [[Наблюдаемость (Observability)]]
- [[Трейсинг]] — следующий урок
- [[NoSQL базы данных]]
- [[Docker Compose]]
