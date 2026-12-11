# <a id="CAMIPC_TechOperation_ICamIpcTechOperationWithGCode"></a> Interface ICamIpcTechOperationWithGCode

Namespace: [CAMIPC.TechOperation](CAMIPC.TechOperation.md)  
Assembly: CAMIPC.TechOperation.dll  

```csharp
[Guid("A246998B-DF65-4A0B-B590-D1947DBF067B")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcTechOperationWithGCode
```

## Methods

### <a id="CAMIPC_TechOperation_ICamIpcTechOperationWithGCode_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperationWithGCode_GetInterpreterFilePath_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInterpreterFilePath\(ref TExecuteContext\)

```csharp
string GetInterpreterFilePath(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperationWithGCode_LoadNCProgramFile_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> LoadNCProgramFile\(string, ref TExecuteContext\)

```csharp
void LoadNCProgramFile(string FileName, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_TechOperation_ICamIpcTechOperationWithGCode_SetInterpreterFilePath_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetInterpreterFilePath\(string, ref TExecuteContext\)

```csharp
void SetInterpreterFilePath(string FilePath, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

