Namespace: `MShortt.NET.Helpers.Data`.

# Pagination (v2.0.0 >=)

`Pagination(int page, int resultsPerPage)`

`Pagination` is a simple class designed to encapsulate the data and validation surrounding paging operations. Because it is a class and not a struct, you can use a `null` reference to convey optional pagination in method arguments, and create subclasses for more specialized implementations if needsbe.

The class contains two `int` properties, `Page` and `ResultsPerPage`. Both properties, either through assignment or object construction, must be given values that are greater than zero otherwise an `ArgumentOutOfRangeException` will be thrown. The parameterless constructor initializes an object with both properties set to 1.

A tuple of two int values (`ValueTuple<int, int>` or `(int, int)`) can implicitly cast to the class, with the two values undergoing the same validation mentioned above.

### Example

```
int pageNumber = 5;
int resultsPerPage = 10;
Pagination paginationData = new(pageNumber, resultsPerPage);

//A database query method that has its pagination parameters encapsulated in a Pagination object
var queryResult = await GetUsersFromDatabase(paginationData);
```

## GetTotalPages

`static int GetTotalPages(int totalItems, int itemsPerPage)`

Gets the total number of pages based on the specified item count and maximum results per page.

### Exceptions
* `ArgumentOutOfRangeException`: `totalItems` was less than 0 or `itemsPerPage` was less than 1.


### Example

```
IEnumerable<int> collection = new List<int>() { 1, 2, 3 };
int totalPages = Pagination.GetTotalPages(collection.Count(), 2);

Console.WriteLine(totalPages);
```

Result:

`2`