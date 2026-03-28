
📌 Management commands — это кастомные команды для выполнения задач через:

```python
python manage.py your_command
```

## ⭐ 1. Создать структуру папок

В приложении создать:

```
app_name/
    management/
        commands/
            your_command.py
```

⚠️ Файлы `__init__.py` должны быть в:

- management
- commands

## ⭐ 2. Написать команду

Пример команды:

```python
from django.core.management.base import BaseCommand

class Command(BaseCommand):
    help = "My custom command"

    def handle(self, *args, **kwargs):
        self.stdout.write("Hello from command")
```

## ⭐ 3. Запустить команду

```bash
python manage.py your_command
```


## ⭐ 4. Передача аргументов (опционально)

```python
from django.core.management.base import BaseCommand

class Command(BaseCommand):

    def add_arguments(self, parser):
        parser.add_argument('name')

    def handle(self, *args, **options):
        name = options['name']
        self.stdout.write(f"Hello {name}")
```

Запуск:

```bash
python manage.py your_command Vlad
```

**Management commands позволяют создавать кастомные команды через `BaseCommand` и запускать их через `manage.py`.** 🚀