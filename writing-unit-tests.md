There are multiple ways to write UnitTests using the O2Platform and its multiple REPLs.

Here is a simple example

```csharp
Assert.IsTrue(int.MaxValue == 0x7FFFFFFF);
Assert.IsTrue(2==2);

return "all ok";
//using NUnit.Framework
//O2Ref:nunit.framework.dll
```

which can be re-written like this using the [FluentSharp.NUnit](https://github.com/o2platform/FluentSharp/tree/master/FluentSharp.NUnit) apis

```csharp
(int.MaxValue == 0x7FFFFFFF).assert_Is_True();  //Assert.IsTrue(int.MaxValue == 0x7FFFFFFF);
(int.MaxValue).assert_Is(0x7FFFFFFF);
2.assert_Bigger_Than(1);
2.assert_Is(2);									//Assert.IsTrue(2==2);

return "nunit.framework.dll".assembly();
//O2Ref:FluentSharp.NUnit
//using FluentSharp.NUnit
```

### Using the 'Write for NUnitGUI

Linked from the main O2 Platform UI, there is a tool called ....

![image](https://cloud.githubusercontent.com/assets/656739/5446151/deaf813c-84b2-11e4-87b0-127cfc712c40.png)


###Resources and articles:

* [OWASP O2 Platform in Action Part l: Using C# script to write unit test](http://blog.michaelhidalgo.info/2014/12/owasp-o2-platform-in-action-part-l.html) - by Michael Hidalgo

###Related issues

* [Fix the 'Write Unit Tests' UI](https://github.com/o2platform/FluentSharp/issues/41)