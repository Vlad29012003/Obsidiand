
## 📌 Permission (Разрешения)

**Permission** — это права доступа к действиям над объектами или моделями.

👉 Используются для контроля:

- Создания
- Изменения
- Удаления
- Просмотра

Примеры permission:

- `add_user`
- `change_user`
- `delete_user`
- `view_user`

Использование:

```python
from django.contrib.auth.decorators import permission_required

@permission_required('app.view_user')
def my_view(request):
    pass
```

## 📌 Group (Группы)

**Group** — это набор permissions.

👉 Позволяет:

- Не назначать права каждому пользователю отдельно
- Управлять доступом через роли

Пример:

- Admin group
- Moderator group
- User group

```python
from django.contrib.auth.models import Group, Permission

group = Group.objects.get(name='Moderators')
permission = Permission.objects.get(codename='view_user')

group.permissions.add(permission)
```

## 👉 Коротко для собеседования:

**Permission — это отдельные права доступа.**  
**Group — это набор permissions для ролей пользователей.** 🚀