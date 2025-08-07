## Pydantic (и FastAPI на его базе) поддерживает богатую систему валидации прямо в модели. Вот основные варианты:

### <u>Базовые параметры валидации для чисел</u>
* **gt** — greater than (строго больше)
* **ge** — greater or equal (больше или равно)
* **lt**— less than (строго меньше)
* **le** — less or equal (меньше или равно)
* **multiple_of** — число-кратность (например, только четные: multiple_of=2)

<b>Пример:</b>
```python{3} 
from pydantic import BaseModel, Field

class Product(BaseModel):
    price: float = Field(..., gt=0)
    discount: float = Field(0, ge=0, le=0.5)  # от 0 до 0.5 включительно
    quantity: int = Field(..., ge=1, le=100)
```
### <u>Валидация строк</u>
* **min_length** — минимальная длина
* **max_length** — максимальная длина
* **regex** — регулярное выражение для валидации формата

<b>Пример:</b>
```
from pydantic import BaseModel, Field

class User(BaseModel):
    username: str = Field(..., min_length=3, max_length=30)
    phone: str = Field(..., regex=r"^\+\d{11,15}$")  # например, +79001234567
```
### <u>Валидация списков</u>
* **min_items** — минимальное количество элементов
* **max_items** — максимальное количество элементов

**Пример:**
```
from pydantic import BaseModel, Field
from typing import List

class Basket(BaseModel):
    items: List[str] = Field(..., min_items=1, max_items=10)
```
### <u>Валидация для всех типов (через кастомные валидаторы)</u>
Можно писать свои правила с помощью декоратора @validator:
```
from pydantic import BaseModel, validator

class Data(BaseModel):
    x: int
    y: int

    @validator('y')
    def y_must_be_greater_than_x(cls, v, values):
        if 'x' in values and v <= values['x']:
            raise ValueError('y must be greater than x')
        return v
```
**Часто используемые типы Pydantic**
* **EmailStr** — для email-адресов (автоматическая проверка формата)
* **conint**, **confloat**, **constr **— сокращённые типы с ограничениями
* **PositiveInt**, **NegativeFloat**, **StrictStr **и др.
```
from pydantic import BaseModel, EmailStr, PositiveInt

class Person(BaseModel):
    email: EmailStr
    age: PositiveInt  # только положительное целое
```
**Field: дополнительные параметры**
* **title** — заголовок поля (виден в Swagger)
* **description** — описание поля
* **example** — пример значения
* **default** — значение по умолчанию (или через = ... сделать обязательным)
* **alias** — другое имя для поля (например, если в JSON используется camelCase)

**Пример:**
```
from pydantic import BaseModel, Field

class Example(BaseModel):
    some_value: int = Field(..., title="Some Value", description="Important value", example=123)
```