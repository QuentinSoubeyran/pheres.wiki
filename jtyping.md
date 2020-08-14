This page documents utilities for typing and type-checkin JSON

# API

## Exceptions
The following exceptions are defined

### <pre>JSONTypeError([JSONError](generic#jsonerrorexception))</pre>
Error raised when there is a problem with types in Pheres, for instance when a value is not proper JSON

<br/>
### <pre>TypeHintError([JSONError](generic#jsonerrorexception))</pre>
Error raised when a type-hint is not a valid type-hint for JSON

<br/>
### <pre>CycleError([JSONError](generic#jsonerrorexception))</pre>
Error raised when a value or type-hint has cyclic references and that is not allowed in the context

## Functions

