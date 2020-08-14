Types that are defined by Pheres

### `JSONValue = Union[None, bool, int, float, str]`
Type for simple JSON values

### `JSONArray = Union[Tuple["JSONType", ...], List["JSONType"]]`
Type for arrays in JSON. Supports both ython's `list` and `tuple`

### `JSONObject = Union[Dict[str, "JSONType"], "JSONable"]`
Type of JSON object in Python. Supports subclasses of `JSONable`, including virtual subclasses registered with `@jsonize`

### `JSONType = Union[JSONValue, JSONArray, JSONObject]`
Type for anything that is valid JSON

### `JSONLiteral = Union[bool, int, str]`
Types that are allowed inside a `Literal[]` on Pheres. Note that `NoneType` is not supported

