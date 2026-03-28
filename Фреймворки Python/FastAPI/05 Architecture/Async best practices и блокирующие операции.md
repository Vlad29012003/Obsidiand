# Async best practices и блокирующие операции

Теги: #fastapi #async #pitfall #lvl/middle

Блокируют event loop:
- `time.sleep()`
- `requests`
- sync DB driver
- тяжёлый CPU-bound код
