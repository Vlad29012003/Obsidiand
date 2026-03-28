
## 📌 Валидация в **Form**

👉 Используется для ручной проверки данных.

Процесс:

1. Данные попадают в форму через `request.POST`
2. Вызывается `is_valid()`
3. Если всё ок → данные доступны в `cleaned_data`

Пример:

```python
from django import forms

class MyForm(forms.Form):
    name = forms.CharField(max_length=50)

    def clean_name(self):
        name = self.cleaned_data['name']
        if not name.isalpha():
            raise forms.ValidationError("Только буквы")
        return name
```


## 📌 Валидация в **ModelForm**

👉 Django автоматически использует правила модели.

Что проверяется автоматически:

- max_length
- unique
- null / blank
- типы полей

Пример:

```python
from django.forms import ModelForm
from .models import User

class UserForm(ModelForm):
    class Meta:
        model = User
        fields = ['name']
```

Дополнительная кастомная валидация:

```python
def clean_name(self):
    name = self.cleaned_data['name']
    if len(name) < 3:
        raise forms.ValidationError("Слишком короткое имя")
    return name
```

## Коротко для собеседования:

**Form** — ручная валидация.  
**ModelForm** — автоматическая валидация на основе модели + возможность добавить свою логику. 🚀