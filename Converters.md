Namespace: `MShortt.NET.Helpers.Converters`.

# UnixTimeStampConverter (v1.1.1 >=)

The `UnixTimeStampConverter` provides a dedicated API for, as its name suggests, converting Unix time stamps to more informative structures. Its conversion methods take time stamps as `double` values, making them utilizable for a range of time stamp representations through implicit and explicit casting (such as `long` and `string`.)

## ConvertToDateTimeOffset

`DateTimeOffset ConvertToDateTimeOffset(double timeStamp, TimeStampKind timeStampKind)`

Converts the time stamp to a `DateTimeOffset`.

### Example

```
double timeStamp = 1234567;

UnixTimeStampConverter converter = new UnixTimeStampConverter();
DateTimeOffset asOffset = converter.ConvertToDateTimeOffset(timeStamp, TimeStampKind.Seconds);
```

### Exceptions
* `ArgumentOutOfRangeException`: The time stamp is beyond the value boundaries of `DateTimeOffset`.

## ConvertToUtcDateTime

`DateTime ConvertToUtcDateTime(double timeStamp, TimeStampKind timeStampKind)`

Converts the time stamp to a UTC `DateTime`.

### Example

```
double timeStamp = 1234567;

UnixTimeStampConverter converter = new UnixTimeStampConverter();
DateTime asUtcDateTime = converter.ConvertToUtcDateTime(timeStamp, TimeStampKind.Seconds);
```

### Exceptions
* `ArgumentOutOfRangeException`: The time stamp is beyond the value boundaries of `DateTime`.

## ConvertToUtcEpochTimeSpan

`TimeSpan ConvertToUtcEpochTimeSpan(double timeStamp, TimeStampKind timeStampKind)`

Calculates how long before, or after, the time stamp is to the Unix epoch in UTC, and returns the result in a `TimeSpan`.

### Example

```
double timeStamp = 1234567;

UnixTimeStampConverter converter = new UnixTimeStampConverter();
TimeSpan asTimeSpan = converter.ConvertToUtcEpochTimeSpan(timeStamp, TimeStampKind.Seconds);
```

## TimeStampKind

The `TimeStampKind` `enum` is passed into the conversion methods to specify the time stamp's unit of time.

Available values: `Hours`, `Minutes`, `Seconds`, `Milliseconds`.

## UnixTimeStampConverterBase\<TTimestamp>

Should you wish to create your own Unix time stamp converter, you can implement the `UnixTimeStampConverterBase<TTimestamp>` `abstract` `class`, where `TTimeStamp` is, of course, the `Type` of the time stamp representation. `ConvertToUtcDateTime` and `ConvertToUtcEpochTimeSpan` are implemented in this base class, meaning you only need to provide implementation for `ConvertToDateTimeOffset`.

### Example

```
public class MyUnixTimeStampConverter : UnixTimeStampConverterBase<MyRepresentation> 
{
     public override DateTimeOffset ConvertToDateTimeOffset(MyRepresentation timeStamp, TimeStampKind timeStampKind)
     {
          //Some code
     }
}
```
