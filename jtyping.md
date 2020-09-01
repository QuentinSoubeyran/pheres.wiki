This page documents utilities for typing and type-checking JSON

# API

## Supported Types
Many part of  Pheres use type-hints (for instance, `typecheck()` below, `TypedJSONDecoder`, the `JSONable` interface ...). Type hint that are considered valid in a JSON context are:

+ `None` (`NoneType`), `bool`, `int`, `float`, `str`
+ `Literal[]` of `bool`, `int` or `str`
+ `Tuple[]` of valid JSON types, both variable-length and fixed length
+ `List[]` of valid JSON types
+ `Dict[str, T]` of valid JSON types. Note that the keys' type *must* be `str`
+ Any subclass or virtual subclass of `JSONable`

If you want to use strings as type hint, i.e. Forward References, you *must* register the type in Pheres using `register_foward_ref()` below. Note that JSONable classes are automatically registered upon creation.

This is a technical limitation: to resolve forward references, the code needs the scope (technically, the `locals` and the `globals` variables) to resolve the foward reference in. However, type hint objects do not store a reference to the scope they were created in, so you must do the resolution manually.

> We are looking for a solution to that. If you have one, we are interested

Note that [`JSONType`](types) and [`JSONable`](jsonize) are already registered. 

### `register_forward_ref(name: str, type_: TypeHint)`
Register a forward reference for use in Pheres code. The `name` is the string that replaces the type, and `type_` is the corresponding type.

Raises `ForwardRefConflictError` if the name is already used

## Exceptions
Exceptions used in this category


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


## Type utilities
Those utilities provide introspection into the type of JSON object in python, as well as a typechecking utility.

### <code>typeof(obj: [JSONType](types)) -> </code>[`JSONValue`](types), [`JSONArray`](types) or [`JSONObject`](types)</code>
Return the type of a JSON object in python. This function return the actual type-hint object, so compare using the `is` operator.

Raises `JSONTypeError` if the object is not a valid JSON type.

**NOTE**: the test is shallow on containers (`tuple`, `list` or `dict`). This function will *not* test that the contained values are valid JSON. Use `is_json()` if you need to check that



### <code>is_json(obj: [JSONType](types)) -> bool </code>
Test if the passed value is a valid JSON. Recursively test containers to assert that all values are valid.

Raises `CycleError` if the object contain circular references, as this is not allowed in JSON.



### <code>is_number(obj: [JSONType](types)) -> bool </code>
Test if the value is a JSON number.



### <code>is_value(obj: [JSONType](types)) -> bool </code>
Test if the value is a JSON value. Equivalent to `typeof(obj) is JSONValue`


### <code>is_array(obj: [JSONType](types)) -> bool </code>
Test if the value is a JSON array. The test is shallow (values inside the array are not tested). Equivalent to `typeof(obj) is JSONArray`


### <code>is_object(obj: [JSONType](types)) -> bool </code>
Test if the value is a JSON object. The test is shallow (values inside the dictionary are not tested). Equivalent to `typeof(obj) is JSONObject`



### <code> typecheck(value: [JSONType](types), tp: TypeHint) -> bool </code>
Test if a JSON matches a JSON type hint.

Raises `TypeHintError` if the type hint is not a valid JSON type hint.
May raises `JSONError` if there is a bug in the handling of type hints


## Type hint utilities
Those functions process type hint object.

Recursive type hints and nested type hints are supported. For instance, `JSONObject` is recursive.

### <code> normalize_json_tp(tp: TypeHint) -> TypeHint </code>
Normalize a JSON type hint to its preferred forms. Variable length `Tuple[T, ...]` are converted to `List[T]`, `Literal`s are merged when possible.

Raises `TypeHintError` if the type hint is invalid for JSON



### <code> is_json_type_hint(tp: TypeHint) -> TypeHint </code>
Test if a type hint is valid in JSON context. Implemented by calling `normalize_json_tp()` and catching `TypeHintError`.



### <code> have_common_value(ltp: TypeHint, rtp: TypeHint) -> bool </code>
Test if two JSON type hint share a common value, i.e. if there exists a value that satisfy both type hints.