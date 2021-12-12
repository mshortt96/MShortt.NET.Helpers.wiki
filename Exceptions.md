Namespace: `MShortt.NET.Helpers.Exceptions`

# NullEmptyWhiteSpaceException
An `Exception` that can be thrown when a `string` is `null`, empty or just white space. Inherits `System.ArgumentException`.

## Constructors
`NullEmptyWhiteSpaceException([string paramName = null], [Exception innerException = null])`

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