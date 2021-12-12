Namespace: `MShortt.NET.Helpers.Exceptions`

# NullEmptyWhiteSpaceException

`NullEmptyWhiteSpaceException([string paramName = null], [Exception innerException = null])`

An `Exception` that can be thrown when a `string` is `null`, empty or just white space. Inherits `System.ArgumentException`.

## Example

```
if(personName == string.Empty)
     throw new NullEmptyWhiteSpaceException(nameof(personName));
```

Result:
```
Run-time exception (line 10): String cannot be null, empty or white space.
Parameter name: personName
```