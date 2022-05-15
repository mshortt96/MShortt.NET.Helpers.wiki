Namespace: `MShortt.NET.Helpers.Extensions`.

# Booleans

## ToUserFriendlyString

`static string ToUserFriendlyString`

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

`static bool IsNotNullAndHasValue`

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

`static string TrimIfNotNullOrEmpty(params char[] trimchars)`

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

`static string RemoveRedundantSpacing`

Trims all leading and trailing white space characters from the `string`, and replaces instances of double spacing, triple spacing, etc. with a single space.

### Example

```
string value = "     Hello    World     ";
Console.WriteLine(value.RemoveRedundantSpacing());
```

Result:

`Hello World`

# IEnumerable\<T>

## Except (v3.0.0 >=)

`static bool Except<T>(T itemToExclude, [IEqualityComparer<T> equalityComparer = null])`

Returns a new collection with all instances of the given item removed. If no `IEqualityComparer<T>` is provided, equality checking will default to being either value-based or reference-based depending on the `Type`.

### Example

```
IEnumerable<int> collection = new int[] { 1, 2, 3 };
IEnumerable<int> anotherCollection = collection.Except(1);

foreach(int number in anotherCollection)
     Console.WriteLine(number);
```

Result:

`2`
<br/>
`3`

## IsNullOrEmpty

`static bool IsNullOrEmpty<T>`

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

## IsNotNullAndHasAny (v2.0.0 >=)

`static bool IsNotNullAndHasAny<T>([Func<T, bool> predicate = null])`

The basic functionality of this extension is the inverse of `IsNullOrEmpty`, indicating whether the specified collection is not `null` and contains at least one element. A predicate may be provided to instead check if the collection is not `null` and contains at least one element that matches a condition.

### Example

```
IEnumerable<int> collection = null;
Console.WriteLine(collection.IsNotNullAndHasAny());

IEnumerable<int> collectionTwo = new List<int>();
Console.WriteLine(collectionTwo.IsNotNullAndHasAny());

IEnumerable<int> collectionThree = new List<int>() { 1, 2, 3 };
Console.WriteLine(collectionThree.IsNotNullAndHasAny(number => number > 2));
```

Result:

`False`
<br/>
`False`
<br/>
`True`

## GetFinalIndexNumber

`static int GetFinalIndexNumber<T>`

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

`static ObservableCollection<T> IsNullOrEmpty<T>`

Creates a new `ObservableCollection` reference from the collection.

### Example

```
IEnumerable<int> collection = new List<int>() { 1, 2, 3 };
ObservableCollection observable = collection.ToObservableCollection();
```

## GetTotalPages

`static int GetTotalPages<T>(int resultsPerPage)`

Gets the total number of pages for paginating this collection, based on the specified maximum results per page.

### Exceptions
* `ArgumentOutOfRangeException`: `resultsPerPage` was less than 1.

### Example

```
IEnumerable<int> collection = new List<int>() { 1, 2, 3 };
Console.WriteLine(collection.GetTotalPages(2));
```

Result:

`2`

## GetPage

`static IEnumerable<T> GetPage<T>(int page, int resultsPerPage)`
<br/>
`static IEnumerable<T> GetPage<T>(Pagination pagination)` (v2.0.0 >=)

Gets the elements in the collection pertaining to the specified page number and maximum results per page. From v2.0.0 onwards, an overload exists that allows these parameters to be passed via a [Pagination](https://github.com/mshortt96/MShortt.NET.Helpers/wiki/Data#Pagination-v200-) object.

### Exceptions
* `ArgumentOutOfRangeException`: `page` or `resultsPerPage` was less than 1.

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

# Types

## IsConcreteClass (v2.0.0 >=)

`static bool IsConcreteClass`

Indicates if the `Type` is a concrete class; that is, a class that is not marked as `abstract`.

### Example

```
public class MyConcreteClass { }
public abstract class MyAbstractClass { }
public interface MyInterface { }

Console.WriteLine(typeof(MyConcreteClass).IsConcreteClass());
Console.WriteLine(typeof(MyAbstractClass).IsConcreteClass());
Console.WriteLine(typeof(MyInterface).IsConcreteClass());
```

Result:

`true`
<br/>
`false`
<br/>
`false`

## GetInheritanceTree (v3.0.0 >=)

`static IEnumerable<Type> GetInheritanceTree([bool excludeInterfaces = false], [Func<Type, bool> predicate = null)]`

Traverses the `Type`'s inheritance tree and returns all of its parent `Type`s, optionally filtering out interfaces and/or `Type`s that do match a given predicate. If no parents are found, an empty collection is returned.

### Example

```
public class MyClass : MyInterface { }
public interface MyInterface { }

foreach(Type parent in typeof(MyClass).GetInheritanceTree())
     Console.WriteLine(parent.Name);
```

Result:

`MyInterface`
<br/>
`object`