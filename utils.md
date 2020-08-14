This page documents various utilities found in Pheres

# API

### <code>flatten(obj: [JSONObject](types#JSONObject)) -> FlatJSON</code>

Flattens a JSON object: array indexes and objects keys are flatten to a tuple, so that the returned value is a mapping from a flattened key (a tuple of string or integer) to JSON values.

+ `obj` the JSON object to flatten