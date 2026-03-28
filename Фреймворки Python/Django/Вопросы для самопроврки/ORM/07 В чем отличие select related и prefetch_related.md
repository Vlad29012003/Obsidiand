
📌 Оба метода используются для **оптимизации запросов к базе данных** (уменьшают количество SQL запросов).

---

## ⭐ `select_related`

👉 Используется для **ForeignKey и OneToOne** связей.

✔ Делает **JOIN** в SQL  
✔ Загружает связанные объекты сразу одним запросом

Пример:

```python
Book.objects.select_related('author').all()
```

📌 Используется, когда связь **один к одному** или **один ко многим (ForeignKey)**.

---

## ⭐ `prefetch_related`

👉 Используется для **ManyToMany и обратных ForeignKey связей**.

✔ Делает **2+ запроса**  
✔ Django объединяет данные в Python

Пример:

```python
Author.objects.prefetch_related('book_set').all()
```

📌 Используется для **много ко многим** или обратных связей.

---
## 👉 Коротко для собеседования:

**`select_related` — один SQL через JOIN для FK связей.**  
**`prefetch_related` — несколько SQL запросов для M2M связей.** 🚀