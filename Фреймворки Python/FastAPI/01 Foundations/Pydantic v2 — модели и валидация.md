
Pydantic — библиотека проверки данных для Python.

## Зачем использовать Pydantic?

## Подсказки типов, обеспечивающие проверку схемы

**Скорость** — Основная логика валидации Pydantic написана на Rust. Благодаря этому Pydantic входит в число самых быстрых библиотек валидации данных для Python

**Схема JSON** — модели Pydantic могут генерировать схему JSON, что обеспечивает простую интеграцию с другими инструментами

**Строгий** и **нестрогий** режимы — Pydantic может работать как в строгом режиме (где данные не преобразуются), так и в нестрогом режиме, в котором Pydantic пытается привести данные к правильному типу при необходимости

**Dataclasses** , **TypedDicts** и другие — Pydantic поддерживает валидацию многих типов стандартной библиотеки, включая `dataclass`и `TypedDict`


примера, создав собственный класс, который наследует от `BaseModel`

```python 

from datetime import datetime 
from pydantic import BaseModel, PositiveInt


  
class User(BaseModel): 
    id: int
    name: str = 'John Doe'
    signup_ts: datetime | None
    tastes: dict[str, PositiveInt]
    
external_data = { 
    'id': 123, 
    'signup_ts': '2019-06-01 12:22',
    'tastes': { 
	    'wine': 9, 
	    b'cheese': 7,
	    'cabbage': '1',}, 
}

user = User(**external_data)

print(user.id)
print(user.model_dump())

""" { 
'id': 123, 
'name': 'John Doe', 
'signup_ts': datetime.datetime(2019, 6, 1, 12, 22), 
'tastes': {
	'wine': 9, 
	'cheese': 7, 
	'cabbage': 1}, 
} """
```


## Сериализация[¶](https://docs.pydantic.dev/latest/why/#serialization)

Pydantic предоставляет функциональность для сериализации модели тремя способами:

1. К Python, `dict`состоящему из связанных объектов Python.
2. К Python, `dict`состоящему только из типов «jsonable».
3. В строку JSON.


## Схема JSON[¶](https://docs.pydantic.dev/latest/why/#json-schema)

Схему [JSON](https://json-schema.org/) можно создать для любой схемы Pydantic, что позволяет создавать самодокументируемые API и интегрировать их с широким спектром инструментов, поддерживающих формат схемы JSON.


## Классы данных, TypedDicts

Pydantic предоставляет четыре способа создания схем и выполнения проверки и сериализации:

1. **BaseModel** - классический подход с использованием классов Python:

```python
from pydantic import BaseModel

class User(BaseModel):
    id: int
    name: str
    email: str
```

2.  **dataclasses** - интеграция с стандартными dataclasses Python:

```python
from pydantic.dataclasses import dataclass 

@dataclass 
class User: 
	id: int 
	name: str 
	email: str
```

3. **TypedDict** - валидация словарей с типизацией:

```python
from typing import TypedDict
from pydantic import TypeAdapter

class UserDict(TypedDict):
	id: int 
	name: str 
	email: str
	
adapter = TypeAdapter(UserDict)
adapter.validate_python({'id': 1, 'name': 'John', 'email': 'john@example.com'})
```

4. **TypeAdapter** - прямая валидация типов без создания класса:

```python
from pydantic import TypeAdapter

UserAdapter = TypeAdapter(dict[str, int])
UserAdapter.validate_python({'a': 1, 'b': 2})
```

Каждый подход имеет свои преимущества в зависимости от контекста использования

BaseModel ------------ самый мощный и гибкий 
dataclasses ------ совместимы со стандартной библиотекой, 
TypedDict подходит для работы со словарями
TypeAdapter --------  удобен для ad-hoc валидации.



## **Field** - настройка полей модели

Позволяет добавлять ограничения, значения по умолчанию, описания:

```python
from pydantic import BaseModel, Field

class User(BaseModel):
    id: int = Field(gt=0, description="User ID")
    name: str = Field(min_length=1, max_length=100)
    email: str = Field(pattern=r'^[\w\.-]+@[\w\.-]+\.\w+$')
    age: int = Field(default=18, ge=0, le=150)
```


## **Annotated** - добавление метаданных к типам

Современный способ (Python 3.9+) добавлять валидацию прямо в аннотации типов:

```python
from typing import Annotated
from pydantic import BaseModel, Field

class User(BaseModel):
    id: Annotated[int, Field(gt=0)]
    name: Annotated[str, Field(min_length=1)]
    email: Annotated[str, Field(pattern=r'^[\w\.-]+@')]
```



## **Validators** - кастомная валидация

Создание собственных правил валидации:

```python
from pydantic import BaseModel, field_validator

class User(BaseModel):
    name: str
    email: str
    
    @field_validator('email')
    @classmethod
    def validate_email(cls, v):
        if '@' not in v:
            raise ValueError('Invalid email')
        return v.lower()
```