

В **Pydantic v1** использовался `constr`, в **Pydantic v2** — `Annotated` + `StringConstraints` (или `Field`).

**Pydantic v1:**

```python
from pydantic import BaseModel, constr

class User(BaseModel):
    username: constr(min_length=3, max_length=20)
```

**Pydantic v2 (актуально):**

```python
from typing import Annotated
from pydantic import BaseModel, StringConstraints

class User(BaseModel):
    username: Annotated[str, StringConstraints(min_length=3, max_length=20)]

# Или через Field:
from pydantic import Field

class User(BaseModel):
    username: str = Field(min_length=3, max_length=20)
```
