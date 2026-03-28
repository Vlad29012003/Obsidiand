
**LEGB** — это **правило поиска имён (variables / functions / classes) в Python**.  
Когда Python встречает имя (`x`, `print`, `len`, `my_func`), он ищет его **в строгом порядке**:

**L → E → G → B**

## 1️⃣ L — Local (локальная область)

Это **внутри текущей функции**.

```python
def foo():
    x = 10
    print(x)

foo()
```

- `x` — **локальная переменная**
- существует **только во время выполнения функции**
- вне функции она **не видна**

❌ Ошибка:

```python
print(x)  # NameError
```

📌 **Приоритет самый высокий**

---

## 2️⃣ E — Enclosing (внешняя функция)

Это **функция, внутри которой определена другая функция**  
(часто называют _замыкания_ / closures)

```python
def outer():
    x = 20

    def inner():
        print(x)

    inner()

outer()
```

Как Python ищет `x` в `inner()`:

1. **Local** — нет
2. **Enclosing** — нашёл `x = 20` ✅
3. Дальше не идёт

📌 `Enclosing` **существует только для вложенных функций**

### Изменение enclosing-переменной (`nonlocal`)

```python
def outer():
    x = 10

    def inner():
        nonlocal x
        x += 1

    inner()
    print(x)

outer()  # 11
```

`nonlocal` говорит Python:
👉 «бери `x` из enclosing, а не создавай новый local»


## 3️⃣ G — Global (глобальная область)

Это переменные **на уровне модуля (файла)**

```python
x = 100

def foo():
    print(x)

foo()
```

- `x` не найден в `Local`
- не найден в `Enclosing`
- найден в `Global` ✅

### Изменение глобальной переменной (`global`)

```python
x = 5

def foo():
    global x
    x += 1

foo()
print(x)  # 6
```

⚠ **Важно**  
Без `global`:

```python
def foo():
    x += 1  # UnboundLocalError
```

Python думает, что `x` — локальная переменная.

📌 Использовать `global` **не рекомендуется**, кроме редких случаев.


## 4️⃣ B — Built-in (встроенная область)

Это **встроенные имена Python**:

- `print`
- `len`
- `sum`
- `int`
- `list`
- `range`
- и т.д.

```python
print(len([1, 2, 3]))  # 3
```
Если Python **не нашёл имя в L, E, G**, он ищет в **Built-in**.

### Плохая практика: переопределение built-in

`len = 100 print(len([1, 2, 3]))  # ❌ TypeError`

📌 Ты **сломал встроенную функцию**

✅ Лучше так **никогда не делать**


## Зачем это нужно знать

### 1️⃣ Понимать ошибки

- `NameError`
    
- `UnboundLocalError`
    

### 2️⃣ Понимать замыкания

```python
def counter():
    x = 0
    def inc():
        nonlocal x
        x += 1
        return x
    return inc
```

### 3️⃣ Не писать баги

- случайное переопределение
- неожиданные значения

### 4️⃣ Писать чистый код

- меньше `global`
- предсказуемое поведение

## Краткая таблица

|Область|Где находится|Ключевое слово|
|---|---|---|
|Local|внутри функции|—|
|Enclosing|внешняя функция|`nonlocal`|
|Global|уровень модуля|`global`|
|Built-in|встроенные функции|—|
