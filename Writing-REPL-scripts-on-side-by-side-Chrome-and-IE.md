[[FluentSharp]] / [[C# REPL]] / **Writing REPL scripts on side by side Chrome and IE**

Script that creates an REPL UI with IE and Chrome side-by-side 

```csharp
//var topPanel = panel.add_Panel(true); 
var topPanel = "Util - REPL IE (native) and Chrome (hijacked window)".popupWindow(1200,600);
var browsersPanel = topPanel.insert_Above();   
var ie        = browsersPanel.title("IE").add_IE();   
var chrome = browsersPanel.insert_Right().add_Chrome();      
 
var repl = topPanel.add_Script();
repl.add_InvocationParameter("ie", ie);
repl.add_InvocationParameter("chrome", chrome); 

var firstScript = 
@"chrome.open(""http://o2platform.com"");
ie.open(""http://o2platform.com"");

//return ie;
return chrome;

//O2Ref:" + @"WatiN.Core.1x.dll
//O2Ref:" + @"WebDriver.dll
//O2File:" + @"WatiN_IE_ExtensionMethods.cs
//O2File:" + @"API_Chrome_Hijack.cs
//O2File:" + @"API_ChromeDriver.cs
";
repl.onCompileExecuteOnce()
    .set_Code(firstScript);
//chrome.open("http://o2platform.com"); 

//O2Ref:WatiN.Core.1x.dll
//O2Ref:WebDriver.dll
//O2File:WatiN_IE_ExtensionMethods.cs
//O2File:API_Chrome_Hijack.cs
//O2File:API_ChromeDriver.cs
```

which when executed looks like this:

![](http://lh6.ggpht.com/-94_4sgiSnFM/UcgqH2ESpfI/AAAAAAAAOaw/6IDF5tWGzIY/image_thumb%25255B1%25255D.png?imgmax=800)

For example here are both browsers opening up the 'http://whatismybrowser.com site:

![](http://lh3.ggpht.com/-OXghQwgzOuU/UcgqJixoZuI/AAAAAAAAObA/Fq00Fa8vQIE/image_thumb.png?imgmax=800)

We can also start to test the APIs and see if they produce equivalent results.

For example, if we execute this script:

```csharp
chrome.open("http://o2platform.com");
ie.open("http://o2platform.com");

chrome.elements().tagNames().showInfo();
ie.elements().tagNames().showInfo();

//O2Ref:WatiN.Core.1x.dll
//O2Ref:WebDriver.dll
//O2File:WatiN_IE_ExtensionMethods.cs
//O2File:API_Chrome_Hijack.cs
//O2File:API_ChromeDriver.cs
```

.. we will get two popup-lists with the list of Html Tag names (as seen by each browser):

![](http://lh5.ggpht.com/-KtM-abvGKVw/UcgqLfPT_RI/AAAAAAAAObQ/b7-B_woYsXE/image_thumb%25255B2%25255D.png)

based on text from blog post: [Writing REPL scripts on side-by-side Chrome and IE](http://blog.diniscruz.com/2013/06/writing-repl-scripts-on-side-by-side.html)