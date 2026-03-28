
# 🔹 Статические файлы (static files)

## Что это?

Это файлы, которые **не меняются пользователями**:

- CSS
- JS
- иконки
- шрифты
## Как Django с ними работает

```python
STATIC_URL = '/static/'
STATICFILES_DIRS = [BASE_DIR / "static"]
STATIC_ROOT = BASE_DIR / "staticfiles"
```


# 🔹 Медиафайлы (media files)

## Что это?

Это файлы, которые **загружает пользователь**:

- аватарки
- документы
- изображения

## Настройки

```python
MEDIA_URL = '/media/'
MEDIA_ROOT = BASE_DIR / "media"
```


# 🔹 Главное различие

|Static|Media|
|---|---|
|Файлы разработчика|Файлы пользователя|
|Собираются через collectstatic|Не собираются|
|Обычно неизменяемые|Загружаются динамически|