Generic definitions in Pheres

# API

## Exceptions

### `JSONError(Exception)`
This is the base exception in Pheres. All exception are subclasses of this exception.

***NOTE***: `JSONError` is never raised in normal cases. It *may* be raised when a bug is encountered. If you see this execption being raised, please report it.