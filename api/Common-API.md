This page documents the common part of the API.

# Type Aliases

### <code>TypeHint = [Union](https://docs.python.org/3/library/typing.html#typing.Union)[type, type([Union](https://docs.python.org/3/library/typing.html#typing.Union)), type([Type](https://docs.python.org/3/library/typing.html#typing.Type)), type([List](https://docs.python.org/3/library/typing.html#typing.List))]</code>
Type of a type hint. It can be a class, or an instance of the special classes found in the `typing` builtin module, such as `Union` or `Literal`.

# Exceptions

### `JSONError(Exception)`
This is the base exception in Pheres. All exception are subclasses of this exception.

***NOTE***: `JSONError` is never raised in normal cases. It *may* be raised when a bug is encountered. If you see this execption being raised, please report it.