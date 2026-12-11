# <a id="CAMIPC_DotnetHelper_NCMakerHelper"></a> Class NCMakerHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcNCMaker](CAMIPC.NCMaker.ICamIpcNCMaker.md)

```csharp
public static class NCMakerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[NCMakerHelper](CAMIPC.DotnetHelper.NCMakerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_NCMakerHelper_CreateSettings_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_NCMaker_ICamIpcNCMaker__CAMAPI_NCMaker_TCamApiNCMakerSettingsType_"></a> CreateSettings\(ComWrapper<ICamIpcNCMaker\>, TCamApiNCMakerSettingsType\)

Create settings of the given type for generating NC program

```csharp
public static ComWrapper<ICamIpcMakeCncSettings> CreateSettings(this ComWrapper<ICamIpcNCMaker> ncMakerCom, TCamApiNCMakerSettingsType settingsType)
```

#### Parameters

`ncMakerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNCMaker](CAMIPC.NCMaker.ICamIpcNCMaker.md)\>

`settingsType` [TCamApiNCMakerSettingsType](CAMAPI.NCMaker.TCamApiNCMakerSettingsType.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMakeCncSettings](CAMIPC.NCMaker.ICamIpcMakeCncSettings.md)\>

### <a id="CAMIPC_DotnetHelper_NCMakerHelper_GenerateNC_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_NCMaker_ICamIpcNCMaker__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_NCMaker_ICamIpcNCMakerCLDataInfo__System_String_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_NCMaker_ICamIpcMakeCncSettings__"></a> GenerateNC\(ComWrapper<ICamIpcNCMaker\>, ComWrapper<ICamIpcNCMakerCLDataInfo\>, string, ComWrapper<ICamIpcMakeCncSettings\>\)

Create NC program files and get full information about the generation

```csharp
public static ComWrapper<ICamIpcNCGenerationResults> GenerateNC(this ComWrapper<ICamIpcNCMaker> ncMakerCom, ComWrapper<ICamIpcNCMakerCLDataInfo> clDataInfoCom, string postProcessorFilePath, ComWrapper<ICamIpcMakeCncSettings> settingsCom)
```

#### Parameters

`ncMakerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNCMaker](CAMIPC.NCMaker.ICamIpcNCMaker.md)\>

`clDataInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNCMakerCLDataInfo](CAMIPC.NCMaker.ICamIpcNCMakerCLDataInfo.md)\>

`postProcessorFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMakeCncSettings](CAMIPC.NCMaker.ICamIpcMakeCncSettings.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNCGenerationResults](CAMIPC.NCMaker.ICamIpcNCGenerationResults.md)\>

