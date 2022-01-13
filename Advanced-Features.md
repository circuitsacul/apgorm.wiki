## Converters
`apgorm` has support for python-side converters. Essentially, Postgres will store one value (say, an integer) but your python code can work with an IntEnum or IntFlag.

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