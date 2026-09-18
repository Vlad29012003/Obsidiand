Теги: #fastapi #security #pitfall #lvl/advanced

# 1. Главная идея

> **Большинство проблем в безопасности FastAPI возникают не из-за “отсутствия JWT”, а из-за мелких архитектурных ошибок: слишком широкий CORS, слабые секреты, отсутствие ограничений, утечка данных в логах и неполные проверки пользователя.**


Часто приложение выглядит “защищённым”, потому что:

- есть токены
- есть `get_current_user()`
- есть `Depends(...)`

Но в production реальная проблема часто в другом:

- неверные настройки
- утечки в логах
- плохой auth flow
- отсутствие defensive layers

👉 **Advanced insight:**  
Безопасность — это не один механизм, а **цепочка слабых мест**.  
Если одно звено слабое — ломается вся схема.


# 2. Слишком широкий CORS

## Что это

Плохой паттерн:

```python
allow_origins=["*"]
```

или ещё хуже:

- разрешены все origins
- разрешены credentials
- политика слишком “широкая на всякий случай”

### Почему это опасно

CORS — это контроль того, **какие браузерные origin’ы могут обращаться к API**.

Если политика слишком широкая:

- сторонние сайты могут делать запросы к API из браузера пользователя
- при cookie/session auth это особенно опасно
- можно случайно открыть поверхность для CSRF-подобных сценариев

👉 **Критично:**  
`allow_origins=["*"]` для публичного API без credentials — иногда допустимо.  
Но для auth-сценариев (особенно cookie-based) — часто **плохая идея**.


# 3. Логирование секретов

## Что это

Очень частая ошибка:

- логировать `Authorization` header
- логировать JWT целиком
- логировать API keys
- логировать refresh tokens
- логировать пароли / login payload
- логировать connection strings с паролями

### Почему это опасно

Логи часто попадают в:

- stdout
- Docker logs
- ELK / Loki / Grafana
- Sentry / APM / external observability systems


# 3. Логирование секретов

## Что это

Очень частая ошибка:

- логировать `Authorization` header
- логировать JWT целиком
- логировать API keys
- логировать refresh tokens
- логировать пароли / login payload
- логировать connection strings с паролями

### Почему это опасно

Логи часто попадают в:

- stdout
- Docker logs
- ELK / Loki / Grafana
- Sentry / APM / external observability systems

И тогда секреты:

- живут долго
- копируются в несколько систем
- доступны большему числу людей, чем production DB

👉 **Advanced insight:**  
Иногда **логи опаснее базы**, потому что у них шире доступ и длиннее retention.


# 4. Отсутствие rate limiting

## Что это

Если endpoint можно вызывать **без ограничений**, это открывает путь к:

- brute force login attempts
- token spraying
- password guessing
- abuse public endpoints
- resource exhaustion / DoS-lite
- spam / registration abuse

### Особенно критично для:

- `/login`
- `/auth/refresh`
- `/password-reset`
- `/verify-code`
- `/register`
- expensive search/report endpoints

👉 **Middle+ / Advanced insight:**  
Даже хороший JWT-flow бессмысленен, если `/login` можно брутфорсить бесконечно.


### Best practice

Добавлять rate limiting по:

- IP
- user identifier (email/login)
- session / API key
- route sensitivity

Примерно мыслить так:

- login → строгий лимит
- refresh → лимит + anomaly detection
- public search → мягкий лимит
- expensive exports → отдельный лимит

👉 В production это часто делают через:

- reverse proxy / API gateway
- Nginx / Traefik
- Redis-backed limiter
- middleware / dependency layer


# 5. Слабые секреты JWT

## Что это

Плохие примеры:

- `"secret"`
- `"123456"`
- `"myjwtkey"`
- hardcoded secret в репозитории
- один и тот же secret для всех environments
- секрет слишком короткий / предсказуемый

### Почему это опасно

Если секрет слабый или утёк:

- токены можно **подделывать**
- злоумышленник может создать валидный JWT
- можно выдать себе:
    - `sub`
    - `role=admin`
    - нужные scopes

👉 Это уже **полный компромисс auth-системы**.


### Best practice

- использовать **длинный случайный secret**
- хранить в:
    - env vars
    - secret manager
    - vault
- разделять secrets по environment:
    - dev
    - stage
    - prod
- делать **rotation**, если есть риск утечки

👉 **Advanced note:**  
Если используешь asymmetric JWT (`RS256` / `ES256`):

- private key подписывает
- public key проверяет

Это часто лучше для distributed systems и external verification.


# 6. Отсутствие проверки статуса пользователя

## Что это

Очень частая логическая ошибка:

```python
current_user = get_user_from_db(payload["sub"])
return current_user
```

И всё.

Но не проверяется:

- пользователь **активен**?
- аккаунт **заблокирован**?
- email **подтверждён**?
- tenant **не отключён**?
- user **не удалён soft-delete**?
- session **не отозвана**?

### Почему это опасно

Даже если токен валиден:

- пользователь мог быть деактивирован
- аккаунт мог быть забанен
- доступ мог быть отозван после выпуска токена

👉 **Очень важная мысль:**

> **Валидный токен ≠ пользователь всё ещё должен иметь доступ**



---

# 7. Что ещё часто ломают (коротко)

## 1. Смешивают 401 и 403

- `401` → identity не подтверждена
- `403` → identity есть, прав недостаточно


## 2. Принимают refresh token как обычный access token

Если не проверять:

- `type == "access"`
- `type == "refresh"`

можно открыть серьёзную дыру в auth flow.

---

## 3. Доверяют только role без resource-level checks

Плохо:

- “user authenticated = может читать user resource”

Нужно проверять:

- ownership
- tenant boundary
- object-level access


---

## 4. Хранят токены небезопасно на клиенте

Например:

- всё в `localStorage`
- без понимания XSS рисков

---

## 5. Слишком подробные ошибки

Плохо:

- “User exists, password wrong”
- “Token valid but user disabled”
- “Email not verified and account exists”

Это помогает enumeration / reconnaissance.


---

# 9. Короткая схема для запоминания

> **CORS** → не расширяй без причины  
> **Logs** → не сливай секреты  
> **Rate limit** → защищай sensitive endpoints  
> **JWT secrets** → длинные и управляемые  
> **User status** → валидный токен ≠ валидный доступ