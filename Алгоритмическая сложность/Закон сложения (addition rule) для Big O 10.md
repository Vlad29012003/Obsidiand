
Если алгоритм состоит из **последовательных частей**, то их сложности **складываются**:

```python
O(f(n)) + O(g(n)) = O(max(f(n), g(n)))
```

### Пример:

```python
for i in range(n):      # O(n)
    pass

for j in range(n*n):    # O(n²)
    pass
```

Общая сложность:

```mathematica
O(n) + O(n²) = O(n²)
```
👉 **Оставляем только доминирующую (самую медленную) часть.**

## 🔹 Закон умножения (multiplication rule) для Big O

Если один фрагмент выполняется **внутри другого**, сложности **перемножаются**:

```mathematica
for i in range(n):        # O(n)
    for j in range(n):    # O(n)
        pass
```

Общая сложность:
```mathematica
O(n × n) = O(n²)
```