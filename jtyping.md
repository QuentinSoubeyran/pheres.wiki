This page documents utilities for typing and type-checkin JSON

# API

## Exceptions
The following exceptions are defined

### <pre>JSONTypeError([JSONError](generic))</pre>
Error raised when there is a problem with types in Pheres, for instance when a value is not proper JSON


### <pre>TypeHintError([JSONError](generic))</pre>
Error raised when a type-hint is not a valid type-hint for JSON


### <pre>CycleError([JSONError](generic))</pre>
Error raised when a value or type-hint has cyclic references and that is not allowed in the context




## Type utilities

### <pre>typeof(obj: [JSONType](types) -> </pre> [`JSONValue`](types), [`JSONArray`](types) or [`JSONObject`](types)
Return the type of a JSON object in python. This function return the actual type-hint object, so compare using the `is` operator.

Raises `JSONTypeError` if the object is not a valid JSON type

**NOTE**: the test is shallow on container (`tuple`, `list` or `dict`). This function will *not* test that the contained values are valid JSON. Use `is_json` if you need to check that

