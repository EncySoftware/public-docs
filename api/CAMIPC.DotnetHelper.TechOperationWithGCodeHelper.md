# <a id="CAMIPC_DotnetHelper_TechOperationWithGCodeHelper"></a> Class TechOperationWithGCodeHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcTechOperationWithGCode](CAMIPC.TechOperation.ICamIpcTechOperationWithGCode.md) — the operation whose job
assignment is an NC program. Mirrors ICamApiTechOperationWithGCode.

```csharp
public static class TechOperationWithGCodeHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[TechOperationWithGCodeHelper](CAMIPC.DotnetHelper.TechOperationWithGCodeHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_TechOperationWithGCodeHelper_AsWithGCode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> AsWithGCode\(ComWrapper<ICamIpcTechOperation\>\)

The operation seen as a G-code based one. The wrapper is null for an operation that machines
geometry — check IsNull instead of calling and reading an error.

```csharp
public static ComWrapper<ICamIpcTechOperationWithGCode> AsWithGCode(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperationWithGCode](CAMIPC.TechOperation.ICamIpcTechOperationWithGCode.md)\>

### <a id="CAMIPC_DotnetHelper_TechOperationWithGCodeHelper_InterpreterFilePath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperationWithGCode__"></a> InterpreterFilePath\(ComWrapper<ICamIpcTechOperationWithGCode\>\)

Full path of the interpreter file (.snci, .sncix) chosen for the operation — the Interpreter
file row of its Strategy tab. Empty when no file is chosen for the operation.

```csharp
public static string InterpreterFilePath(this ComWrapper<ICamIpcTechOperationWithGCode> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperationWithGCode](CAMIPC.TechOperation.ICamIpcTechOperationWithGCode.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_TechOperationWithGCodeHelper_LoadNCProgramFile_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperationWithGCode__System_String_"></a> LoadNCProgramFile\(ComWrapper<ICamIpcTechOperationWithGCode\>, string\)

Load an NC program file (G-code, APT, ...) into the operation — the same action as the Open
button of its Job assignment tab. Throws when the file is missing or cannot be read.

```csharp
public static void LoadNCProgramFile(this ComWrapper<ICamIpcTechOperationWithGCode> operationCom, string fileName)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperationWithGCode](CAMIPC.TechOperation.ICamIpcTechOperationWithGCode.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_TechOperationWithGCodeHelper_SetInterpreterFilePath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperationWithGCode__System_String_"></a> SetInterpreterFilePath\(ComWrapper<ICamIpcTechOperationWithGCode\>, string\)

Choose the interpreter file (.snci, .sncix) of the operation — the same as picking it in the
Interpreter file row of the Strategy tab, so the toolpath is reset. Only this operation
changes. Throws when the path is empty, the file is missing or is not an interpreter file.

```csharp
public static void SetInterpreterFilePath(this ComWrapper<ICamIpcTechOperationWithGCode> operationCom, string filePath)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperationWithGCode](CAMIPC.TechOperation.ICamIpcTechOperationWithGCode.md)\>

`filePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

