# <a id="CAMAPI_NCMaker_ICamApiNCMaker"></a> Interface ICamApiNCMaker

Namespace: [CAMAPI.NCMaker](CAMAPI.NCMaker.md)  
Assembly: CAMAPI.NCMaker.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("46C43F46-79E9-43BB-ABBD-B74F8620ACA6")]
public interface ICamApiNCMaker
```

## Methods

### <a id="CAMAPI_NCMaker_ICamApiNCMaker_CreateSettings_CAMAPI_NCMaker_TCamApiNCMakerSettingsType_CAMAPI_ResultStatus_TResultStatus__"></a> CreateSettings\(TCamApiNCMakerSettingsType, out TResultStatus\)

```csharp
ICamApiMakeCncSettings CreateSettings(TCamApiNCMakerSettingsType SettingsType, out TResultStatus ResultStatus)
```

#### Parameters

`SettingsType` [TCamApiNCMakerSettingsType](CAMAPI.NCMaker.TCamApiNCMakerSettingsType.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiMakeCncSettings](CAMAPI.NCMaker.ICamApiMakeCncSettings.md)

### <a id="CAMAPI_NCMaker_ICamApiNCMaker_Generate_System_String_System_String_CAMAPI_NCMaker_ICamApiMakeCncSettings_CAMAPI_ResultStatus_TResultStatus__"></a> Generate\(string, string, ICamApiMakeCncSettings, out TResultStatus\)

```csharp
IListString Generate(string CLDataFileName, string PostProcessorFilePath, ICamApiMakeCncSettings Settings, out TResultStatus ResultStatus)
```

#### Parameters

`CLDataFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`PostProcessorFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Settings` [ICamApiMakeCncSettings](CAMAPI.NCMaker.ICamApiMakeCncSettings.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_NCMaker_ICamApiNCMaker_GenerateNC_CAMAPI_NCMaker_ICamApiNCMakerCLDataInfo_System_String_CAMAPI_NCMaker_ICamApiMakeCncSettings_CAMAPI_ResultStatus_TResultStatus__"></a> GenerateNC\(ICamApiNCMakerCLDataInfo, string, ICamApiMakeCncSettings, out TResultStatus\)

```csharp
ICamApiNCGenerationResults GenerateNC(ICamApiNCMakerCLDataInfo CLDataInfo, string PostProcessorFilePath, ICamApiMakeCncSettings Settings, out TResultStatus ResultStatus)
```

#### Parameters

`CLDataInfo` [ICamApiNCMakerCLDataInfo](CAMAPI.NCMaker.ICamApiNCMakerCLDataInfo.md)

`PostProcessorFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Settings` [ICamApiMakeCncSettings](CAMAPI.NCMaker.ICamApiMakeCncSettings.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiNCGenerationResults](CAMAPI.NCMaker.ICamApiNCGenerationResults.md)

