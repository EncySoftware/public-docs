# <a id="CAMIPC_NCMaker_ICamIpcNCMaker"></a> Interface ICamIpcNCMaker

Namespace: [CAMIPC.NCMaker](CAMIPC.NCMaker.md)  
Assembly: CAMIPC.NCMaker.dll  

```csharp
[Guid("8F7D03A1-BEE1-4F44-8798-DEEA797BA41F")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcNCMaker
```

## Methods

### <a id="CAMIPC_NCMaker_ICamIpcNCMaker_CreateSettings_CAMAPI_NCMaker_TCamApiNCMakerSettingsType_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateSettings\(TCamApiNCMakerSettingsType, ref TExecuteContext\)

```csharp
ICamIpcMakeCncSettings CreateSettings(TCamApiNCMakerSettingsType SettingsType, ref TExecuteContext ExecuteContext)
```

#### Parameters

`SettingsType` [TCamApiNCMakerSettingsType](CAMAPI.NCMaker.TCamApiNCMakerSettingsType.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMakeCncSettings](CAMIPC.NCMaker.ICamIpcMakeCncSettings.md)

### <a id="CAMIPC_NCMaker_ICamIpcNCMaker_Generate_System_String_System_String_CAMIPC_NCMaker_ICamIpcMakeCncSettings_CAMIPC_ExecuteContext_TExecuteContext__"></a> Generate\(string, string, ICamIpcMakeCncSettings, ref TExecuteContext\)

```csharp
IListString Generate(string CLDataFileName, string PostProcessorFilePath, ICamIpcMakeCncSettings Settings, ref TExecuteContext ExecuteContext)
```

#### Parameters

`CLDataFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`PostProcessorFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Settings` [ICamIpcMakeCncSettings](CAMIPC.NCMaker.ICamIpcMakeCncSettings.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_NCMaker_ICamIpcNCMaker_GenerateNC_CAMIPC_NCMaker_ICamIpcNCMakerCLDataInfo_System_String_CAMIPC_NCMaker_ICamIpcMakeCncSettings_CAMIPC_ExecuteContext_TExecuteContext__"></a> GenerateNC\(ICamIpcNCMakerCLDataInfo, string, ICamIpcMakeCncSettings, ref TExecuteContext\)

```csharp
ICamIpcNCGenerationResults GenerateNC(ICamIpcNCMakerCLDataInfo CLDataInfo, string PostProcessorFilePath, ICamIpcMakeCncSettings Settings, ref TExecuteContext ExecuteContext)
```

#### Parameters

`CLDataInfo` [ICamIpcNCMakerCLDataInfo](CAMIPC.NCMaker.ICamIpcNCMakerCLDataInfo.md)

`PostProcessorFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Settings` [ICamIpcMakeCncSettings](CAMIPC.NCMaker.ICamIpcMakeCncSettings.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcNCGenerationResults](CAMIPC.NCMaker.ICamIpcNCGenerationResults.md)

### <a id="CAMIPC_NCMaker_ICamIpcNCMaker_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

