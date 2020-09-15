This page documents utilities for typing and type-checking JSON.

# Types

*Pheres* uses type hints (see [PEP 484](https://www.python.org/dev/peps/pep-0484), [PEP 526](https://www.python.org/dev/peps/pep-0526/) and [PEP 586](https://www.python.org/dev/peps/pep-0586/), as well as the [typing](https://docs.python.org/3/library/typing.html) module) to specify types. When *Pheres* needs to know the type of a value, it asks for a type hint.

In particular, type hints are used to specify the expected types of values read from JSON (e.g. in `typecheck()`, [`TypedJSONDecoder`](TypedJSONDecoder) and in the [Jsonable API](Jsonable-API)). As very few python types are valid in JSON, only the following types are supported:

+ `None` (`NoneType`), `bool`, `int`, `float`, `str`
+ <code>[Literal](https://docs.python.org/3/library/typing.html#typing.Literal)[]</code> of `bool`, `int` or `str`
+ <code>[Tuple](https://docs.python.org/3/library/typing.html#typing.Tuple)[]</code> of valid JSON types, both variable-length and fixed length
+ <code>[List](https://docs.python.org/3/library/typing.html#typing.List)[]</code> of valid JSON types
+ <code>[Dict](https://docs.python.org/3/library/typing.html#typing.Dict)[str, T]</code> of valid JSON types. Note that the keys' type *must* be `str`
+ Any class decorated with [`@jsonable`](Jsonable-API)

If you want to [Forward References](https://docs.python.org/3/library/typing.html#typing.ForwardRef) in *Pheres* (i.e. use strings in place of type hints), you *must* register the type in Pheres using the `register_foward_ref()` function. Note that jsonable classes are automatically registered upon creation.

This is a technical limitation: to resolve forward references, the code needs the scope (technically, the `locals` and `globals` namespaces) in which to resolve the foward reference. However, type hint objects do not store a reference to the scope they were created in, so the resolution cannot be done automatically. You must provide the resolution manually.

> If you have a solution to that, feel free to submit it !

> **NOTE**
> [`JSONType`](JSON-typing) and [`JSONable`](Jsonable-API) are already registered under their name

# Type Aliases

*Pheres* defines the following type aliases

### <code>JSONValue = [Union](https://docs.python.org/3/library/typing.html#typing.Union)[None, bool, int, float, str]</code>
Type for simple JSON values


### <code>JSONArray = [Union](https://docs.python.org/3/library/typing.html#typing.Union)[[Tuple](https://docs.python.org/3/library/typing.html#typing.Tuple)[JSONType, ...], [List](https://docs.python.org/3/library/typing.html#typing.List)[JSONType]]</code>
Type for arrays in JSON. Supports both ython's `list` and `tuple`


### <code>JSONObject = [Union](https://docs.python.org/3/library/typing.html#typing.Union)[[Dict](https://docs.python.org/3/library/typing.html#typing.Dict)[str, JSONType], [JSONable](JSONable)]</code>
Type of JSON object in Python. Supports subclasses of `JSONable`, including virtual subclasses registered with `@jsonize`


### <code>JSONType = [Union](https://docs.python.org/3/library/typing.html#typing.Union)[JSONValue, JSONArray, JSONObject]</code>
Type for anything that is valid JSON


### <code>JSONLiteral = [Union](https://docs.python.org/3/library/typing.html#typing.Union)[bool, int, str]</code>
Types that are allowed inside a `Literal[]` in *Pheres*. Note that `NoneType` is not allowed, since `Literal[NoneType]` is equivalent to `NoneType`.

# Exceptions


### <code>JSONTypeError([JSONError](generic))</code>
Error raised when there is a problem with types in Pheres, for instance when a value is not proper JSON

Attributes:
 + `obj` the python object that triggered the error
 + `message` an explanation of the error 

### <code>TypeHintError([JSONError](generic))</code>
Error raised when a type-hint is not a valid type-hint for JSON

Attributes:
+ `type_hint` the type hint that triggered the error
+ `message` an explanation of the error


### <code>CycleError([JSONError](generic))</code>
Error raised when a value or type-hint has cyclic references and that is not allowed in the context

Attributes:
+ `obj` the object that triggered the error
+ `cycle` the cycle that was detected
+ `message` an explanation of the error

### <code>ForwardRefConflictError([JSONError](generic))</code>
Error raised when registering a ForwardRef causes a conflict

Attributes:
+ `name` name under which the registration was attempted
+ `type_` type hint already registered under `name`
+ `new_type` type that was attempting registration under `name`
+ `message` explanation of the error

# Foward Reference registration

### <code>register_forward_ref(name: str, type_: TypeHint)</code>
Register a forward reference for use in Pheres code. The `name` is the string that replaces the type, and `type_` is the corresponding type.

Raises `ForwardRefConflictError` if the name is already used

# Type utilities
Utilities to retrieve and verify the types of JSON values

### <code>typeof(obj: JSONType) -> </code>`JSONValue`, `JSONArray` or `JSONObject`</code>
Return the type of a JSON object in python. This function return the actual type-hint object, so compare using the `is` operator.

Raises `JSONTypeError` if the object is not a valid JSON type.

**NOTE**: On containers (`tuple`, `list` or `dict`), the test is shallow . This function will *not* test that the contained values are valid JSON. Use `is_json()` if you need to check that



### <code>is_json(obj: JSONType) -> bool </code>
Test if the passed value is a valid JSON. Recursively test containers to assert that all values are valid.

Raises `CycleError` if the object contain circular references, as this is not allowed in JSON.



### <code>is_number(obj: JSONType) -> bool </code>
Test if the value is a JSON number.



### <code>is_value(obj: JSONType) -> bool </code>
Test if the value is a JSON value. Equivalent to `typeof(obj) is JSONValue`, catches `JSONTypeError`


### <code>is_array(obj: JSONType) -> bool </code>
Test if the value is a JSON array. The test is shallow (values inside the array are not tested). Equivalent to `typeof(obj) is JSONArray`, catches `JSONTypeError`


### <code>is_object(obj: JSONType) -> bool </code>
Test if the value is a JSON object. The test is shallow (values inside the dictionary are not tested). Equivalent to `typeof(obj) is JSONObject`, catches `JSONTypeError`



### <code> typecheck(value: JSONType, tp: [TypeHint](Common-API)) -> bool </code>
Test if a JSON matches a JSON type hint.

Raises `TypeHintError` if the type hint is not a valid JSON type hint.
May raises `JSONError` if there is a bug in the handling of type hints


# Type hint utilities
Those functions process type hint object.

Recursive type hints and nested type hints are supported. For instance, `JSONObject` is recursive.

### <code> normalize_json_tp(tp: [TypeHint](Common-API)) -> TypeHint </code>
Normalize a JSON type hint to its preferred forms. Variable length `Tuple[T, ...]` are converted to `List[T]`, `Literal`s are merged when possible.

Raises `TypeHintError` if the type hint is invalid for JSON



### <code> is_json_type_hint(tp: [TypeHint](Common-API)) -> TypeHint </code>
Test if a type hint is valid in JSON context. Implemented by calling `normalize_json_tp()` and catching `TypeHintError`.



### <code> have_common_value(ltp: [TypeHint](Common-API), rtp: [TypeHint](Common-API)) -> bool </code>
Test if two JSON type hint share a common value, i.e. if there exists a value that satisfy both type hints.