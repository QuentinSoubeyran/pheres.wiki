This page documents various utilities found in Pheres

# API

## Exceptions
Exceptions used by this category

### <code>JSONKeyError([JSONError](generic))</code>
Raised when a key is not found on a JSON object or JSON array

Attributes:
+ `obj` object that is missing the key
+ `key` the missing key
+ `message` explanation of the error


## Funtions

### <code>flatten(obj: [JSONObject](types#JSONObject)) -> [FlatJSON](types)</code>

Flattens a JSON object: array indexes and objects keys are flatten to a tuple, so that the returned value is a mapping from a flattened key (a tuple of string or integer) to JSON values.

May raise `JSONError` if there is a bug in the code

### <code>expand(flat_json: [FlatJSON](types), *, array_as_dict=False, sort=True) -> [JSONObject](types)</code>
The reverse operation of `flatten()`. It expands back a flattened JSON to nested arrays and objects. 

+ `array_as_dict`: restores arrays as dictionary from `int` to [`JSONType`](types). This makes the return value not really a JSON
+ `sort`: sort the keys in returned dictionaries

Raises `ValueError` when there is a problem with the flat keys (e.g., a sub-keys should be an object and an array at the same time)


### <code>compact(obj: [JSONObject](types), *, sep="/") -> [JSONObject](types)</code>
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


### <code>get(obj: Union[[JSONArray](types), [JSONObject](types)], key: Union[int, str, [FlatKey](types)], default = Ellipsis) -> [JSONType](types)
Retrieve a nested value in a JSON object or arrays. Can navigates several nested objects at once.

If the key is not found, `default` is returned is specified, otherwise `JSONKeyError` is raised



### <code>has(get(obj: Union[[JSONArray](types), [JSONObject](types)], key: Union[int, str, [FlatKey](types)]) -> bool </code>
Test if a JSON object or array containes a (nested) key. Implemented by calling `get()` and catching `JSONKeyError`


### <code>set(obj: Union[[JSONArray](types), [JSONObject](types)], key: Union[int, str, [FlatKey](types)], value: [JSONObject](types)) -> None
Set the key in the JSON array or object. If multiple nested object or array do not exists, `set()` does creates them