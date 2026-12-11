# <a id="CAMAPI_DotnetHelper_MacroFlow"></a> Class MacroFlow

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Loops and conditions of a recorded macro: which operations a loop goes over and whether an
operation passes a condition. Called from the generated macro code.

```csharp
public static class MacroFlow
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MacroFlow](CAMAPI.DotnetHelper.MacroFlow.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MacroFlow_Check_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__System_String_System_String_System_String_"></a> Check\(ComWrapper<ICamApiTechOperation\>, string, string, string\)

True when the operation passes the check. Subject is "Name" or the XML property path of an
operation parameter; an operation without that parameter never passes.

```csharp
public static bool Check(ComWrapper<ICamApiTechOperation> operationCom, string subject, string comparison, string value)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

`subject` [string](https://learn.microsoft.com/dotnet/api/system.string)

`comparison` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MacroFlow_Compare_System_String_System_String_System_String_"></a> Compare\(string, string, string\)

Compares actual with expected: as numbers when both are numbers, as case-insensitive text otherwise.
Comparison is one of "=", "&lt;&gt;", "&gt;", "&lt;", "&gt;=", "&lt;=", "contains".

```csharp
public static bool Compare(string actual, string comparison, string expected)
```

#### Parameters

`actual` [string](https://learn.microsoft.com/dotnet/api/system.string)

`comparison` [string](https://learn.microsoft.com/dotnet/api/system.string)

`expected` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MacroFlow_FileFields_System_String_"></a> FileFields\(string\)

Fields of a file item of a loop: "" and "path" the full path, "name" the file name, "stem" the name without
the extension, "folder" the folder.

```csharp
public static IReadOnlyDictionary<string, string> FileFields(string path)
```

#### Parameters

`path` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IReadOnlyDictionary](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlydictionary\-2)<[string](https://learn.microsoft.com/dotnet/api/system.string), [string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMAPI_DotnetHelper_MacroFlow_ModelFiles_System_String_System_Boolean_System_String_"></a> ModelFiles\(string, bool, string\)

Model files of the folder sorted by path: STEP (.stp, .step) and IGES (.igs, .iges) for format "all" or
empty, one of them for "step" or "iges"; with the files of the subfolders when subfolders. A folder that
does not exist lists nothing.

```csharp
public static List<string> ModelFiles(string folder, bool subfolders, string format)
```

#### Parameters

`folder` [string](https://learn.microsoft.com/dotnet/api/system.string)

`subfolders` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`format` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [List](https://learn.microsoft.com/dotnet/api/system.collections.generic.list\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMAPI_DotnetHelper_MacroFlow_OperationFields_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> OperationFields\(ComWrapper<ICamApiTechOperation\>\)

Fields of an operation item of a loop: "" and "name" the operation name, "id" its id.

```csharp
public static IReadOnlyDictionary<string, string> OperationFields(ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [IReadOnlyDictionary](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlydictionary\-2)<[string](https://learn.microsoft.com/dotnet/api/system.string), [string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMAPI_DotnetHelper_MacroFlow_OperationIds_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__System_String_"></a> OperationIds\(ComWrapper<ICamApiTechnologist\>, string\)

Ids of the operations of the project in the designed order, groups skipped, whose name contains
nameContains (case-insensitive). An empty nameContains takes every operation. The ids are taken
before the loop runs, so operations the loop adds or removes do not change what it goes over.

```csharp
public static List<string> OperationIds(ComWrapper<ICamApiTechnologist> technologistCom, string nameContains)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

`nameContains` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [List](https://learn.microsoft.com/dotnet/api/system.collections.generic.list\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

