# Basic Usage
This page gives you the basics of using `apgorm`.

## Declaring Models and a Database
Each model should be a subclass of `apgorm.Model`, with columns declared on it as class vars.
```py
import apgorm
from apgorm.types import VarChar, Serial


class User(apgorm.Model):
    name = VarChar(32).field()

    primary_key = (name,)
```

Note that all models *must* have a primary key, but the fields in the primary key can be whatever you want.

After you've declared your models, you need to create a database (which is also a subclass of `apgorm.Database`):
```py
class Database(apgorm.Database):
    users = User  # sets the tablename to "users"
```

Now, you can actually use the database. The first step is to connect your to your database:
```py
from pathlib import Path

db = Database(Path("path/to/migrations/folder"))
await db.connect(database="my_database_name", user="...", password="...")
```

It's always a good idea to close the database when you're done. This can be done with `await db.cleanup()`.

The next step is to create and apply migrations:
```py
if db.must_create_migrations():
    db.create_migrations()
if await db.must_apply_migrations():
    await db.apply_migrations()
```

Now, every time you run this script, the database will check if anything has changed since the last migration was created. If it has, then it will create a new migration. It also checks the currently connected database to see if the migrations need to be applied, and then applies them if necessary. You can see some examples of migrations under the [examples folder](https://github.com/trigondev/apgorm/tree/main/examples/) under `<example name>/migrations`.