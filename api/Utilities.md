This page documents various utilities to work with JSON.

# Type Aliases

### <code>FlatKey = [Tuple](https://docs.python.org/3/library/typing.html#typing.Tuple)[[Union](https://docs.python.org/3/library/typing.html#typing.Union)[int, str], ...]</code>
Type of the keys of a flattened JSON (see [`flatten()`]())


### <code>FlatJSON = [Dict](https://docs.python.org/3/library/typing.html#typing.Dict)[FlatKey, [JSONValue](JSON-typing)]</code>
Flattened JSON. All recursive keys have been combine in a tuple, and only a single-level mapping remains, from flat keys to actual values.

# Exceptions

### <code>JSONKeyError([JSONError](Common-API))</code>
Raised when a key is not found on a JSON object or array

Attributes:
+ `obj` object that is missing the key
+ `key` the missing key
+ `message` explanation of the error


# Funtions

### <code>flatten(obj: [JSONObject](JSON-typing)) -> FlatJSON</code>

Flattens a JSON object: array indexes and objects keys are flatten to a tuple, so that the returned value is a mapping from a flattened key (a tuple of string or integer) to JSON values.

May raise `JSONError` if there is a bug in the code

### <code>expand(flat_json: FlatJSON, *, array_as_dict=False, sort=True) -> [JSONObject](JSON-typing)</code>
The reverse operation of `flatten()`. It expands back a flattened JSON to nested arrays and objects. 

+ `array_as_dict`: restores arrays as dictionary from `int` to [`JSONType`](JSON-typing). This makes the return value not really a JSON
+ `sort`: sort the keys in returned dictionaries

Raises `ValueError` when there is a problem with the flat keys (e.g., a sub-keys should be an object and an array at the same time)


### <code>compact(obj: [JSONObject](JSON-typing), *, sep="/") -> [JSONObject](JSON-typing)</code>
Merges up the object that have a single key-value pair, into the parent key-value. Uses `sep` as a string separator to merge keys.

Example:
```python
import pheres as ph

d = {
    "parent_key": {
        {
            "single_key": 0
        }
    },
    "other_key": True
}

assert ph.compact(d) == {"parent_key/single_key": 0, "other_key": True}
```


### <code>get(obj: [Union](https://docs.python.org/3/library/typing.html#typing.Union)[[JSONArray](JSON-typing), [JSONObject](JSON-typing)], key: [Union](https://docs.python.org/3/library/typing.html#typing.Union)[int, str, FlatKey], default = Ellipsis) -> [JSONType](JSON-typing)
Retrieve a nested value in a JSON object or arrays. Can navigates several nested objects at once.

If the key is not found, `default` is returned is specified, otherwise `JSONKeyError` is raised



### <code>has(obj: [Union](https://docs.python.org/3/library/typing.html#typing.Union)[[JSONArray](JSON-typing), [JSONObject](JSON-typing)], key: [Union](https://docs.python.org/3/library/typing.html#typing.Union)[int, str, FlatKey]) -> bool </code>
Test if a JSON object or array containes a (nested) key. Implemented by calling `get()` and catching `JSONKeyError`


### <code>set(obj: [Union](https://docs.python.org/3/library/typing.html#typing.Union)[[JSONArray](JSON-typing), [JSONObject](JSON-typing)], key: [Union](https://docs.python.org/3/library/typing.html#typing.Union)[int, str, FlatKey], value: [JSONObject](JSON-typing)) -> None
Set the key in the JSON array or object. If multiple nested object or array do not exists, `set()` does creates them