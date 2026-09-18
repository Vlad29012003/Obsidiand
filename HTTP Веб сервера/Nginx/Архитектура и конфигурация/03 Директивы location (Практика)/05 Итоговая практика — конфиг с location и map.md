# 05 Итоговая практика — конфиг с location и map

**Тема:** Директивы location  
**Раздел:** HTTP Веб серверы → Nginx → Директивы location  
**Теги:** #nginx #location #map #повторение #практика

---

## Что повторяем

Этот топик без новой теории — собираем всё пройденное в теме в один рабочий конфиг:

- [[01 Типы совпадений location]] — `=`, префикс, `^~`, `~`, `~*`
- [[02 Порядок обработки и приоритеты location]] — алгоритм выбора
- [[03 Named locations]] — `@fallback`, internal redirect
- [[04 Переменные и map]] — `map`, встроенные переменные

---

## Задача

Собрать конфиг для условного сервиса со следующими требованиями — это сборная имитация реального тестового задания:

1. **Health-check** на `/health` — точное совпадение, отвечает мгновенно `200 ok`, без логирования (чтобы не засорять access_log постоянными проверками от Docker/k8s)
2. **Статика** на `/static/` и `/media/` — раздаётся с диска, с длинным кэшированием, гарантированно не попадает на проксирование даже если позже добавят неосторожный regex
3. **API** на `/api/` — проксируется на backend, с выбором upstream-пула через `map` на основе заголовка `X-Api-Version` (v1 по умолчанию, v2 — если заголовок `v2`)
4. **Картинки по regex** — любой путь, заканчивающийся на `.jpg/.jpeg/.png/.gif` (без учёта регистра), получает заголовки кэширования — но только если не попал в `/static/` или `/media/` выше (естественно вытекает из приоритета `^~`)
5. **SPA fallback** — всё остальное (`/`) пытается найти файл на диске, а если не находит — отдаёт на `@spa_fallback`, который возвращает `index.html`
6. **Мобильный трафик** — через `map` по `User-Agent` определять `$is_mobile`, добавлять заголовок `X-Is-Mobile` ко всем ответам

---

## Подсказки по структуре (если нужно подсмотреть)

> [!hint]- Структура решения (разверни если застрял)
> ```nginx
> http {
>     map $http_user_agent $is_mobile {
>         default     0;
>         ~*android   1;
>         ~*iphone    1;
>         ~*ipad      1;
>     }
>
>     map $http_x_api_version $backend_pool {
>         default   "backend_v1";
>         "v2"      "backend_v2";
>     }
>
>     upstream backend_v1 { server 10.0.0.1:8000; }
>     upstream backend_v2 { server 10.0.0.2:8000; }
>
>     server {
>         listen 80;
>         root /var/www/html;
>
>         add_header X-Is-Mobile $is_mobile always;
>
>         location = /health {
>             access_log off;
>             return 200 "ok\n";
>         }
>
>         location ^~ /static/ {
>             expires 30d;
>             add_header Cache-Control "public, immutable";
>         }
>
>         location ^~ /media/ {
>             expires 30d;
>         }
>
>         location /api/ {
>             proxy_pass http://$backend_pool;
>         }
>
>         location ~* \.(jpg|jpeg|png|gif)$ {
>             expires 30d;
>             add_header Cache-Control "public, immutable";
>         }
>
>         location / {
>             try_files $uri $uri/ @spa_fallback;
>         }
>
>         location @spa_fallback {
>             rewrite ^ /index.html break;
>         }
>     }
> }
> ```

---

## Самопроверка — таблица прогноза

Перед тем как тестировать через `curl`, заполни прогноз самостоятельно, потом сверь с реальным поведением.

| Запрос | Какой location сработает? (твой прогноз) | Проверено? |
|---|---|---|
| `GET /health` | | ⬜ |
| `GET /static/app.css` | | ⬜ |
| `GET /static/photo.jpg` | | ⬜ |
| `GET /media/avatar.png` | | ⬜ |
| `GET /photo.JPG` (не в /static/ и не в /media/) | | ⬜ |
| `GET /api/users` с заголовком `X-Api-Version: v2` | | ⬜ |
| `GET /api/users` без заголовка | | ⬜ |
| `GET /some/spa/route` (файла нет на диске) | | ⬜ |
| Любой запрос с `User-Agent: ... iPhone ...` | | ⬜ |

> [!important] Ключевая проверка на понимание
> Обрати внимание на `/static/photo.jpg` — формально подходят сразу два location: `^~ /static/` (префикс) и `~* \.(jpg...)$` (regex). Какой победит и почему? Это прямое применение алгоритма из [[02 Порядок обработки и приоритеты location]] — если правильно объяснишь без подглядывания, тема усвоена.

---

## Практика — разворачиваем и проверяем

```bash
# Создать тестовую структуру файлов
sudo mkdir -p /var/www/html/static /var/www/html/media
echo "body{}" | sudo tee /var/www/html/static/app.css
echo "fake jpg" | sudo tee /var/www/html/static/photo.jpg
echo "<html>SPA root</html>" | sudo tee /var/www/html/index.html

# Применить конфиг
sudo nginx -t && sudo nginx -s reload
```

```bash
# Прогнать все запросы из таблицы выше
curl -i http://localhost/health
curl -i http://localhost/static/app.css
curl -i http://localhost/static/photo.jpg
curl -i http://localhost/media/avatar.png
curl -i http://localhost/photo.JPG
curl -i http://localhost/api/users -H "X-Api-Version: v2"
curl -i http://localhost/api/users
curl -i http://localhost/some/spa/route
curl -i http://localhost/ -A "Mozilla/5.0 (iPhone; CPU iPhone OS 17_0)"
```

Заполни колонку "Проверено?" в таблице выше реальными результатами.

---

## Чек-лист закрытия темы

- [ ] Понимаю разницу между `=`, обычным префиксом, `^~`, `~`, `~*`
- [ ] Могу объяснить алгоритм выбора location по шагам, не подглядывая в конспект
- [ ] Понимаю почему regex побеждает длинный префикс без `^~`
- [ ] Знаю минимум 2 практических сценария для named locations
- [ ] Понимаю разницу `$uri` vs `$request_uri`
- [ ] Могу написать `map` для условной маршрутизации без подсказок
- [ ] Понимаю, почему `map` предпочтительнее `if` в большинстве случаев
- [ ] Собрал и протестировал итоговый конфиг из этого топика самостоятельно

---

> [!question]- Финальные вопросы для собеса (вперемешку по всей теме)
>
> **Q: У тебя есть `location ^~ /static/` и `location ~* \.jpg$`. Запрос `/static/photo.jpg` — что сработает?**
> A: Сработает `^~ /static/`. Алгоритм: сначала находится самый длинный подходящий префикс — это `/static/`. Поскольку у него модификатор `^~`, regex-проверка (`~* \.jpg$`) полностью пропускается, даже несмотря на то, что формально она тоже совпала бы.
>
> ---
>
> **Q: Зачем в этом задании нужен `access_log off` именно для `/health`?**
> A: Health-check эндпоинты опрашиваются очень часто (Docker healthcheck, Kubernetes liveness probe — раз в несколько секунд), и без отключения логирования access_log быстро заполняется бесполезными записями, затрудняя поиск реальных проблем в логах.
>
> ---
>
> **Q: Почему для SPA-фолбэка используется named location, а не просто `try_files $uri $uri/ /index.html;` напрямую?**
> A: Оба варианта рабочие для простого случая "отдать index.html". Named location полезен, когда fallback-логика сложнее простой отдачи файла — например, если нужен `rewrite` с дополнительной обработкой, логирование именно fallback-случая отдельно, или потенциальный переход на `proxy_pass` в будущем без изменения структуры основного location.
>
> ---
>
> **Q: Почему `map` для `$backend_pool` объявлен в http, а upstream-блоки тоже в http — это совпадение?**
> A: Не совпадение — обе сущности логически "общие ресурсы", которые могут использоваться в нескольких server-блоках, поэтому архитектурно они оба живут на уровне `http`, выше отдельных виртуальных хостов. Та же причина, по которой `upstream` не может быть объявлен внутри `server`.
>
> ---
>
> **Q: Как одной директивой добавить заголовок ко всем ответам сервера, включая ошибки?**
> A: `add_header X-Is-Mobile $is_mobile always;` — флаг `always` обязателен, если нужно чтобы заголовок добавлялся даже к ответам с кодами ошибок (4xx/5xx), иначе по умолчанию `add_header` применяется только к "успешным" кодам ответа.

---

## Связанные темы

- [[00 Директивы location — Индекс]] — оглавление темы, тема закрыта полностью
- [[01 Типы совпадений location]]
- [[02 Порядок обработки и приоритеты location]]
- [[03 Named locations]]
- [[04 Переменные и map]]
