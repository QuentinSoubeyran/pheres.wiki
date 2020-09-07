The [`JSONable` API](JSONable) let's you easily make your python classes serializable to and deserializable from the JSON format. The API somewhat ressembles the API of the [`dataclasses`](https://docs.python.org/3/library/dataclasses.html) buitlin module. A "JSONable" class is a class that has been declared as JSONable to *Pheres*, either because it inherits from `pheres.JSONable` or because it was passed to the class decorator `@pheres.jsonable`.

# Making your class JSONable
You have two options for making a class JSONable:
- make your class inherit from `pheres.JSONable`
- pass your class to the class decorator `@pheres.jsonable`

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

> **Differences between the two methods**
>
> Making a class JSONable dynamically adds methods to it. Linters and typecheckers (e.g. PyLint, MyPy and others) might not see those dynamically added methods, and might complain about missing methods. To avoid that, inherit from `pheres.JSONable`. Since the base class provides the default implementation for the added methods, linters and type-checkers will see them *via* standard inheritance.
>
> However, `pheres.JSONable` is an Abstract Base Class (see the buitlin module [`abc`](https://docs.python.org/3.9/library/abc.html)) so you will have a metaclass conflict if you use metaclasses. In that case, you can create a mixed metaclass, or you can use the `pheres.jsonable` class decorator.

When creating a JSONable class, *Pheres* will look at the annotated attributes of the class (much like [`@dataclass`](https://docs.python.org/3.9/library/dataclasses.html?highlight=dataclasses#dataclasses.dataclass) does) and register them as **JSONized attributes** for that class. This means those attributes will be written to JSON when serializing an instance, and should be defined when deserializing from JSON.

A key difference between `@dataclass` and `@jsonable` (or inheriting from `JSONable`) is that `@jsonable` will *always* look at the type-hint of the JSONized attributes, and use that as the type of the JSONized attribute. The type is used to correctly deserialize from JSON. See [jtyping]() for supported type-hints.

To allow deserialization, your class *must* define an `__init__()` method that accept the JSONized attributes as keywords arguments.

After the class has been processed, Pheres adds the following methods and attributes to it:
- `to_json()` is a method that serialize an instance to a JSON object, i.e. an object that `json.dump()` accepts
- `from_json()` is a class methods that can deserialize from JSON files, strings or object to the class. It guesses what its argument is, using the following heuristic:
    + if the passed argument has a `read` attribute, it is a file-like object
    + if it is a subclass of `str` or `bytes`, it is a string-like
    + else, it is a python object that represents a JSON
- `Decoder` is a class attribute (e.g. stored on the class itself) that is a [`TypedJSONDecoder`](decoder) parametrized for that class

To serialize to a file or string, you can use `pheres.JSONableEncoder` as the encoder for `json.dump()` and `json.dumps()`. The functions `pheres.dump()` and `pheres.dumps()` use this encoder by default.

# JSONable class conflict
*Pheres* can deserialized arbitrary JSON and automatically find JSONable classes in it. To allow that, *Pheres* must be able to identify *the* JSONable class to deserialize to, without ambiguity. If a JSON object could correspond to more than one JSONable class, there is a JSONable conflict. JSONable conflicts are not permitted.

To prevent conflicts, when creating a new JSONable, *Pheres* checks that it does not conflict with any existing JSONable class. Conflicts are found based on the classes' JSONized attributes names *and* types. If the types are incompatible, e.g. `str` and `int`, the value will differentiate the two classes and there is no conflict.

Conflicts are detected at class creation and cause a `JSONableError` to be raised. This early detection prevent erros later in the code, for instance when deserializing.

Fixing class conflict is relatively easy. You can rename one required JSONized attribute, or add a key (e.g. "type") with a `Literal[]` type with a single string value (e.g. the name of your class). Those attributes are *json-only* by default and won't clutter your class in python.

# Python-only attributes
*Pheres* can only JSONize attributes that have a type hint in the class definition. You can remove an attribute from the JSON serialization by not type-hinting it.

However, you might want to type hint some attributes without them being reflected in the JSON -- for instance, because you use a type checker, or because you use `@dataclass`. For those cases, `@jsonable` and `JSONable` support the `all_attrs` argument, that is `True` by default. By setting ig to `False`, *Pheres* will only JSONize attributes that have been marked.

```python
@ph.jsonable(all_attrs=False)
class PartialJSONable:
    name : ph.JAttr[str] # marked attribute
    value: ph.jattr(str) # marked attribute
    number: typing.Annotated[int, ph.JSONAttr()] # full syntax for marking attributes
    _py_only: int # attribute is not marked

# Syntax with inheritance
class PartialJSONable2(ph.JSONable, all_attrs=False):
    pass
```

To mark attributes, annotate them using the `typing.Annotated` type from the builtin typing module. One of the annotation values must be an instance of `pheres.JSONAttr`. As a short-hand, you can also:
+ use the type `pheres.JAttr[]`. It is an alias that will annotate the provided type hint
+ use the function `pheres.jattr()` that will build the type hint at runtime. This might be incompatible with type-checkers

# JSON-only attributes
Conversely, you might want some attributes to only be present in the JSON serialization of your class. The most common use-case is to resolve JSONable conflicts.

To make an attribute JSON-only, you need to annotate its type-hint with an instance of `pheres.JSONAttr`, passing `True` to the instance's `json_only` argument. You can also use the `pheres.jattr` short-hand (see below).

Note that attributes that are `Literal` of a single value are by default JSON-only. The rationale is that you know the value in python, so you don't need to load it from JSON. You can still force them to not JSON-only be by passing `False` as the `json_only` argument.

JSON-only attribute must provide a default value. If the type hint is a `Literal` of a single value, the default is not required and the value of the `Literal` is the default.

The default is used for serialization only: the value found in JSON is not checked to be equal to the default. If you need to check for specific value(s), use a `Literal` type.

```python
@ph.jsonable
class EmptyPython:
    """
    JSONable class that doesn't contain any python attributes
    """
    type_: Literal["empty_python"] # JSON-only by default
    json_key: ph.jattr(Union[str, int], json_only=True) = 5 # marked as JSON-only

@ph.jsonable
class NotEmpty:
    type_: ph.jattr(Literal["not_empty"], json_only=False) # forced to be in python
```

If you use `@dataclass` on a JSONable class with JSON-only attribute, `@jsonable` must be the inner-most decorator, because it removes the attributes from the class' annotation and dictionary -- so `@dataclass` doesn't include them in the `__init__` method. You will get a `JSONableError` if you get the order wrong.

# Default values
If a JSONized attribute has a value in the class definition, this is used as the default value for the JSONized attribute. The default value can be a JSON value, or a callable without arguments that builds the default value.

When serializing to JSON, attributes with a value equal to their default value are not included (unless `default_values` is True, see below).

When deserializing from JSON, if a JSONized attribute is not found, it is given it's default value. Callable default value are called without arguments to get the default value. Values are deep-copied (this means you can use a mutable value such as the empty list `[]` without it being shared between instances).

# Changing the name of the attribute in JSON
The Annotation can also be used to change the name of the attribute in JSON, compared to python. The python name is always the one used in the class definition. The JSON key for the attribute can be changed with the `key` argument of `JSONAttr`. The function `jattr()` also supports the argument. `JAttr` does not.

```python
@ph.jsonable
class Widget:
    type_ : ph.jattr(str, key="type") # change the name in JSON
```

## Compatibility with the [`dataclasses`](https://docs.python.org/3.9/library/dataclasses.html) builtin module
The JSONable API is fully compatible with `@dataclass`. If the default value of an attribute is a `dataclasses.Field`, the `default` or `default_factory` is retrieved. Attributes that are removed from the class, but were still defined as dataclass fields, are also properly retrieved.