Namespace: `MShortt.NET.Helpers.Extensions`.

# Booleans

## ToUserFriendlyString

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