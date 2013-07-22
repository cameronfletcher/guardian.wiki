You can write extension methods for the Guard type, like the example below. 

    public static void NullOrEmpty<T>(this Guard guard, Func<IEnumerable<T>> expression)
    {
        Guard.Against.Null(expression);

        if (!expression().Any())
        {
            throw new ArgumentException("Value cannot be empty.", Guard.Expression.Parse(expression));
        }
    }

In this example:

- the parameter ```expression``` is checked by the default Guard clause to ensure that its value is not ```null```.
<br />
- if the enumerable value of the parameter ```expression``` is empty an ```ArgumentException``` will be thrown with a ```ParamName``` property of the parsed ```expression```.

This extension method may be used like this:

	Guard.Against.NullOrEmpty(() => parameter.Collection);

The official Guardian Extensions source code package is available from [NuGet](http://www.nuget.org/packages?q=Author%3A%22%20%0AGuardian%20contributors%22 "Guardian packages on Nuget").  