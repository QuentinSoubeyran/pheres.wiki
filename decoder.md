This page documents the typed JSON decoder

# Tutorial

The `TypedJSONDecoder` allows to decode/deserialize JSON files or string while typechecking. It is used as the `cls` argument of [`json.load()`](https://docs.python.org/3.9/library/json.html#json.load) (and `json.loads()`) after being parametrized for a type.

Let us go throught an example. First, we need some imports to have access to the basics:
```python
from typing import *
import pheres as ph
```

First, you need to build a `TypedJSONDecoder` for the type you which to decode. This is done by indexing `TypedJSONDecoder` with a type-hint. The supported type-hints are defined in the [jtyping](jtyping#type-hint-utilities) category.

```python
# Build a *parametrized* version of TypedJSONDecoder to decode typed JSON
ArrayDecoder = ph.TypedJSONDecoder[List[ph.JSONObject]]
```

Then, you simply used the parametrized `TypedJSONDecoder` in [`json.load()`](https://docs.python.org/3.9/library/json.html#json.load), as the `cls` argument (that is the class that is used to decode).
As a short-hand, **parametriezd** `TypedJSONDecoder` have `load()` and `loads()` methods, that simply wraps their `json` counterpart but use the parametrized decoder by default.

```python
# Decode a JSON string
jstring = """[
    {
        "name": "first object in the array!"
    },
    {
        "name": "second object",
        "bool-key": false,
        "nested-object": {
            "name": "a nested object"
        }
    }
]"""

array = ArrayDecoder.loads(jstring)
```

> *NOTE*
>
> You cannot use `TypedJSONDecoder` directly, it simply doesn't work. Internally, it is an Abstract Base Class, and parametrizing it dynamically creates a subclass. This is because in the `json.load` function, the decoder is provided as a class and not an instance.

# API

## Exceptions
Exceptions used in this category

### <code> TypedJSONDecodeError([JSONError](types), [JSONDecodeError](https://docs.python.org/3/library/json.html#json.JSONDecodeError)) </code>
Exception raised when types do not corresponds during JSON decoding

## Classes

### <code> TypedJSONDecoder(ABC, [JSONDecoder](https://docs.python.org/3.9/library/json.html#json.JSONDecoder)) </code>
Suclass of `JSONDecoder` that is typed. To type it, index the class with a type hint, like for actual type hint, e.g. `TypedJSONDecoder[Dict[str, Dict[str, int]]]` can decode JSON object of JSON object of int.

This is the class to pass as the `cls` argument of [`json.load()`](https://docs.python.org/3.9/library/json.html#json.load) to decode with type checking.

It has the following methods:
#### `__class_getitem__(cls, tp)`
Method to call on the base class `TypedJSONDecoder` to produce a parametrized version. This dynamically creates a class for that particular type-hint (created classes are cached).

#### `load(fp, *, cls=None, object_hook=None, parse_float=None, parse_int=None, parse_constant=None, object_pairs_hook=None, **kw)`
Overload of [`json.load()`](https://docs.python.org/3.9/library/json.html#json.load) that uses that decoder class by default.

Raises `TypedJSONDecodeError` if a type doesn't match.
Raises `JSONDecodeError` if the JSON is invalid

**NOTE**: Only use on a parametrized `TypedJSONDecoder`

#### `loads(fp, *, cls=None, object_hook=None, parse_float=None, parse_int=None, parse_constant=None, object_pairs_hook=None, **kw)`
Overload of [`json.loads()`](https://docs.python.org/3.9/library/json.html#json.loads) that uses that decoder class by default.

Raises `TypedJSONDecodeError` if a type doesn't match.
Raises `JSONDecodeError` if the JSON is invalid

**NOTE**: Only use on a parametrized `TypedJSONDecoder`