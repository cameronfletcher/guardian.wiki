Guardian is designed to prevent methods from being invoked with null arguments. 

```csharp
public void MyMethod(Parameter parameter)
{
    Guard.Against.Null(() => parameter);
    Guard.Against.Null(() => parameter.Property);

    // method body goes here...
    // you can safely use parameter and parameter.Property as they are not null
}
```

In this example:

- if the value of ```parameter``` is ```null``` an ```ArgumentNullException``` will be thrown with a ```ParamName``` value of ```"parameter"```.  

- if the value of ```parameter.Property``` is ```null``` an ```ArgumentException``` will be thrown with a ```ParamName``` value of ```"parameter.Property"```.