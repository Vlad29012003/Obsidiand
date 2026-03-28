
## Что такое сигналы?

Сигналы — механизм **оповещения** между компонентами Django. Позволяют одному компоненту сообщить другим что что-то произошло, не создавая прямой зависимости между ними.

```
Событие случилось (сохранили модель, удалили объект...)
         ↓
    Signal.send()
         ↓
  Все подписанные receiver-функции вызываются по очереди
```

**Главное правило:** сигналы — для side effects (побочных эффектов), а не для основной бизнес-логики.

## Встроенные сигналы Django

### Model signals (django.db.models.signals)

| Сигнал        | Когда срабатывает             |
| ------------- | ----------------------------- |
| `pre_save`    | Перед `Model.save()`          |
| `post_save`   | После `Model.save()`          |
| `pre_delete`  | Перед `Model.delete()`        |
| `post_delete` | После `Model.delete()`        |
| `pre_init`    | Перед `Model.__init__()`      |
| `post_init`   | После `Model.__init__()`      |
| `m2m_changed` | При изменении ManyToManyField |

### Request/Response signals (django.core.signals)

|Сигнал|Когда срабатывает|
|---|---|
|`request_started`|В начале каждого HTTP-запроса|
|`request_finished`|После отправки ответа|
|`got_request_exception`|При необработанном исключении|

## Подключение сигналов

### Способ 1 — @receiver декоратор (рекомендуется)

```python
# myapp/signals.py
from django.db.models.signals import post_save, post_delete, pre_save
from django.dispatch import receiver
from django.contrib.auth.models import User
from .models import Article, Profile


@receiver(post_save, sender=User)
def create_user_profile(sender, instance, created, **kwargs):
    """Создаём профиль автоматически при создании пользователя."""
    if created:  # только при создании, не при обновлении
        Profile.objects.create(user=instance)


@receiver(post_save, sender=User)
def save_user_profile(sender, instance, **kwargs):
    """Сохраняем профиль при сохранении пользователя."""
    instance.profile.save()


@receiver(post_delete, sender=Article)
def delete_article_files(sender, instance, **kwargs):
    """Удаляем файлы статьи после удаления объекта."""
    if instance.cover_image:
        instance.cover_image.delete(save=False)
```

```python
# myapp/apps.py — ОБЯЗАТЕЛЬНО подключить signals.py
from django.apps import AppConfig

class MyAppConfig(AppConfig):
    name = 'myapp'

    def ready(self):
        import myapp.signals  # noqa — импорт регистрирует сигналы
```
```python
# myapp/__init__.py
default_app_config = 'myapp.apps.MyAppConfig'
```

### Способ 2 — connect() вручную

```python
from django.db.models.signals import post_save
from .models import Article

def on_article_saved(sender, instance, created, **kwargs):
    pass

# Подключаем
post_save.connect(on_article_saved, sender=Article)

# Отключаем (например в тестах)
post_save.disconnect(on_article_saved, sender=Article)
```

## Параметры receiver-функции

```python
@receiver(post_save, sender=Article)
def my_handler(sender, instance, created, update_fields, **kwargs):
    # sender        — класс модели (Article)
    # instance      — конкретный объект который сохранили
    # created       — True если объект создан впервые, False если обновлён
    # update_fields — frozenset полей переданных в save(update_fields=[...])
    #                 None если update_fields не передавали
    # **kwargs      — всегда добавляй! сигналы могут передавать доп. данные
    pass


@receiver(pre_save, sender=Article)
def before_save(sender, instance, **kwargs):
    # В pre_save объект ЕЩЁ НЕ сохранён в БД
    # Можно изменить instance перед сохранением
    if not instance.slug:
        instance.slug = slugify(instance.title)


@receiver(post_delete, sender=Article)
def after_delete(sender, instance, using, **kwargs):
    # instance — объект УЖЕ удалён из БД, но Python-объект ещё доступен
    # using    — алиас БД ('default')
    pass
```

# Антипаттерны и подводные камни

### ❌ Плохо — сложная логика скрыта в сигнале, трудно отлаживать

```python
# ❌ Плохо — сложная логика скрыта в сигнале, трудно отлаживать
@receiver(post_save, sender=Order)
def process_order(sender, instance, created, **kwargs):
    if created:
        charge_payment(instance)
        update_inventory(instance)
        send_confirmation_email(instance)
        notify_warehouse(instance)

# ✅ Хорошо — явный вызов в view или сервисе
class OrderViewSet(viewsets.ModelViewSet):
    def perform_create(self, serializer):
        order = serializer.save()
        OrderService.process(order)  # явно и понятно
```

### ❌ Нет `**kwargs` в обработчике

```python
# ❌ Упадёт если Django добавит новый параметр в сигнал
def handler(sender, instance, created):
    pass

# ✅ Всегда добавляй **kwargs
def handler(sender, instance, created, **kwargs):
    pass
```

### ❌ Сигналы не срабатывают при bulk операций

```python
# ❌ post_save НЕ срабатывает для bulk_create / bulk_update / queryset.update()
Article.objects.filter(is_published=False).update(is_published=True)  # сигналов нет!
Article.objects.bulk_create([...])  # сигналов нет!

# ✅ Либо вызывай save() для каждого объекта (медленно)
# Либо инвалидируй кэш и делай side effects вручную после bulk операций
```

### ❌ Рекурсия в post_save

```python
# ❌ Бесконечная рекурсия!
@receiver(post_save, sender=Article)
def update_article(sender, instance, **kwargs):
    instance.updated_at = timezone.now()
    instance.save()  # → снова вызовет post_save → бесконечно!

# ✅ Используй update_fields чтобы избежать рекурсии
@receiver(post_save, sender=Article)
def update_article(sender, instance, **kwargs):
    if not kwargs.get('update_fields') or 'slug' not in kwargs.get('update_fields', []):
        Article.objects.filter(pk=instance.pk).update(slug=slugify(instance.title))
        # .update() не вызывает сигналы — нет рекурсии
```

## Шпаргалка

```
Автосоздать связанный объект при создании модели?
  → post_save с проверкой created=True

Что-то сделать ДО сохранения (изменить поле, сгенерировать slug)?
  → pre_save, изменяй instance напрямую

Очистить кэш при изменении данных?
  → post_save + post_delete на одну функцию

Реагировать на изменение ManyToMany?
  → m2m_changed, проверяй action ('post_add', 'post_remove')

Свои события между компонентами?
  → Кастомный Signal() + send()

Сигнал мешает в тестах?
  → disconnect() в setUp, connect() в tearDown

Bulk операции не вызывают сигналы?
  → side effects делай вручную после bulk
```