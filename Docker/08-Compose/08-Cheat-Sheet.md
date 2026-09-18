\# 🧱 Docker Compose — Шпаргалка по всем компонентам

Связано: [[00 MOC-Docker]] · [[01 Docker-Compose]] · [[02-Compose-File-Structure]] · [[03-Services-Volumes-Networks-Top-Level]] · [[04-Image-Build-ContainerName]] · [[05-Ports-Expose-Networks-Service]] · [[06-Volumes-Environment-EnvFile-Service]] · [[07-DependsOn-Restart-Command]]

Краткий справочник для быстрого повторения — детали и разбор каждого пункта смотри в связанных заметках выше.

---

### `services`
Верхний уровень (отступ 0). С него начинается описание контейнеров. Обязательный раздел — здесь перечисляются все сервисы приложения.

```yaml
services:
  web:
    image: nginx
```

---

### `volumes` (верхний уровень)
Тоже отступ 0, сосед `services`. Реестр именованных томов — здесь только **объявляешь** имя, подключение происходит внутри сервиса.

```yaml
volumes:
  db_data:
```

---

### `networks` (верхний уровень)
Отступ 0, сосед `services`. Реестр пользовательских сетей — объявление имени, подключение — внутри сервиса.

```yaml
networks:
  backend:
```

---

### `image`
Внутри сервиса. Говорит "возьми готовый образ" — ничего не собирается, просто `docker pull` + запуск.

```yaml
services:
  cache:
    image: redis:7
```

---

### `build`
Внутри сервиса. Говорит "собери образ сам из моего Dockerfile". Можно комбинировать с `image`, чтобы присвоить собранному образу имя.

```yaml
services:
  api:
    build: ./api
    image: myapp/api:latest
```

---

### `container_name`
Внутри сервиса. Задаёт фиксированное имя контейнера (иначе Docker генерирует его сам). Ломает возможность `--scale` для этого сервиса.

```yaml
services:
  db:
    image: postgres
    container_name: my_db
```

---

### `ports`
Внутри сервиса. Пробрасывает порт **наружу**, на хост-машину. Формат `"хост:контейнер"`.

```yaml
services:
  web:
    image: nginx
    ports:
      - "8080:80"
```

---

### `expose`
Внутри сервиса. Только документирует порт для других контейнеров внутри той же сети Docker. Наружу ничего не открывает (и на практике почти не нужен — контейнеры и так видят друг друга).

```yaml
services:
  api:
    build: ./api
    expose:
      - "8000"
```

---

### `networks` (внутри сервиса)
К каким сетям подключён именно этот сервис — ссылка на имена из верхнего `networks:`. Нужен для изоляции (например, БД отдельно от публичного веб-сервиса).

```yaml
services:
  db:
    image: postgres
    networks:
      - backend
```

---

### `volumes` (внутри сервиса)
Монтирование данных: named volume (по имени), bind mount (путь на хосте, начинается с `.` или `/`), или anonymous volume (только путь в контейнере).

```yaml
services:
  db:
    image: postgres
    volumes:
      - db_data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql:ro
```

---

### `environment`
Переменные окружения прямо в yaml-файле. Видно всем, кто открыл файл — не для секретов.

```yaml
services:
  db:
    image: postgres
    environment:
      POSTGRES_DB: mydb
```

---

### `env_file`
Переменные окружения из отдельного файла (обычно `.env`, не в git). Для секретов — паролей, токенов.

```yaml
services:
  db:
    image: postgres
    env_file:
      - .env.db
```

---

### `depends_on`
Порядок **запуска** контейнеров (не готовности!). Для настоящего ожидания готовности — вместе с `healthcheck` + `condition: service_healthy`.

```yaml
services:
  web:
    build: ./web
    depends_on:
      - db
```

```yaml
# расширенная форма — ждёт реальной готовности через healthcheck
services:
  db:
    image: postgres:16
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 3s
      retries: 5

  web:
    build: ./web
    depends_on:
      db:
        condition: service_healthy   # ждать, пока healthcheck db не станет "healthy"
```

---

### `restart`
Политика перезапуска при падении/остановке: `no` / `always` / `on-failure` / `unless-stopped`.

```yaml
services:
  web:
    build: ./web
    restart: unless-stopped
```

---

### `command`
Полностью заменяет команду запуска из образа (`CMD` в Dockerfile) для этого сервиса.

```yaml
services:
  web:
    build: ./web
    command: gunicorn app:app --bind 0.0.0.0:8000
```

---

## 📌 Быстрая сводка

| Компонент           | Уровень       | Что делает                             |
| ------------------- | ------------- | -------------------------------------- |
| `services`          | 0             | список всех контейнеров                |
| `volumes` (верх)    | 0             | реестр именованных томов               |
| `networks` (верх)   | 0             | реестр пользовательских сетей          |
| `image`             | 1 (в сервисе) | готовый образ                          |
| `build`             | 1             | сборка из Dockerfile                   |
| `container_name`    | 1             | фиксированное имя контейнера           |
| `ports`             | 1             | проброс наружу на хост                 |
| `expose`            | 1             | пометка порта для соседних контейнеров |
| `networks` (сервис) | 1             | к каким сетям подключён                |
| `volumes` (сервис)  | 1             | монтирование данных                    |
| `environment`       | 1             | переменные окружения в открытую        |
| `env_file`          | 1             | переменные окружения из файла          |
| `depends_on`        | 1             | порядок запуска                        |
| `restart`           | 1             | политика перезапуска                   |
| `command`           | 1             | переопределение команды старта         |
