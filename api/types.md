Types that are defined by Pheres

### `TypeHint = Union[type, type(Union), type(Type), type(List)]`
Type of a type hint. It can be a class, or an instance of the special class in the `typing` builtin module

### `JSONValue = Union[None, bool, int, float, str]`
Type for simple JSON values


### `JSONArray = Union[Tuple[JSONType, ...], List[JSONType]]`
Type for arrays in JSON. Supports both ython's `list` and `tuple`


### `JSONObject = Union[Dict[str, JSONType], JSONable]`
Type of JSON object in Python. Supports subclasses of `JSONable`, including virtual subclasses registered with `@jsonize`


### `JSONType = Union[JSONValue, JSONArray, JSONObject]`
Type for anything that is valid JSON


### `JSONLiteral = Union[bool, int, str]`
Types that are allowed inside a `Literal[]` on Pheres. Note that `NoneType` is not supported


### `FlatKey = Tuple[Union[int, str], ...]`
Type of the keys of a flattened JSON (see [`flatten()`]())


### `FlatJSON = Dict[FlatKey, JSONValue]`
Flattened JSON. All recursive keys have been combine in a tuple, and only a single-level mapping remains, from flat keys to actual values.