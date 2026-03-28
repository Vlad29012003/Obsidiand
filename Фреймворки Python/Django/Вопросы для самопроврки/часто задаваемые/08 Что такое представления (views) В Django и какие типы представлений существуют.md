
**View** — это функция или класс, который принимает HTTP-запрос и возвращает HTTP-ответ.

👉 Проще:  
**View обрабатывает логику и формирует ответ пользователю.**

---

### 📌 Типы представлений:

1️⃣ **Function-Based Views (FBV)**  
Обычные функции.

```python
def my_view(request):
    return HttpResponse("Hello")
```

2️⃣ **Class-Based Views (CBV)**  
Классы, основанные на ООП.

```python
from django.views import View

class MyView(View):
    def get(self, request):
        return HttpResponse("Hello")
```

👉 Кратко для собеседования:  
**Views — это обработчики запросов. Бывают функциональные (FBV) и классовые (CBV).** 🚀