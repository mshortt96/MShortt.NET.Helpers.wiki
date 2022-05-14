Namespace: `MShortt.NET.Helpers.Exceptions`

# NullEmptyException (v3.0.0 >=)

`NullEmptyException([string paramName = null], [Exception innerException = null])`

An `Exception` that can be thrown when a string or collection argument is null or empty. Inherits `System.ArgumentException`.

## Example

```
if(people == null || !people.Any())
     throw new NullEmptyException(nameof(people));
```

Result:
```
Run-time exception (line 10): Cannot be null or empty.
Parameter name: people
```

# NullEmptyWhiteSpaceException

`NullEmptyWhiteSpaceException([string paramName = null], [Exception innerException = null])`

An `Exception` that can be thrown when a `string` argument is `null`, empty or just white space. Inherits `System.ArgumentException`.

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

# NoResultsException (v2.0.0 >=)

`NoResultsException()`

An `Exception` that can be thrown when a data query yields no results.

## Example

```
IEnumerable<User> allUsers = await GetAllUsers();

IEnumerable<User> usersOverThirty = allUsers.Where(user => user.Age > 30)
if(usersOverThirty.Count() == 0)
     throw new NoResultsException();
```

Result:
```
Run-time exception (line 10): The operation did not yield any results.
```

# MultipleResultsException (v2.0.0 >=)

`MultipleResultsException()`

An `Exception` that can be thrown when a data query expecting a single result yields more than one.

## Example

```
IEnumerable<User> allUsers = await GetAllUsers();

User signedInUserData = allUsers.Where(user => user.Id == signedInUserId)
if(signedInUserData.Count() > 1)
     throw new MultipleResultsException();
```

Result:
```
Run-time exception (line 10): The operation yielded more than one result.
```