Namespace: `MShortt.NET.Helpers.Extensions`.

# Booleans

## ToUserFriendlyString

`string ToUserFriendlyString`

Returns a "Yes" or "No" `string` depending on whether the `bool` is true or false, respectively.

### Example

```
bool value = true;
Console.WriteLine(value.ToUserFriendlyString());
```

Result:

`Yes`

# Nullables

## IsNotNullAndHasValue

`bool IsNotNullAndHasValue`

Evaluates if the `Nullable` is not `null` and has the specified value. <b>The `Nullable` will be boxed by this call</b>.

### Example

```
public void DoSomething(int? number)
{
     if(number.IsNotNullAndHasValue(100))
          Console.WriteLine("Yay!");
     else
          Console.WriteLine("Oh No!");
}
```

```
DoSomething(null);
DoSomething(30);
DoSomething(100);
```

Result:

`Oh No!`
<br/>
`Oh No!`
<br/>
`Yay!`

# Strings

## TrimIfNotNullOrEmpty

`string TrimIfNotNullOrEmpty(params char[] trimchars)`

Trims all leading and trailing white space characters from the `string` if it is not `null` or empty. If character arguments are provided, leading and trailing occurrences of these `char`s will be trimmed instead.

### Example

```
string a = "  Hello World  ";
Console.WriteLine(a.TrimIfNotNullOrEmpty());

string b = "abcHelloWorldabc";
Console.WriteLine(a.TrimIfNotNullOrEmpty('a', 'b'));

//Will not throw a NullArgumentException.
string c = null;
Console.WriteLine(c.TrimIfNotNullOrEmpty());
```

Result:

`Hello World`
<br/>
`cHello Worldc`

## RemoveRedundantSpacing

`string RemoveRedundantSpacing`

Trims all leading and trailing white space characters from the `string`, and replaces instances of double spacing, triple spacing, etc. with a single space.

### Example

```
string value = "     Hello    World     ";
Console.WriteLine(value.RemoveRedundantSpacing());
```

Result:

`Hello World`

# IEnumerable\<T>

## IsNullOrEmpty

`bool IsNullOrEmpty<T>`

Indicates whether the specified collection is `null` or contains no elements.

### Example

```
IEnumerable<int> collection = null;
Console.WriteLine(collection.IsNullOrEmpty());

IEnumerable<int> collectionTwo = new List<int>();
Console.WriteLine(collectionTwo.IsNullOrEmpty());
```

Result:

`True`
<br/>
`True`

## GetFinalIndexNumber

`int GetFinalIndexNumber<T>`

Gets the zero-based index number of the last element in the collection, or -1 if the collection is empty.

### Example

```
IEnumerable<int> collection = new List<int>();
Console.WriteLine(collection.GetFinalIndexNumber());

IEnumerable<int> collectionTwo = new List<int>() { 1, 2, 3 };
Console.WriteLine(collectionTwo.GetFinalIndexNumber());
```

Result:

`-1`
<br/>
`2`

## ToObservableCollection

`ObservableCollection<T> IsNullOrEmpty<T>`

Creates a new `ObservableCollection` reference from the collection.

### Example

```
IEnumerable<int> collection = new List<int>() { 1, 2, 3 };
ObservableCollection observable = collection.ToObservableCollection();
```

## GetTotalPages

`long GetTotalPages<T>(int resultsPerPage)`

Gets the total number of pages for paginating this collection, based on the specified maximum results per page.

### Example

```
IEnumerable<int> collection = new List<int>() { 1, 2, 3 };
Console.WriteLine(collection.GetTotalPages(2));
```

Result:

`2`

## GetPage

`IEnumerable<T> GetPage<T>(int page, int resultsPerPage)`

Gets the elements in the collection pertaining to the specified page number and maximum results per page.

### Exceptions
* `ArgumentException`: `page` was less than 1.

### Example

```
IEnumerable<int> collection = new List<int>() { 1, 2, 3 };
foreach(int number in collection.GetPage(1, 2))
     Console.WriteLine(number);
```

Result:

`1`
<br/>
`2`