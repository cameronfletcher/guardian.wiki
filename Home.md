![Guardian](https://raw.github.com/cameronfletcher/guardian/master/assets/guardian_large.png)

Guardian is an unobtrusive, lightweight, guard clause source code package: less than 300 lines of code. It is available on [NuGet](http://www.nuget.org/packages?q=Author%3A%22%20%0AGuardian%20contributors%22 "Guardian packages on Nuget").

Should be used like this ([more info](wiki/How%20to%20Use "How to use")):

```csharp
Guard.Against.Null(() => parameter);
```

May be extended like this ([more info](wiki/How%20to%20Extend "How to extend")):

```csharp
Guard.Against.NullOrEmpty(() => parameter.Collection);
```

Possibly the best tool for the job. Providing the job is simple.