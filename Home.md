![Guardian](https://raw.github.com/cameronfletcher/guardian/master/assets/guardian_large.png)

Guardian is an unobtrusive, lightweight, guard clause source code package: less than 300 lines of code. It is available on [NuGet](http://abc.com "How does it work?").

Should be used like this ([more info](wiki/Standard%20Usage)):

    Guard.Against.Null(() => parameter);

May be extended like this ([more info](wiki/How%20to%20Extend)):

    Guard.Against.NullOrEmpty(() => collection);

Possibly the best tool for the job. Providing the job is simple.