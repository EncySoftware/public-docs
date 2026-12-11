# <a id="CAMAPI_DotnetHelper_NCMakerHelper"></a> Class NCMakerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiNCMaker](CAMAPI.NCMaker.ICamApiNCMaker.md)

```csharp
public static class NCMakerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[NCMakerHelper](CAMAPI.DotnetHelper.NCMakerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_NCMakerHelper_CreateSettings_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_NCMaker_ICamApiNCMaker__CAMAPI_NCMaker_TCamApiNCMakerSettingsType_"></a> CreateSettings\(ComWrapper<ICamApiNCMaker\>, TCamApiNCMakerSettingsType\)

Create instance of settings for generating NC program

```csharp
public static ComWrapper<ICamApiMakeCncSettings> CreateSettings(this ComWrapper<ICamApiNCMaker> ncMakerCom, TCamApiNCMakerSettingsType type)
```

#### Parameters

`ncMakerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNCMaker](CAMAPI.NCMaker.ICamApiNCMaker.md)\>

NC maker

`type` [TCamApiNCMakerSettingsType](CAMAPI.NCMaker.TCamApiNCMakerSettingsType.md)

Type of NC maker settings

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMakeCncSettings](CAMAPI.NCMaker.ICamApiMakeCncSettings.md)\>

### <a id="CAMAPI_DotnetHelper_NCMakerHelper_Generate_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_NCMaker_ICamApiNCMaker__System_String_System_String_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_NCMaker_ICamApiMakeCncSettings__"></a> Generate\(ComWrapper<ICamApiNCMaker\>, string, string, ComWrapper<ICamApiMakeCncSettings\>\)

Create NC program files

```csharp
public static ComWrapper<IListString> Generate(this ComWrapper<ICamApiNCMaker> ncMakerCom, string clDataFileName, string postProcessorFilePath, ComWrapper<ICamApiMakeCncSettings> settings)
```

#### Parameters

`ncMakerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNCMaker](CAMAPI.NCMaker.ICamApiNCMaker.md)\>

NC maker

`clDataFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

Path to CAM project CLData file

`postProcessorFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

Path to postprocessor file

`settings` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMakeCncSettings](CAMAPI.NCMaker.ICamApiMakeCncSettings.md)\>

Settings for generating NC program

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListString](CAMAPI.Generic.List.IListString.md)\>

List of generated NC program file names

### <a id="CAMAPI_DotnetHelper_NCMakerHelper_GenerateNC_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_NCMaker_ICamApiNCMaker__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_NCMaker_ICamApiNCMakerCLDataInfo__System_String_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_NCMaker_ICamApiMakeCncSettings__"></a> GenerateNC\(ComWrapper<ICamApiNCMaker\>, ComWrapper<ICamApiNCMakerCLDataInfo\>, string, ComWrapper<ICamApiMakeCncSettings\>\)

Create NC program result files

```csharp
public static ComWrapper<ICamApiNCGenerationResults> GenerateNC(this ComWrapper<ICamApiNCMaker> ncMakerCom, ComWrapper<ICamApiNCMakerCLDataInfo> clDataInfo, string postProcessorFilePath, ComWrapper<ICamApiMakeCncSettings> settings)
```

#### Parameters

`ncMakerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNCMaker](CAMAPI.NCMaker.ICamApiNCMaker.md)\>

NC maker

`clDataInfo` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNCMakerCLDataInfo](CAMAPI.NCMaker.ICamApiNCMakerCLDataInfo.md)\>

Interface with operations info

`postProcessorFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

Path to postprocessor file

`settings` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMakeCncSettings](CAMAPI.NCMaker.ICamApiMakeCncSettings.md)\>

Settings for generating NC program

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNCGenerationResults](CAMAPI.NCMaker.ICamApiNCGenerationResults.md)\>

List of generated NC program files

