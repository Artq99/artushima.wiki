# Imports

Each `import` statement should be put on a separate line.

```python
# OK:
from artushima.commons import logger
from artushima.commons import properties
from artushima.persistence import model

# Not OK:
from artushima.commons import logger, properties
```

Importing single elements from modules should be avoided. This way mocking the
functionality of an entire module is much easier in unit tests.

```python
# OK:
from artushima.commons import logger
...
logger.log_error("Something went wrong!", __name__, method.__name__)

# Not OK:
from artushima.commons.logger import log_error
...
log_error("Something went wrong!", __name__, method.__name__)
```

The exception to this rule is importing error classes and decorators.

```python
# OK:
from sqlalchemy.exc import SQLAlchemyError
from artushima.commons.exceptions import PersistenceError
from artushima.persistence.decorators import transactional_service_method
```

# Methods

## General rules

'Public' methods (intended to be the part of the public API of a module) should
be named in snake case.

```python
# OK:
def check_if_user_exists(user_name: str):
    ...

# Not OK:
def checkIfUserExists(user_name: str):
    ...
```

'Private' methods (not intended to be the part of the public API of a module)
should be named in snake case with the preceding underscore.

```python
# OK:
def _map_to_new_entity(data: dict):
    ...

# Not OK:
def internal_map_to_new_entity(data: dict):
    ...

def priv_map_to_new_entity(data: dict):
    ...
```

The arguments and return value should be typed.

```python
# OK:
def create(data: dict) -> dict:
    ...

# Not OK:
def create(data):
    ...
```