# <a id="CAMAPI_TechOperation_ICamApiTechOperationWithGCode"></a> Interface ICamApiTechOperationWithGCode

Namespace: [CAMAPI.TechOperation](CAMAPI.TechOperation.md)  
Assembly: CAMAPI.TechOperation.dll  

```csharp
[Guid("2F9C7A64-51D8-4B3E-8A0C-6D1E4F7B92A5")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiTechOperationWithGCode
```

## Properties

### <a id="CAMAPI_TechOperation_ICamApiTechOperationWithGCode_InterpreterFilePath"></a> InterpreterFilePath

```csharp
string InterpreterFilePath { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMAPI_TechOperation_ICamApiTechOperationWithGCode_LoadNCProgramFile_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> LoadNCProgramFile\(string, out TResultStatus\)

```csharp
void LoadNCProgramFile(string FileName, out TResultStatus ResultStatus)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperationWithGCode_SetInterpreterFilePath_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SetInterpreterFilePath\(string, out TResultStatus\)

```csharp
void SetInterpreterFilePath(string FilePath, out TResultStatus ResultStatus)
```

#### Parameters

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

