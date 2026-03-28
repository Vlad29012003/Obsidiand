
## 🔹 Проверка: установлен ли PostgreSQL

```
psql --version
```


# ✅ Ubuntu / Debian

## Шаг 1. Обновить пакеты

```pythom
sudo apt update
```

## Шаг 2. Установить PostgreSQL

```bash
sudo apt install postgresql postgresql-contrib
```

## Шаг 3. Проверить сервис

```bash
sudo systemctl status postgresql
```
Если не запущен:

```bash
sudo systemctl start postgresql
sudo systemctl enable postgresql
```


# 🔐 Создание пароля пользователю postgres

По умолчанию в Linux пользователь `postgres` существует без пароля.

Переключаемся:

```bash
sudo -i -u postgres
```

Заходим в psql:

```
psql
```

Задаём пароль:

```sql
ALTER USER postgres WITH PASSWORD 'mypassword';

```

Выход:

```sql
\q
exit
```

# 🔌 Проверка подключения

```bash
psql -U postgres -h localhost
```
Если подключился — всё готово ✅

# 📦 Полезные команды

```sql
-- список баз
\l

-- список пользователей
\du

-- подключение к базе
\c postgres

-- выход
\q
```

# ⚠️ Частые проблемы

### psql не найден

```bash
sudo apt install postgresql-client
```

### Сервис не запущен

```bash
sudo systemctl start postgresql
```