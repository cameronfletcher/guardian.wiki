	public void MyMethod(Parameter parameter)
	{
    	Guard.Against.Null(() => parameter);
	    Guard.Against.Null(() => parameter.Property);

		// method body goes here...
		// you can safely use parameter and parameter.Property as they are not null
	}

In this example:

- if the value of ```parameter``` is ```null``` an ```ArgumentNullException``` will be thrown with a ```ParamName``` property of ```"parameter"```.
<br />
- if the value of ```parameter.Property``` is ```null``` an ```ArgumentException``` will be thrown with a ```ParamName``` property of ```"parameter.Property"```.

[How does it work?](wiki/How it Works) <br />
[Are there any limitations?](wiki/Limitations) <br />
[Does it do anything else?](wiki/Advanced Usage) <br />
[Can I extend it?](wiki/How to Extend) <br />
[Is there any official extensions?](wiki/Guardian Extensions) <br />