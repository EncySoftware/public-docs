# <a id="CAMAPI_DotnetHelper_TechOperationWithGCodeHelper"></a> Class TechOperationWithGCodeHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiTechOperationWithGCode](CAMAPI.TechOperation.ICamApiTechOperationWithGCode.md)

```csharp
public static class TechOperationWithGCodeHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[TechOperationWithGCodeHelper](CAMAPI.DotnetHelper.TechOperationWithGCodeHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_TechOperationWithGCodeHelper_AsWithGCode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> AsWithGCode\(ComWrapper<ICamApiTechOperation\>\)

The operation seen as a G-code based one. The wrapper is null for an operation that machines
geometry — check IsNull instead of calling and reading an error.

```csharp
public static ComWrapper<ICamApiTechOperationWithGCode> AsWithGCode(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperationWithGCode](CAMAPI.TechOperation.ICamApiTechOperationWithGCode.md)\>

### <a id="CAMAPI_DotnetHelper_TechOperationWithGCodeHelper_InterpreterFilePath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperationWithGCode__"></a> InterpreterFilePath\(ComWrapper<ICamApiTechOperationWithGCode\>\)

Full path of the interpreter file (.snci, .sncix) chosen for the operation — the Interpreter
file row of its Strategy tab. Empty when no file is chosen for the operation.

```csharp
public static string InterpreterFilePath(this ComWrapper<ICamApiTechOperationWithGCode> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperationWithGCode](CAMAPI.TechOperation.ICamApiTechOperationWithGCode.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_TechOperationWithGCodeHelper_LoadNCProgramFile_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperationWithGCode__System_String_"></a> LoadNCProgramFile\(ComWrapper<ICamApiTechOperationWithGCode\>, string\)

Load an NC program file (G-code, APT, ...) into the operation — the same action as the Open
button of its Job assignment tab. Throws when the file is missing or cannot be read.

```csharp
public static void LoadNCProgramFile(this ComWrapper<ICamApiTechOperationWithGCode> operationCom, string fileName)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperationWithGCode](CAMAPI.TechOperation.ICamApiTechOperationWithGCode.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_TechOperationWithGCodeHelper_SetInterpreterFilePath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperationWithGCode__System_String_"></a> SetInterpreterFilePath\(ComWrapper<ICamApiTechOperationWithGCode\>, string\)

Choose the interpreter file (.snci, .sncix) of the operation — the same as picking it in the
Interpreter file row of the Strategy tab, so the toolpath is reset. Only this operation
changes. Throws when the path is empty, the file is missing or is not an interpreter file.

```csharp
public static void SetInterpreterFilePath(this ComWrapper<ICamApiTechOperationWithGCode> operationCom, string filePath)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperationWithGCode](CAMAPI.TechOperation.ICamApiTechOperationWithGCode.md)\>

`filePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

