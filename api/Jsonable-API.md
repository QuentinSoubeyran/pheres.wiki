This page documents the `jsonable` API. See also the [tutorial](Jsonable-decorator).

# Exceptions

### <code>JSONableError([JSONError](Common-API))</code>
Exception raised when there is a problem with `@jsonable` (see below)

### `JAttrError(JSONableError)`
Exception raised when a attribute is incorrectly jsonized

# JSONable API

### `@jsonable`
### `@jsonable(all_attrs=True, after=None)`
### `@jsonable[T](after=None)`
### `@jsonable.Value[T](after=None)`
### `@jsonable.Array[T](after=None)`
### `@jsonable.Object[T](after=None)`

Class decorator to make a class jsonable, by adding members (see below) in-place to the class.

There are two different syntax, with and without a type parametrization. Decorator arguments are provided after the type parametrization, if any. This decorator can make **jsonable values**, **jsonable arrays**, **jsonable objects** and **jsonable classes**, depending on the form used.

The following arguments are shared between all use of the decorator:
+ `after` (`Union[str, Iterable[str]]`): name or names of forward reference . Cause the jsonable class to be modified and registered after the names have been registered with `register_forward_ref`. This allows to use ForwardRef for type-hints or jsonables created after the class in the jsonable definition.

> **Note**: The FowardRef used at the top-level of the class type-hints must be defined in the class module so that `typing.get_type_hints` can find them. For `Pheres` types, you can use `from pheres.json_types import *` to get them all.

> **Note**: Delayed jsonable are still immediately registered with `register_foward_ref`.

The `@jsonable` decorator adds the following members to the decorated class (denoted as `cls` below) in-place, if there are not already defined by the class itself (parent classes are ignored):

#### `cls.Decoder` attribute
This is a `TypedJSONDecoder` parametrized for the class. It can be used to deserialize instances of the class from JSON (see the [tutorial](Typed-JSON-decoding).

#### `cls.from_json(obj)` classmethod
This classmethod can also be used to deserialize an instance of the class. It will guess what `obj` is, and how to handle it, using the following heuristic:
+ if the passed argument has a `read` attribute, it is a file-like object
+ if it is a subclass of `str` or `bytes`, it is a string-like
+ else, it is a python object that represents a JSON

> *NOTE* since `str` object are always assumed to be string version of JSON, you cannot decode a str-jsonable value from a Python object (e.g. `"string"`). It must be a string representing a JSON string, so double-quoted (e.g. `'"string"'`)

#### `cls.to_json(self, with_defaults=False)` method, only added on jsonable classes
This method serializes an instance to a JSON object accepted by `json.dump`. Attributes which value is equal to the default are excluded, unless `with_defaults` is True.
For jsonable values, arrays or object, the decorator add a stub method that raises a `NotImplementedError`

#### `cls.conflict_with(other)` method
Test if this jsonable class conflicts with another, that is if a JSON could corresponds to both.


The different form of the decorator are documneted below. In the following descriptions, `T`, `U` etc. describe types.

---

### **jsonable value**
+ `@jsonable[T]` (if no other form fits)
+ `@jsonable.Value[T]`
Class decorated with these forms become **jsonable value**. They serialize (and deserialize) to a single JSON value. The type above in the form must be a type-hint valid for a JSON value: `None`, `bool`, `int`, `float`, `str`, or [`Union`](https://docs.python.org/3/library/typing.html#typing.Union) or [`Literal`](https://docs.python.org/3/library/typing.html#typing.Literal) thereof. In particular, [`Tuple`](https://docs.python.org/3/library/typing.html#typing.Tuple), [`List`](https://docs.python.org/3/library/typing.html#typing.List) and [`Dict`](https://docs.python.org/3/library/typing.html#typing.Dict) are not allowed (see **jsonable array** and **jsonable object**)

The class *must* implement an `__init__` method accepting the decoded json value as sole argument to be deserializable from JSON. That is, `self.__init__(value)` must be a valid signature of the class `__init__`.

Similarly, the class *must* implement a method `to_json(self) -> JSONValue` that return a python `None`, `bool`, `int`, `float` or `str` representing the class in JSON. This is because *pheres* cannot guess the value of the class, contrary to what it does with jsonable class and their attributes.

---

### **jsonable array**
+ `@jsonable[T, ...]` (with a literal ellipsis)
+ `@jsonable[T, U, (...)]` (two or more types)
+ `@jsonable[Tuple[T, ...]]` (variable-length tuple)
+ `@jsonable[Tuple[T, U, (...)]]]` (fixed length tuple)
+ `@jsonable[List[T]]`
+ `@jsonable.Array[]` (same syntax as [`Tuple`](https://docs.python.org/3/library/typing.html#typing.Tuple))

Class decorated with these forms become **jsonable array**. They serialize (and deserialize) to a JSON array. The types above must be type-hints valid for JSON.

The class *must* implement an `__init__` method accepting the decoded json values as arguments to be deserializable from JSON. That is, `self.__init__(*array)` must be a valid signature of the class `__init__`. In the case of a fixed-size jsonable array, it is possible to explicitely name each components (as in `self.__init__(a, b, c)`). For variable-length array, only the variable form of `self.__init__(*array)` can accept arbitrary-length arrays.

Similarly, the class *must* implement a method `to_json(self) -> JSONArray` that return a python `list` or `tuple` representing the class in JSON. This is because *pheres* cannot guess the value of the class, contrary to what it does with jsonable class and their attributes.

---

### **jsonable object**
+ `@jsonable[Dict[str, T]]`
+ `@jsonable.Object[T]`
Class annotated with these forms become **jsonable object**. They serialize (and deserialize) to a JSON object with an arbitrary number of key-value pairs. The types above must be type-hints valid for JSON.

The class *must* implement an `__init__` method accepting the decoded json object as argument. That is, `self.__init__(obj)` must be a valid signature of `__init__`, where `obj` is a python `dict`.

Similarly, the class *must* implement a method `to_json(self) -> Dict[str, T]` that returns a python `dict` representing the class in JSON. This is because *pheres* cannot guess the value of the class, contrary to what it does with jsonable class and their attributes.

---

### **jsonable class**
`@jsonable`
`@jsonable(all_attrs=True)`

Class annotated with these forms become **jsonable class**. The key-value pair of the class in JSON are specified with class attributes and type hints. This is similar to how the [`dataclasses`](https://docs.python.org/3/library/dataclasses.html#dataclasses) module works.

The class is searched for type-hinted attributes. If `all_attrs` is `True` in the decorator (the default), all type-hinted attributes are used. If `all_attrs` is False, only attributes type-hinted with `typing.Annotated`, where an annotation is an instance of `JSONAttr`, are used. See also below for short-hand form to provide such annotations.

The attributes found must be type-hinted with valid JSON types (see [JSON typing](JSON-typing) for supported type hints). Note that the class being created is available both as a type and as a ForwardRef (it is automatically registered as with [`register_forward_ref()`](JSON-typing) under the class' name). The attributes are then registered as the jsonized attributes of the class. Those attributes are serialized to JSON, and deserialized from JSON.

Jsonized attributes may define a default value in the class definition. The default value can be either a valid JSON, a callable without arguments, or a [`dataclasses.Field`](https://docs.python.org/3/library/dataclasses.html#dataclasses.Field) object. If it is a callable, the callable is called to get the default value when deserialiazing an instance. If it is a `Field`, the `default` or `default_factory` of the field is used as the default. To get the default value when needed, callable are called each time, and values are deep-copied. This means mutable default values are safe.

jsonized attributes behavior may be further controlled by annotating them with a `JSONAttr` instance. In particular, some attributes can be declared as *json-only*: they are only found in the JSON serialization of the instances. By default, *`Literal`s of a single value are json-only attributes*. This is intended as a quick way to solve conflicts.
json-only attributes are removed from the class' annotations and dictionary (if they have a default value).

> If the class is also a `@dataclass`, the `@jsonable` decorator must be used before the `@dataclass` decorator (it must be closer to the class definition). An error is raised if this is not the case, because the `__init__()` method generated by `@dataclass` would include json-only attributes that should not exist in python.

After all jsonized attributes have been found, and their type verified, the class is checked for conflict with all previoulsy created jsonable class. If a conflict is found (i.e., if a JSON could correspond to both class, taking into account their jsonized attributes name and types), and the new class is not a subclass of the conflicting jsonable, a `JSONableError` is raised.

The class **must** define an `__init__()` method accepting all jsonized attributes as keyword arguments. This is not checked, but used at deserialization time. `@dataclass` can automatically provide such an `__init__` method.

---



### `JSONable`
[Abstract Base Class](https://docs.python.org/3/library/abc.html) for jsonable classes. Can be used with `isinstance()` and `issubclass()` to test if an object is a jsonable class or instance.
It also provides dummy methods and attributes for methods and attributes added by `@jsonable`: if your class inherits from it, linters and type checkers will see the methods.

> **NOTE**: Inheriting from `JSONable` does *not* make your class a jsonable class. You must use the `@jsonable` decorator for that.

### `JSONAttr(key=None, json_only=MISSING)`
Class to create annotation values that mark attributes as Jsonized attributes. The annotations also provides more control over the JSONized attribute behavior:
+ `key`: changes the name of the key that corresponds to the annotated attribute in JSON. The default is the same name as in python
+ `json_only`: removes the attribute from python, but keep it in the JSON serialization. This is useful to resolve conflicts. Defaults to:
    + `True` for `Literal` of a single value
    + `False` for all other type hints

### `JAttr = Annotated[T, JSONAttr()]`
Short-hand type alias to mark an attribute as JSONized when no further customization is needed. Compatible with type-checkers.

### `jattr(T, /, **kwargs)`
Short-hand for `Annotated[T, JSONAttr(**kwargs)]`. This is a function, so the value is only available at runtime. Type-checkers might not support this kind of type-hints.



# Serialization Utilities
To serialize JSONable classes, *Pheres* provides the following utilities

### <code>JSONableEncoder([json.JSONEncoder](https://docs.python.org/3/library/json.html#json.JSONEncoder))</code>
Subclass of [`json.JSONEncoder`](https://docs.python.org/3/library/json.html#json.JSONEncoder) that supports encoding of JSONable classes through their `to_json()` method.

### `dump(obj, fp, *, skipkeys=False, ensure_ascii=True, check_circular=True, allow_nan=True, cls=JSONableEncoder, indent=None, separators=None, default=None, sort_keys=False, **kw)`
Wrapper for ['json.dump`](https://docs.python.org/3/library/json.html#json.dump) that uses `JSONableEncoder` as the default encoder.

### `dumps(obj, *, skipkeys=False, ensure_ascii=True, check_circular=True, allow_nan=True, cls=JSONableEncoder, indent=None, separators=None, default=None, sort_keys=False, **kw)`
Wrapper for [json.dumps'](https://docs.python.org/3/library/json.html#json.dumps) that uses `JSONableEncoder` as the default encoder.


# Deserializing utilities
To deserialize JSONable classes, *Pheres* provides the following utilities

### `jsonable_hook(obj: dict) -> Union[dict, JSONable]`
Object hook for [`json.load`](https://docs.python.org/3/library/json.html#json.load) that discovers all serialized instances of **jsonable object** in the JSON and replace the dictionary by an instance of the Jsonable class. This works wherever the instance is in the JSON.
This does *not* find jsonable value or arrays.

> **NOTE**: This is the reason why Jsonable class are not allowed to conflict: the function must be able to find at most *one* Jsonable class that could fit

### `load(fp, *, cls=None, object_hook=jsonable_hook, parse_float=None, parse_int=None, parse_constant=None, object_pairs_hook=None, **kw)`
Wrapper for [`json.load`](https://docs.python.org/3/library/json.html#json.load) that uses `jsonable_hook` as the default `object_hook`.

### `loads(s, *, cls=None, object_hook=None, parse_float=None, parse_int=None, parse_constant=None, object_pairs_hook=None, **kw)`
Wrapper for [`json.loads`](https://docs.python.org/3/library/json.html#json.loads) that uses `jsonable_hook` as the default `object_hook`.