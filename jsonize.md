This page documents the JSONable utility

# Tutorial
The `JSONable` API let's you make python classes easily serializable and deserializable to and from JSON format. The API somewhat ressembles the `dataclasses` buitlin module and is designed to work with it. A "JSONable" class is a class that has been declared as JSONable to pheres, either because it inherits from `pheres.JSONable` or because it was passed to the class decorator `pheres.jsonable`

## Making your class JSONable
The most important part is making your class JSONable. You have two options for that:
- make your class inherit from `pheres.JSONable`
- pass your class to the class decorator `pheres.jsonable`

```python
import pheres as ph
from typing import *

@ph.jsonable
class SimpleJSONable:
    """Simple JSONable class"""
    names: List[str]

    def __init__(self, names: List[str]=None):
        self.names = names or []

    def print_all(self):
        for name in self.names:
            print(name)

class SimpleJSONable2(ph.JSONable):
    """Another JSONable class"""
    grades: List[int]

    def __init__(self, grades: List[int]=None):
        self.grades = grades or []
    
    def average(self):
        if not self.grades:
            return None
        return sum(self.gardes) / len(self.grades)
```

Both options do the same thing, and you can even use them both -- a class will only be registered once. Both options are fully compatible with the `dataclasses` builtin module. 

> Making a class JSONable dynamically adds methods to it. Linters and typecheckers (e.g. PyLint, MyPy and others) might not see those dynamically added methods, and might complain about missing methods. To avoid that, inherit from `pheres.JSONable`. Since the base class provides the default implementation for the added methods, linters and type-checkers will see them *via* standard inheritance.
>
> However, `pheres.JSONable` is an Abstract Base Class (see the buitlin module [`abc`](https://docs.python.org/3.9/library/abc.html)) so you will have a metaclass conflict if you use metaclasses. In that case, you can create a mixed metaclass, or you can use the `pheres.jsonable` class decorator.

When creating a JSONable class, Pheres will look at the annotated attributes of the class (much like [`@dataclass`](https://docs.python.org/3.9/library/dataclasses.html?highlight=dataclasses#dataclasses.dataclass) does) and register them as **JSONized attributes** for that class. This means those attributes will be written to JSON when serializing and instance, and should be defined when deserializing from JSON.

A key difference between `@dataclass` and `@jsonable` (or inheriting from `JSONable`) is that `@jsonable` will *always* look at the type-hint of the JSONized attributes, and use that as the type of the JSONized attribute. The type is used to correctly deserialize from JSON. See [jtyping]() for supported type-hints.

To allow deserialization, your class *must* define an `__init__()` method that accept the JSONized attributes as keywords arguments.

After the class has been processed, Pheres adds the following methods and attributes to it:
- `to_json()` is a method that serialize an instance to a JSON object, that `json.dump()` will accept
- `from_json()` is a class methods that can deserialize from JSON files, strings or object to the class. It will guess what it's argument is, using the following heuristic:
    + if the passed argument has a `read` attribute, it is a file-like object
    + if it is a subclass of `str` or `bytes`, it is a string-like
    + else, it is a python object that represents a JSON
- `Decoder` is a class attribute (e.g. stored on the class itself) that is a [`TypedJSONDecoder`](decoder) parametrized for that class

## JSONable class conflict
Pheres can deserialized arbitrary JSON and automatically find JSONable classes in it. To allow that, Pheres must be able to identify *the* JSONable class to deserialize to, without ambiguity. When a JSON object could correspond to more than one JSONable class, this is called a JSONable conflict. JSONable conflicts are not permitted.

To prevent conflicts, upon creating a new JSONable, Pheres checks that it can *never* conflict with any JSONable class that already exists. Conflicts are detected are class creation and are an error.

Conflicts are determined based on the classes' JSONized attributes names *and* types. If the types are incompatible, e.g. `str` and `int`, the value will differentiate the two classes: there is no conflict.

# API

## Exceptions
