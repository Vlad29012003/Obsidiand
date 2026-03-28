
📌 Основной процесс:

1️⃣ Создать форму (forms.py или HTML форма)  
2️⃣ Получить данные из POST-запроса  
3️⃣ Проверить валидность данных  
4️⃣ Сохранить или обработать данные  
5️⃣ Вернуть ответ пользователю

### 📌 Пример обработки формы (самый популярный вариант на собеседовании)

**forms.py**

```python
from django import forms

class MyForm(forms.Form):
    name = forms.CharField(max_length=100)
```

**views.py**

```python
from django.shortcuts import render
from .forms import MyForm

def my_view(request):
    if request.method == "POST":
        form = MyForm(request.POST)
        if form.is_valid():
            name = form.cleaned_data['name']
            print(name)

    else:
        form = MyForm()

    return render(request, 'form.html', {'form': form})
```

