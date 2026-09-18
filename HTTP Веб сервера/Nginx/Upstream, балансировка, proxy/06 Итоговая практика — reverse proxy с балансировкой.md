# 06 Итоговая практика — reverse proxy с балансировкой

**Тема:** Upstream, балансировка, proxy  
**Раздел:** HTTP Веб серверы → Nginx → Upstream, балансировка, proxy  
**Теги:** #nginx #upstream #proxy #повторение #практика

---

## Что повторяем

Финальный топик темы, без новой теории — собираем production-приближенный reverse proxy, используя всё пройденное:

- [[01 Upstream-блок и балансировка]] — алгоритмы, weight, keepalive
- [[02 proxy_pass и заголовки]] — слеш в URI, стандартные заголовки, WebSocket
- [[03 Буферизация и таймауты proxy]] — buffering, connect/send/read timeout
- [[04 Health checks и отказоустойчивость]] — max_fails, fail_timeout, proxy_next_upstream, backup
- [[05 Nginx vs Traefik]] — для контекста, не для реализации

---

## Задача

Условный сценарий, имитирующий реальное тестовое задание: у тебя FastAPI-сервис, развёрнутый в 2 экземплярах (имитация Docker Swarm replicas), плюс отдельный медленный сервис для тяжёлых отчётов, и WebSocket-эндпоинт для чата.

**Требования:**

1. **Upstream `api_backend`** — два сервера, балансировка `least_conn` (запросы разной длительности), `keepalive 16` для переиспользования соединений
2. **Health check** — `max_fails=2 fail_timeout=10s` на каждом сервере, плюс `backup`-сервер с заглушкой "сервис временно недоступен"
3. **proxy_next_upstream** — пробовать следующий сервер при `error`, `timeout`, `http_502`, `http_503`, не более 2 попыток на запрос
4. **Заголовки** — вынести стандартный набор (`Host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`) в отдельный `include`-файл, подключать во всех `location`
5. **Тяжёлые отчёты** (`/api/reports/`) — отдельный `location` с увеличенным `proxy_read_timeout` (120s) и увеличенными буферами, без общего короткого таймаута остальных эндпоинтов
6. **WebSocket** (`/ws/`) — корректный upgrade, `proxy_read_timeout 3600s`, без буферизации
7. **Быстрый health-check сам по себе** (`/health`) — точное совпадение, не проксируется никуда, `access_log off`, отвечает напрямую от Nginx

---

## Подсказки по структуре (если нужно подсмотреть)

> [!hint]- Структура решения (разверни если застрял)
> ```nginx
> # /etc/nginx/snippets/proxy_params.conf
> proxy_set_header Host $host;
> proxy_set_header X-Real-IP $remote_addr;
> proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
> proxy_set_header X-Forwarded-Proto $scheme;
> proxy_http_version 1.1;
> ```
>
> ```nginx
> # /etc/nginx/nginx.conf (фрагмент)
> http {
>     upstream api_backend {
>         least_conn;
>         server 10.0.0.1:8000 max_fails=2 fail_timeout=10s;
>         server 10.0.0.2:8000 max_fails=2 fail_timeout=10s;
>         server 127.0.0.1:9999 backup;  # заглушка
>         keepalive 16;
>     }
>
>     server {
>         listen 80;
>
>         location = /health {
>             access_log off;
>             return 200 "ok\n";
>         }
>
>         location /api/reports/ {
>             proxy_pass http://api_backend;
>             include /etc/nginx/snippets/proxy_params.conf;
>
>             proxy_next_upstream error timeout http_502 http_503;
>             proxy_next_upstream_tries 2;
>
>             proxy_read_timeout 120s;
>             proxy_buffers 16 32k;
>             proxy_buffer_size 16k;
>         }
>
>         location /ws/ {
>             proxy_pass http://api_backend;
>             include /etc/nginx/snippets/proxy_params.conf;
>
>             proxy_set_header Upgrade $http_upgrade;
>             proxy_set_header Connection "upgrade";
>             proxy_read_timeout 3600s;
>             proxy_buffering off;
>         }
>
>         location /api/ {
>             proxy_pass http://api_backend;
>             include /etc/nginx/snippets/proxy_params.conf;
>
>             proxy_next_upstream error timeout http_502 http_503;
>             proxy_next_upstream_tries 2;
>
>             proxy_connect_timeout 3s;
>             proxy_read_timeout 30s;
>         }
>     }
> }
> ```

---

## Самопроверка — таблица прогноза

| Ситуация | Что должно произойти (твой прогноз) | Проверено? |
|---|---|---|
| Оба api-сервера живы, запрос на `/api/users` | | ⬜ |
| Один из api-серверов упал, ещё не превышен max_fails | | ⬜ |
| Оба api-сервера упали (превышен max_fails на обоих) | | ⬜ |
| Запрос на `/api/reports/big` занимает 90 секунд | | ⬜ |
| Запрос на `/api/reports/big` занимает 150 секунд | | ⬜ |
| Подключение к `/ws/chat` бездействует 10 минут | | ⬜ |
| 100 запросов подряд на `/health` от Docker healthcheck | | ⬜ |

> [!important] Ключевая проверка на понимание
> Сравни поведение `/api/` (общий таймаут 30s) и `/api/reports/` (увеличенный до 120s) — оба используют один и тот же `upstream api_backend`, но разную обработку таймаутов. Объясни себе вслух, почему это нормально и безопасно (подсказка: таймауты — директивы уровня `location`, не `upstream`, см. [[03 Буферизация и таймауты proxy]]).

---

## Практика — разворачиваем и проверяем

```bash
# Два "обычных" backend
python3 -c "
import http.server, time
class H(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        if '/reports/' in self.path:
            time.sleep(3)  # имитация долгого отчёта
        self.send_response(200)
        self.end_headers()
        self.wfile.write(f'response from 8001, path: {self.path}'.encode())
http.server.HTTPServer(('', 8001), H).serve_forever()
" &

python3 -c "
import http.server
class H(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.end_headers()
        self.wfile.write(f'response from 8002, path: {self.path}'.encode())
http.server.HTTPServer(('', 8002), H).serve_forever()
" &

# Backup-заглушка
python3 -c "
import http.server
class H(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(503)
        self.end_headers()
        self.wfile.write(b'service temporarily unavailable')
http.server.HTTPServer(('', 9999), H).serve_forever()
" &

sudo nginx -t && sudo nginx -s reload
```

```bash
# Прогнать сценарии из таблицы выше (адаптируй порты под localhost: 8001/8002)
curl http://localhost/health
curl http://localhost/api/users
curl http://localhost/api/reports/big

# Убить один backend (Ctrl+C соответствующий процесс) и повторить запросы —
# убедиться что трафик продолжает идти, просто на оставшийся сервер
```

---

## Чек-лист закрытия темы

- [ ] Понимаю все 5 алгоритмов балансировки и когда какой выбрать
- [ ] Знаю наизусть разницу слеша в `proxy_pass` (с примером)
- [ ] Могу перечислить минимум 4 заголовка, которые нужно прокидывать вручную, и зачем каждый
- [ ] Понимаю разницу `proxy_connect_timeout` / `proxy_send_timeout` / `proxy_read_timeout`
- [ ] Понимаю, что `proxy_read_timeout` — это пауза между порциями данных, не общий лимит запроса
- [ ] Знаю, что open-source Nginx не имеет активных health checks, только passive через `max_fails`
- [ ] Понимаю разницу `max_fails`/`fail_timeout` и `proxy_next_upstream`
- [ ] Могу аргументированно объяснить выбор Nginx vs Traefik для конкретного сценария
- [ ] Собрал и протестировал итоговый конфиг из этого топика самостоятельно

---

> [!question]- Финальные вопросы для собеса (вперемешку по всей теме)
>
> **Q: У тебя upstream с least_conn и keepalive 16. Зачем нужны оба, и не противоречат ли они друг другу?**
> A: Не противоречат — это разные механизмы. `least_conn` решает, **какой** сервер выбрать для нового запроса (балансировка). `keepalive` решает, **как** именно физически переиспользовать TCP-соединение к уже выбранному серверу, чтобы не делать handshake заново. Они работают на разных уровнях абстракции одновременно.
>
> ---
>
> **Q: В конфиге `/api/reports/` имеет proxy_read_timeout 120s, а `/api/` — 30s, хотя оба проксируют на один и тот же upstream. Это нормально?**
> A: Да, это нормально и осознанно. Таймауты — директивы уровня location, не upstream, поэтому каждый location может настраивать их независимо под характер своих запросов, даже если они идут на одну и ту же группу бэкендов.
>
> ---
>
> **Q: Что произойдёт, если оба основных сервера в api_backend станут недоступны одновременно?**
> A: Сработает `backup`-сервер — он включается в ротацию только когда все небэкап-серверы исключены из пула (согласно `max_fails`/`fail_timeout`). В нашем случае backup отдаёт 503 с понятным сообщением вместо голой ошибки соединения.
>
> ---
>
> **Q: Почему health-check эндпоинт `/health` не проксируется на backend, а отвечает прямо от Nginx?**
> A: Это снижает нагрузку на backend от частых проверок (Docker/Kubernetes опрашивают health-check каждые несколько секунд) и проверяет именно доступность самого Nginx-слоя, а не состояние backend-приложения — для проверки доступности конкретно backend обычно используют отдельный, более содержательный эндпоинт.
>
> ---
>
> **Q: Почему для WebSocket location отключена буферизация (`proxy_buffering off`), а для остальных — нет?**
> A: WebSocket — это долгоживущее, потенциально стриминговое соединение, где важна немедленная доставка данных в обе стороны, а не накопление в буфере. Буферизация имеет смысл для обычных HTTP-ответов, где backend отдаёт данные быстрее, чем клиент готов их читать — для WS эта логика не применима так же напрямую.

---

## Связанные темы

- [[00 Upstream, балансировка, proxy — Индекс]] — оглавление темы, тема закрыта полностью
- [[01 Upstream-блок и балансировка]]
- [[02 proxy_pass и заголовки]]
- [[03 Буферизация и таймауты proxy]]
- [[04 Health checks и отказоустойчивость]]
- [[05 Nginx vs Traefik]]
