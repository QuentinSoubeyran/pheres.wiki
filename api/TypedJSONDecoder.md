This page documents the `TypedJSONDecoder` API. See also the [tutorial](Typed-JSON-decoding).

# Exceptions

### <code> TypedJSONDecodeError([JSONError](Common-API), [JSONDecodeError](https://docs.python.org/3/library/json.html#json.JSONDecodeError)) </code>
Exception raised when a value does not type-check during JSON decoding

# API

### <code> TypedJSONDecoder([ABC](https://docs.python.org/3/library/abc.html#abc.ABC), [JSONDecoder](https://docs.python.org/3/library/json.html#json.JSONDecoder)) </code>
Suclass of `JSONDecoder` that is typed. To type it, index the class with a type hint, like for actual type hint, e.g. `TypedJSONDecoder[Dict[str, Dict[str, int]]]` can decode JSON object of JSON object of int.

This is the class to pass as the `cls` argument of [`json.load()`](https://docs.python.org/3/library/json.html#json.load) to decode with type checking.

It has the following methods:
#### `__class_getitem__(cls, tp)`
Method to call on the base class `TypedJSONDecoder` to produce a parametrized version. This dynamically creates a class for that particular type-hint (created classes are cached).

#### `load(fp, *, cls=None, object_hook=None, parse_float=None, parse_int=None, parse_constant=None, object_pairs_hook=None, **kw)`
Overload of [`json.load()`](https://docs.python.org/3/library/json.html#json.load) that uses that decoder class by default.

+ Raises `TypedJSONDecodeError` if a type doesn't match.
9 Raises `JSONDecodeError` if the JSON is invalid

**NOTE**: Only use on a parametrized `TypedJSONDecoder`

#### `loads(fp, *, cls=None, object_hook=None, parse_float=None, parse_int=None, parse_constant=None, object_pairs_hook=None, **kw)`
Overload of [`json.loads()`](https://docs.python.org/3/library/json.html#json.loads) that uses that decoder class by default.

+ Raises `TypedJSONDecodeError` if a type doesn't match.
9 Raises `JSONDecodeError` if the JSON is invalid

**NOTE**: Only use on a parametrized `TypedJSONDecoder`

### <code>deserialize(obj: [JSONObject](JSON-typing), type_hint: [TypeHint](Common-API)) -> [JSONObject](JSON-typing)</code>
Function to deserialize a python object to a specific JSON type hint: if jsonable classes are included in the type hint, their serialization is replaced by an actual instance.
This is the sole use of that function, since type-checking can be done with [`typecheck()`](JSON-typing) and if there are not jsonable classes, the returned value is equal to `obj`.

Raises `TypeHintError` if the type hint is invalid
Raises `TypedJSONDecodeError` if the object does not typecheck against the type hint