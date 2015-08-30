#Compilation Tags


<script src="http://ajax.microsoft.com/ajax/jquery/jquery-1.4.2.min.js" type="text/javascript">
</script>

<script type="text/javascript">
    /*
        some code that works with markdown allowing us to create
        unexpanded divs containing notes.

        usage in markdown:
        [](sourcenote)
        your notes go here
        [](end)
    */
    
    //wire up some string extension functions
    if (typeof String.prototype.startsWith != 'function') {
        String.prototype.startsWith = function (str) {
            return this.slice(0, str.length) == str;
        };
    }
    if (typeof String.prototype.endsWith != 'function') {
        String.prototype.endsWith = function (str) {
            return this.slice(-str.length) == str;
        };
    }

    var walk_the_DOM = function walk(node, func) {
        if (!node)
            return;

        func(node);
        node = node.firstChild;
        while (node) {
            walk(node, func);
            node = node.nextSibling;
        }
    };

    function findElementStartingWith(partialHTML) {
        var rv = null;

        if (!parent)
            return rv;

        walk_the_DOM(document.body,
            function (node) {

                var text = null;
                if (node.nodeType == 1) {
                    text = node.outerHTML;
                }
                else {
                    text = node.textContent;
                }

                if (rv == null &&
                    text.startsWith(partialHTML)) {
                    rv = node;
                }
            });

        return rv;
    }

    //changes the dom.  given 2 elements, runs the data between them into
    //a transformation function which produces markup.  this markup is
    //swapped in for the markup between(and including) the 2 elements
    function replaceElement(partialStartingTag,
        partialEndingTag,
        transformationFunction,
        count) {

        //need a transformation function
        if (!transformationFunction)
            return false;

        //find start and end elements
        var startElement = findElementStartingWith(partialStartingTag);

        //can't find it
        if (!startElement)
            return false;

        var endElement = findElementStartingWith(partialEndingTag);

        //can't find it
        if (!endElement)
            return false;

        //parse in between
        var html = $("html").html();
        var startTagText = startElement.outerHTML;
        var endTagText = endElement.outerHTML;
        var startPosition = html.indexOf(startTagText);
        var endPosition = html.indexOf(endTagText);
        var val = html.substring(startPosition + startTagText.length, endPosition);
        var htmlToReplace = html.substring(startPosition, endPosition + endTagText.length)

        //build the new content
        var newHTML = transformationFunction(val, count);
        html = html.replace(htmlToReplace, newHTML);

        $("html").html(html);
        return true;
    }

    //runs replaceElement until it can't run anymore
    function iteratingReplace(partialStartingTag,
         partialEndingTag,
         transformationFunction,
         maxIterations) {

        var count = 0;

        //define an overlimit condition
        var overlimit = function () {
            if (maxIterations == 0)
                return false;

            var rv = maxIterations < count;
            return rv;
        };

        //iterate match by match
        while (overlimit() == false &&
            replaceElement(partialStartingTag, partialEndingTag, transformationFunction, count)) {
            count++;
        }
    }

    function toggle_visibility(id) {
        var e = document.getElementById(id);
        if (e.style.display == 'block')
            e.style.display = 'none';
        else
            e.style.display = 'block';
    }

    //finds img tags with src value of "sourcenote" and "end" and replaces
    //what is in between them, with the sourcenote div
    function emitSourceNotesMarkup() {

        var startTag = "<img src=\"sourcenote";
        var endTag = "<img src=\"end\"";

        //generates a unique id
        function getPageUniqueId(seed) {
            var rv = "id_" + seed + Date.now();
            return rv;
        }

        var replacer = function (match, i) {

            var newId = getPageUniqueId(i);
            var replaceText = "<br>" +
                "<a href=\"#\" onclick=\"toggle_visibility('" + newId + "');\"><sup>source notes</sup></a>" +
                "<br>" +
                "<div id=\"" + newId + "\"  style=\"display:none\">" +
                match + "</div>";

            return replaceText;
        }
        iteratingReplace(startTag, endTag, replacer, 0);
    }

    // Markdown In Div
    $(document).ready(function () {
		alert('scrub running');
        emitSourceNotesMarkup();
    })
</script>
Compilation Tags may be added to source, as comments, to further specify code generation and compilation options. 

> **Local Script Folders** is the term for the folders searched by `CompileEngine.findFileOnLocalScriptFolder`  

>- DI `LocalScriptsFolder`  
- `CompileEngine.LocalFoldersToAddToFileMappings` (recursive)  
- `CompileEngine.LocalFoldersToSearchForCodeFiles`  
- `Environment.CurrentDirectory`  
- `ExecutingAssembly` parentFolder  
- `CallingAssembly` parentFolder  
- `EntryAssembly` parentFolder  
- DI `ToolsOrApis`  

###Downloading Tags:

|**Tag**|**Description**|
|-------|---------------|
|//WorkOffline|Indicates the compiler doesn't need to load referenced assemblies.  It overrides other tags.
![](sourcenote)

- `Ast_CSharp_ExtensionMethods_Code_Generation.mapCodeO2References`  
  - set `compilerOptions.WorkOffline = true`   
- `CSharp_FastCompiler`'s static Ctor wires  `AssemblyResolver.ExternalAssemblerResolver`
to use `gitHubResolver`, thus **WorkOffline** turns off github downloads
![](end)
|
|//O2Tag_OnlyAddReferencedAssemblies|
|must begin first line of code.  clears all references and forces explicit referencing via <b>//O2Ref</b>
![](sourcenote)
- `Ast_CSharp_ExtensionMethods_Code_Generation.mapCodeO2References`.
 - sets `compilerOptions.onlyAddReferencedAssemblies = true `
- `CompileEngine.addReferencesIncludedInSourceCode` scrubs the `ReferencedAssemblies`
  - NOTE: if compiling multiple files we use `CompileEngine` rather than `CSharp_FastCompiler`
  - if any of the provided source files starts with **O2Tag_OnlyAddReferencedAssemblies** it clears `ReferencedAssemblies`
![](end)