There are multiple ways to write UnitTests using the O2Platform and its multiple REPLs.

####Using the FluentSharp REPL

You can consume the NUnit Apis directly on the C# REPL:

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

#### Using the 'Write for NUnitGUI'

Linked from the main O2 Platform UI, there is a tool called **Write for NUnitGUI**

![image](https://cloud.githubusercontent.com/assets/656739/5446151/deaf813c-84b2-11e4-87b0-127cfc712c40.png)

1) Chose that option to open the UI

![image](https://cloud.githubusercontent.com/assets/5729981/5446182/3aa5dd38-84b3-11e4-9d9c-f62aaea39bb2.png)

2) Click on **Open Default Test File**

![image](https://cloud.githubusercontent.com/assets/5729981/5446191/4efd1d0a-84b3-11e4-939f-a952b64a0647.png)

3) click on the **RUN in NUnit GUI (save, compile, open and run)** button 

![image](https://cloud.githubusercontent.com/assets/5729981/5446199/7c772488-84b3-11e4-85e3-8b6e90d1a8e6.png)

4) Write a test that fails and see it fail in the UI

![image](https://cloud.githubusercontent.com/assets/5729981/5446226/c1db1fa2-84b3-11e4-9f0a-8440c3b89d82.png)

5) You can also use the **Run in NUnit Console** link to run the test on the Console (which is a bit faster)

![image](https://cloud.githubusercontent.com/assets/5729981/5446232/de358caa-84b3-11e4-8c9c-9b816c450e18.png)

6) The  **Run in NUnit Console**  also provides a nice visual clue for passing and failing tests

![image](https://cloud.githubusercontent.com/assets/5729981/5446245/017d9608-84b4-11e4-9f22-288870bd3aaa.png)



#### Other Resources and articles:

* [OWASP O2 Platform in Action Part l: Using C# script to write unit test](http://blog.michaelhidalgo.info/2014/12/owasp-o2-platform-in-action-part-l.html) - by Michael Hidalgo

#### Related issues

* [Fix the 'Write Unit Tests' UI](https://github.com/o2platform/FluentSharp/issues/41)