# 3.x

## 3.0.0

### Additions
* [Except](https://github.com/mshortt96/MShortt.NET.Helpers/wiki/Extensions#except-v300-) `IEnumerable<T>` extension overload
* [GetInheritanceTree](https://github.com/mshortt96/MShortt.NET.Helpers/wiki/Extensions#getinheritancetree-v300-) `Type` extension
* [NullEmptyException](https://github.com/mshortt96/MShortt.NET.Helpers/wiki/Exceptions#nullemptyexception-v300-)

### Bugfixes
* [NullEmptyWhiteSpaceException](https://github.com/mshortt96/MShortt.NET.Helpers/wiki/Exceptions#nullemptywhitespaceexception) was not actually doing anything with its `paramName` constructor argument. It now forms part of the exception message and is used to set the `ParamName` property, as it should.

### Breaking Changes
* [MultipleResultsException's](https://github.com/mshortt96/MShortt.NET.Helpers/wiki/Exceptions#multipleresultsexception-v200-) namespace is now `MShortt.NET.Helpers.Exceptions` like all others, instead of `MShortt.NET.Helpers.Exceptions.Results`. This was an oversight during development.

# 2.x

## 2.0.0

### Additions
* [Pagination](https://github.com/mshortt96/MShortt.NET.Helpers/wiki/Data#pagination-v200-)
* [GetPage](https://github.com/mshortt96/MShortt.NET.Helpers/wiki/Extensions#getpage) `IEnumerable<T>` extension overload that takes a `Pagination` object
* [IsNotNullAndHasAny](https://github.com/mshortt96/MShortt.NET.Helpers/wiki/Extensions#isnotnullandhasany-v200-) `IEnumerable<T>` extension
* [IsConcreteClass](https://github.com/mshortt96/MShortt.NET.Helpers/wiki/Extensions#isconcreteclass-v200-) `Type` extension
* [NoResultsException](https://github.com/mshortt96/MShortt.NET.Helpers/wiki/Exceptions#noresultsexception-v200-)
* [MultipleResultsException](https://github.com/mshortt96/MShortt.NET.Helpers/wiki/Exceptions#multipleresultsexception-v200-)

### Breaking Changes
* [GetTotalPages](https://github.com/mshortt96/MShortt.NET.Helpers/wiki/Extensions#gettotalpages) `IEnumerable<T>` extension now returns `int` instead of `long`
* GetPage `IEnumerable<T>` extension now throws an `ArgumentOutOfRange` exception instead of `ArgumentException` when the `page` parameter is less than 1
* GetPage and GetTotalPages `IEnumerable<T>` extensions now throw an exception if their `resultsPerPage` parameters are less than 1

# 1.x

## 1.1.1

### Additions
* [UnixTimeStampConverter](https://github.com/mshortt96/MShortt.NET.Helpers/wiki/Converters#unixtimestampconverter-v111-)

## 1.1.0

Long story short, I don't consider 1.1.0 to exist. It was almost immediately unlisted from NuGet after release (before any downloads, luckily!) as I realized there was a nasty, uncaught oversight with the `UnixTimeStampConverter`, which was the focus of the release. This was fixed in 1.1.1.

## 1.0.0

Initial release