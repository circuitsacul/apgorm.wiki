## Converters
`apgorm` has support for python-side converters. Essentially, Postgres will store one value (say, an integer) but your python code can work with an IntEnum or IntFlag.

It's important to note that field defaults have to be of the type actually sent to postgres. So, if you have a converter that converts integers to strings when sent to postgres, then your default would have to be a string, not an integer.

### IntEFConverter
`apgorm` comes with a single, builtin converter. Since `apgorm` doesn't support enumerations at this time, it seemed reasonable to add a converter that allows for enums and flags.

#### IntEnums
```py
from enum import IntEnum
import apgorm
from apgorm.types import Int, Serial

class CarStatus(IntEnum):
    STAND_STILL = 0
    DRIVING = 1
    FLYING = 2

class Car(apgorm.Model):
    carid = Serial().field()
    status = Int().field(default=0).with_converter(apgorm.IntEFConverter(CarStatus))

    primary_key = (carid,)

class Database(apgorm.Database):
    cars = Car
```

Now you can do this:
```py
car = await Car.fetch(carid=1)
print(car)  # -> <Car carid:1 status:CarStatus.STAND_STILL>
print(car.status.v)  # -> CarStatus.STAND_STILL
print(car.status._value)  # -> 0

car.status.v = CarStatus.FLYING
await car.save()
print(car.status.v)  # -> CarStatus.FLYING
print(car.status._value)  # -> 2
```

### Custom Converters
You can also write your own converters. For example, if you needed to store your integers as strings in postgres, but you want them to be numbers when used in your code, you could do this:

```py
class IntStrConverter(apgorm.Converter[int, str]):  # typehints are always optional
    def to_stored(value: int) -> str:
        return str(value)

    def from_stored(value: str) -> int:
        return int(value)
```

Now, you can use the convert in a field:
```py
int_as_str_field = Int().field().with_converter(IntStrConverter)
```

## Validators
`apgorm` also supports python-side validation in addition to constraints. They can be used like this:

```py
def check_gt_zero(value: int) -> bool:
    if value <= 0:
        return False
    return True


my_int_field = Int().field()
my_int_field.add_validator(check_gt_zero)
```

Now, if you pass a value that is less than 1, you will get an InvalidFieldValue exception.

Note: Validators are ignored by methods such as `.fetch()`. This way you can add a validator to a field even if the database already contains values that would be considered invalid without breaking things.