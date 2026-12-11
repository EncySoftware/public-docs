# <a id="CAMIPC_NCMaker_ICamIpcNCGenerationResults"></a> Interface ICamIpcNCGenerationResults

Namespace: [CAMIPC.NCMaker](CAMIPC.NCMaker.md)  
Assembly: CAMIPC.NCMaker.dll  

```csharp
[Guid("5E74D2B8-0F31-4C96-B8A7-2D63F915AE40")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcNCGenerationResults
```

## Methods

### <a id="CAMIPC_NCMaker_ICamIpcNCGenerationResults_GetCLDataFileName_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCLDataFileName\(ref TExecuteContext\)

```csharp
string GetCLDataFileName(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_NCMaker_ICamIpcNCGenerationResults_GetCLDataInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCLDataInfo\(ref TExecuteContext\)

```csharp
ICamIpcNCMakerCLDataInfo GetCLDataInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcNCMakerCLDataInfo](CAMIPC.NCMaker.ICamIpcNCMakerCLDataInfo.md)

### <a id="CAMIPC_NCMaker_ICamIpcNCGenerationResults_GetGeneratedOK_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetGeneratedOK\(ref TExecuteContext\)

```csharp
bool GetGeneratedOK(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_NCMaker_ICamIpcNCGenerationResults_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_NCMaker_ICamIpcNCGenerationResults_GetMessages_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMessages\(ref TExecuteContext\)

```csharp
IListString GetMessages(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_NCMaker_ICamIpcNCGenerationResults_GetNCFileNames_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetNCFileNames\(ref TExecuteContext\)

```csharp
IListString GetNCFileNames(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_NCMaker_ICamIpcNCGenerationResults_GetPostProcessorFilePath_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetPostProcessorFilePath\(ref TExecuteContext\)

```csharp
string GetPostProcessorFilePath(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_NCMaker_ICamIpcNCGenerationResults_GetTranslatedByDotNet_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetTranslatedByDotNet\(ref TExecuteContext\)

```csharp
bool GetTranslatedByDotNet(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

