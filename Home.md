![Guardian](https://raw.github.com/cameronfletcher/guardian/master/assets/guardian_large.png)

Guardian is an unobtrusive, lightweight, guard clause source code package: less than 200 lines of code.

Should be used like this:

    Guard.Against.Null(() => parameter);

May be extended like this:

    Guard.Against.NullOrEmpty(() => collection);

Possibly the best tool for the job. Providing the job is simple.