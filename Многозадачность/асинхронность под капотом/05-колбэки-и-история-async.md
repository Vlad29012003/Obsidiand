# 05 — Колбэки и история async

> Как пришли к async/await — через боль, пирамиды и Node.js

← [[04-async-await-и-корутины]] | [[Многозадачность/асинхронность под капотом/00-индекс]] →

---

## Откуда вообще взялись колбэки

В самом начале асинхронного программирования не было ни `await`, ни `Promise`, ни корутин. Была одна идея:

> "Не жди сам — скажи системе **что делать**, когда всё будет готово"

Это и есть **колбэк** — функция, которую ты передаёшь как аргумент, и которая вызывается когда операция завершится.

```python
# Синхронно — ждём сами
data = socket.read()       # блокировка
print(data)

# С колбэком — говорим "позвони когда придут данные"
def on_data(data):
    print(data)

socket.read(callback=on_data)  # не блокируемся, идём дальше
```

Идея простая и рабочая. Проблемы начинаются когда шагов становится больше одного.

---

## Callback Hell — пирамида судьбы

Реальный сценарий: подключиться → авторизоваться → получить данные → сохранить в БД → ответить клиенту.

```python
def handle_request(request):
    db.connect(lambda conn:
        conn.authenticate(user, lambda auth:
            auth.fetch_data(query, lambda data:
                db.save(data, lambda result:
                    response.send(result, lambda _:
                        print("готово")
                        # и это ещё без обработки ошибок!
                    )
                )
            )
        )
    )
```

Это называют **"Pyramid of Doom"** — пирамида судьбы. Каждый уровень вложенности это ещё один шаг логики. Читать такой код невозможно — логика идёт не сверху вниз, а по диагонали.

### Проблемы колбэков

**1. Логика разорвана** — один сценарий размазан по десяткам функций:
```python
# вся логика одного запроса живёт в 5 разных местах файла
def on_connected(): ...
def on_authenticated(): ...
def on_data_fetched(): ...
def on_saved(): ...
def on_sent(): ...
```

**2. Обработка ошибок — nightmare:**
```python
def on_data(err, data):
    if err:
        # и что делать с ошибкой здесь, внутри колбэка?
        # как передать её наверх?
        log(err)
        return
    process(data, callback=on_processed)

def on_processed(err, result):
    if err:
        # снова...
        log(err)
        return
```

**3. Нет возврата значения** — колбэк не может `return` что-то наверх, потому что "наверх" уже не существует к моменту вызова.

**4. Порядок выполнения неочевиден** — код читается не так как выполняется.

---

## Node.js и эпидемия Callback Hell

В **2009 году** вышел Node.js — JavaScript на сервере, полностью построенный на асинхронных колбэках. Идея была революционной: один поток, никакой блокировки, тысячи соединений.

Но цена была высокой.

```javascript
// Реальный Node.js код 2010-х годов
fs.readFile('config.json', function(err, config) {
    if (err) throw err;
    
    db.connect(config.db, function(err, conn) {
        if (err) throw err;
        
        conn.query('SELECT * FROM users', function(err, users) {
            if (err) throw err;
            
            http.get(apiUrl, function(err, response) {
                if (err) throw err;
                
                fs.writeFile('output.json', response, function(err) {
                    if (err) throw err;
                    console.log('готово');
                    // мы на 5 уровне вложенности
                    // и это простой пример
                });
            });
        });
    });
});
```

Сообщество Node.js буквально придумало термин **"Callback Hell"** и создало сайт [callbackhell.com](http://callbackhell.com) с советами как с этим жить. Это показывает насколько серьёзной была проблема.

### Что придумали в Node.js чтобы спастись

Сначала появились библиотеки-костыли вроде `async.js`:

```javascript
// async.js — попытка сделать колбэки читаемыми
async.waterfall([
    function(callback) {
        fs.readFile('config.json', callback);
    },
    function(config, callback) {
        db.connect(config.db, callback);
    },
    function(conn, callback) {
        conn.query('SELECT * FROM users', callback);
    }
], function(err, result) {
    if (err) console.error(err);
    console.log(result);
});
```

Лучше, но всё равно громоздко. Настоящее решение пришло позже.

---

## Эволюция — как дошли до async/await

### Шаг 1 — Колбэки (2009-2015)

```javascript
// Node.js / ранний Python (Twisted)
readFile(path, function(err, data) {
    process(data, function(err, result) {
        save(result, function(err) { ... })
    })
})
```

Работает, но нечитаемо.

---

### Шаг 2 — Promise / Deferred (2012-2015)

В JavaScript появились **Promise** — объект "обещание результата". Вместо передачи колбэка внутрь — цепочка `.then()`:

```javascript
readFile(path)
    .then(data => process(data))
    .then(result => save(result))
    .then(() => console.log('готово'))
    .catch(err => console.error(err))  // одно место для ошибок!
```

В Python аналог — объект `Deferred` в библиотеке **Twisted**, и позже `Future` в asyncio.

Уже лучше — код читается сверху вниз. Но всё ещё колбэки, просто спрятанные в `.then()`.

---

### Шаг 3 — Генераторы как корутины (Python 3.4)

В Python пошли другим путём. Генераторы (`yield`) умеют **приостанавливаться** — это почти то что нужно!

```python
# Python 3.4 — asyncio с генераторами
import asyncio

@asyncio.coroutine          # декоратор помечал генератор как корутину
def fetch_data():
    response = yield from asyncio.sleep(1)  # yield from = будущий await
    return response

# запуск
loop = asyncio.get_event_loop()
loop.run_until_complete(fetch_data())
```

`yield from` приостанавливал генератор и передавал управление — почти как `await`. Но синтаксис был неудобным, смешивал обычные генераторы с корутинами.

---

### Шаг 4 — async/await (Python 3.5 / JS ES2017)

В 2015 году Python 3.5 и чуть позже JS ES2017 одновременно пришли к одному решению — выделить `async/await` в отдельный синтаксис:

```python
# Python 3.5+ — то что мы используем сейчас
async def fetch_data():
    response = await asyncio.sleep(1)
    return response
```

```javascript
// JavaScript ES2017
async function fetchData() {
    const response = await fetch(url);
    const data = await response.json();
    return data;
}
```

Код выглядит **синхронным**, но работает **асинхронно**. Логика читается сверху вниз. Ошибки ловятся обычным `try/except`. Это и был конец Callback Hell.

---

## Twisted — Python версия колбэков

В Python колбэки жили в библиотеке **Twisted** (2002 год — старше Node.js на 7 лет!). Она до сих пор используется в больших проектах.

```python
from twisted.internet import reactor, defer

def on_success(result):
    print(f"Результат: {result}")
    reactor.stop()

def on_error(failure):
    print(f"Ошибка: {failure}")
    reactor.stop()

d = defer.Deferred()  # аналог Promise
d.addCallback(on_success)
d.addErrback(on_error)

# имитируем асинхронную операцию
reactor.callLater(1, d.callback, "данные пришли")
reactor.run()
```

Twisted была мощной, но сложной. Именно сложность Twisted подтолкнула создателей asyncio к более чистому API.

---

## Итого — эволюция за 15 лет

```
2002  Twisted (Python)   колбэки + Deferred
2009  Node.js            колбэки, Callback Hell
2012  Promise (JS)       .then().catch() — цепочки
2014  asyncio (Python)   генераторы + yield from
2015  async/await (Py)   современный синтаксис
2017  async/await (JS)   современный синтаксис
```

> Колбэки решили проблему блокировки, но создали проблему читаемости.
> async/await решил проблему читаемости, сохранив всё что было под капотом.

Под капотом `async/await` — это те же колбэки и event loop. Просто теперь компилятор пишет их за тебя.

---

## Когда колбэки всё ещё используют

Колбэки не исчезли полностью — они живут там где `async/await` избыточен:

```python
# GUI — нажатие кнопки
button.on_click(lambda: print("нажали"))

# Таймеры
loop.call_later(1.0, my_function)

# Низкоуровневый asyncio API
loop.add_reader(fd, callback)  # вот они — прямо в asyncio
```

← [[04-async-await-и-корутины]] | [[Многозадачность/асинхронность под капотом/00-индекс]] →
