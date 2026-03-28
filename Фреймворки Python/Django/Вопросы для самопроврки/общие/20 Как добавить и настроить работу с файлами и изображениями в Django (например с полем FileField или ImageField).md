
## ⭐ 1. Установить Pillow (для изображений)

```bash
pip install pillow
```

👉 Django использует Pillow для работы с изображениями.

## ⭐ 2. Настроить `settings.py`

Добавить настройки хранения файлов:

```python
MEDIA_URL = '/media/'
MEDIA_ROOT = BASE_DIR / 'media'
```

📌

- `MEDIA_URL` — URL для доступа к файлам
- `MEDIA_ROOT` — папка хранения файлов на сервере

## ⭐ 3. Добавить поле в модель

### 📌 Для файлов:

```python
from django.db import models

class Document(models.Model):
    file = models.FileField(upload_to='files/')
```

### 📌 Для изображений:

```python
class Photo(models.Model):
    image = models.ImageField(upload_to='images/')
```

## ⭐ 4. Настроить URL для media (важно для разработки)

В `urls.py` проекта:

```python
from django.conf import settings
from django.conf.urls.static import static

urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```