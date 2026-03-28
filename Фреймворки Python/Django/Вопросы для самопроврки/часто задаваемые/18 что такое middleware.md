
**Middleware** — это слой обработки запросов и ответов между **сервером и view**.

📌 Он может:

- Обрабатывать запрос до попадания в view
- Обрабатывать ответ перед отправкой пользователю
- Проверять авторизацию
- Добавлять или изменять данные запроса

### 📌 Как работает:

👉 Request → Middleware → View → Middleware → Response

### 📌 Где настраивается:

В `settings.py`:

```python
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
]
```

