#Compilation Tags


Compilation Tags may be added to source, as comments, to further specify code generation and compilation options. 

 


###Downloading Tags:

|**Tag**|**Description**|**Source Comments**|
|-------|---------------|-------------------|
|//WorkOffline|Indicates the compiler doesn't need to load referenced assemblies.  It overrides other tags.|- `Ast_CSharp_ExtensionMethods_Code_Generation.mapCodeO2References`  
  - set `compilerOptions.WorkOffline = true`   
- `CSharp_FastCompiler`'s static Ctor wires  `AssemblyResolver.ExternalAssemblerResolver`
to use `gitHubResolver`, thus **WorkOffline** turns off github downloads|
|//O2Tag_OnlyAddReferencedAssemblies|must begin first line of code.  clears all references and forces explicit referencing via <b>//O2Ref</b>|- `Ast_CSharp_ExtensionMethods_Code_Generation.mapCodeO2References`.
 - sets `compilerOptions.onlyAddReferencedAssemblies = true `
- `CompileEngine.addReferencesIncludedInSourceCode` scrubs the `ReferencedAssemblies`
  - NOTE: if compiling multiple files we use `CompileEngine` rather than `CSharp_FastCompiler`
  - if any of the provided source files starts with **O2Tag_OnlyAddReferencedAssemblies** it clears `ReferencedAssemblies`|
|//O2Ref:{filePath}|specifies a required referenced assembly|
|//O2Download:{filePath}|NON-FUNCTIONAL. specifies a file to download|				-handling logic begins in Ast_CSharp_ExtensionMethods_Code_Generation.mapCodeO2References.
								-appends compilerOptions.FilesToDownload	|
|//O2File:{filePath}|includes source of filePath in compilation|-searches for file in: 
								SourceCodeFile.directoryName
								Local Script Folders
							-handling logic begins in Ast_CSharp_ExtensionMethods_Code_Generation.mapCodeO2References.
								-appends compilerOptions.ExtraSourceCodeFilesToCompile	
							-Ast_CSharp_ExtensionMethods_Code_Generation.resolveFileLocationsOfExtraSourceCodeFilesToCompile
								-handles the compilerOptions.ExtraSourceCodeFilesToCompile member|
|//02Dir:{directoryPath}|includes source of all .cs files in directory, recursively, ignoring git directories, in compilation|							-searches for files in: 
								SourceCodeFile.directoryName
								Local Script Folders
							-handling logic begins in Ast_CSharp_ExtensionMethods_Code_Generation.mapCodeO2References.
								-appends compilerOptions.ExtraSourceCodeFilesToCompile	
							-Ast_CSharp_ExtensionMethods_Code_Generation.resolveFileLocationsOfExtraSourceCodeFilesToCompile
								-handles the compilerOptions.ExtraSourceCodeFilesToCompile member|
|//NuGet:{name}|forces download of nuget package|-handling logic begins in Ast_CSharp_ExtensionMethods_Code_Generation.mapCodeO2References.
								-appends compilerOptions.NuGet_References|


> **Local Script Folders** is the term for the folders searched by `CompileEngine.findFileOnLocalScriptFolder`  

>- DI `LocalScriptsFolder`  
- `CompileEngine.LocalFoldersToAddToFileMappings` (recursive)  
- `CompileEngine.LocalFoldersToSearchForCodeFiles`  
- `Environment.CurrentDirectory`  
- `ExecutingAssembly` parentFolder  
- `CallingAssembly` parentFolder  
- `EntryAssembly` parentFolder  
- DI `ToolsOrApis` 


###Code Generation Tags:

|**Tag**|**Description**|**Source Comments**|
|-------|---------------|-------------------|
|//O2Include:{fileName}|the comment line is replaced with the contents of the file, if found.|-handling logic begins in CSharp_FastCompiler.tryToCreateCSharpCodeWith_Class_Method_WithMethodText|
|//SetInvocationParametersToDynamic|generates dynamic types in generated source|-handling logic begins in Ast_CSharp_ExtensionMethods_Code_Generation.mapCodeO2References.
								-set compilerOptions.ResolveInvocationParametersType = false|
|//DontSetInvocationParametersToDynamic|does not generate dynamic types in generated source|-handling logic begins in Ast_CSharp_ExtensionMethods_Code_Generation.mapCodeO2References.
								-set compilerOptions.ResolveInvocationParametersType = true |
|//using {namespace}|injects using statement|-handling logic begins in Ast_CSharp_ExtensionMethods_Code_Generation.mapCodeO2References.|
|//generateDebugSymbols|generates source files for compiled code|-handling logic begins in Ast_CSharp_ExtensionMethods_Code_Generation.mapCodeO2References.
								-sets compilerOptions.generateDebugSymbols            = true  |



###REPL Threading Tags

The REPL maintains a continuously generated Assembly which has a single class with a single public method whose source is the REPL CLI stack.  The threading of Compilation of the REPL Assembly is modified by the O2 compilation tags, //**StaThread** and //**MtaThread**.     

- StaThread executes compilation on a STA thread (see STA threading and COM and WindowsForms interactions)  
- MtaThread executes compilation on an MTA thread  
- not providing a tag executes compilation as a regular delegate invoke
- 
|**Tag**|**Description**|**Source Comments**|
|-------|---------------|-------------------|
|//StaThread|executes compilation on a STA thread|-handling logic begins in  `Ast_CSharp_ExtensionMethods_Code_Generation.mapCodeO2References`.       
  - set compilerOptions.ExecuteInStaThread  = true
-`CSharp_FastCompiler_ExtensionMethods_Execute.executeFirstMethod(this Assembly assembly, bool executeInStaThread, bool executeInMtaThread, object[] parameters) `   
implements the STA/MTA/normal semantics
	- executes the first public method in an assembly|
|//MtaThread|MtaThread executes compilation on an MTA thread|-handling logic begins in Ast_CSharp_ExtensionMethods_Code_Generation.mapCodeO2References.
								-set compilerOptions.ExecuteInMtaThread              = true
							-CSharp_FastCompiler_ExtensionMethods_Execute.executeFirstMethod(this Assembly assembly ,  bool 
									executeInStaThread, bool executeInMtaThread, object[] parameters) 
								-implements the STA/MTA/normal semantics
								-executes the first public method in an assembly|
								
