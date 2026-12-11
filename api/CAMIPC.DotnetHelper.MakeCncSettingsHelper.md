# <a id="CAMIPC_DotnetHelper_MakeCncSettingsHelper"></a> Class MakeCncSettingsHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcMakeCncSppxSettings](CAMIPC.NCMaker.ICamIpcMakeCncSppxSettings.md) and [ICamIpcMakeCncDotnetSettings](CAMIPC.NCMaker.ICamIpcMakeCncDotnetSettings.md)

```csharp
public static class MakeCncSettingsHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MakeCncSettingsHelper](CAMIPC.DotnetHelper.MakeCncSettingsHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_MakeCncSettingsHelper_NcFileName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_NCMaker_ICamIpcMakeCncSppxSettings__"></a> NcFileName\(ComWrapper<ICamIpcMakeCncSppxSettings\>\)

Name of the result file of the sppx postprocessor

```csharp
public static string NcFileName(this ComWrapper<ICamIpcMakeCncSppxSettings> settingsCom)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMakeCncSppxSettings](CAMIPC.NCMaker.ICamIpcMakeCncSppxSettings.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MakeCncSettingsHelper_OutputFolder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_NCMaker_ICamIpcMakeCncSppxSettings__"></a> OutputFolder\(ComWrapper<ICamIpcMakeCncSppxSettings\>\)

Folder the sppx postprocessor puts the result file to

```csharp
public static string OutputFolder(this ComWrapper<ICamIpcMakeCncSppxSettings> settingsCom)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMakeCncSppxSettings](CAMIPC.NCMaker.ICamIpcMakeCncSppxSettings.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MakeCncSettingsHelper_SetNcFileName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_NCMaker_ICamIpcMakeCncSppxSettings__System_String_"></a> SetNcFileName\(ComWrapper<ICamIpcMakeCncSppxSettings\>, string\)

Set name of the result file of the sppx postprocessor

```csharp
public static void SetNcFileName(this ComWrapper<ICamIpcMakeCncSppxSettings> settingsCom, string value)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMakeCncSppxSettings](CAMIPC.NCMaker.ICamIpcMakeCncSppxSettings.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MakeCncSettingsHelper_SetOutputFolder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_NCMaker_ICamIpcMakeCncSppxSettings__System_String_"></a> SetOutputFolder\(ComWrapper<ICamIpcMakeCncSppxSettings\>, string\)

Set folder the sppx postprocessor puts the result file to

```csharp
public static void SetOutputFolder(this ComWrapper<ICamIpcMakeCncSppxSettings> settingsCom, string value)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMakeCncSppxSettings](CAMIPC.NCMaker.ICamIpcMakeCncSppxSettings.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MakeCncSettingsHelper_SetSettingsFilePath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_NCMaker_ICamIpcMakeCncDotnetSettings__System_String_"></a> SetSettingsFilePath\(ComWrapper<ICamIpcMakeCncDotnetSettings\>, string\)

Set path to XML-settings file of the dotnet postprocessor

```csharp
public static void SetSettingsFilePath(this ComWrapper<ICamIpcMakeCncDotnetSettings> settingsCom, string value)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMakeCncDotnetSettings](CAMIPC.NCMaker.ICamIpcMakeCncDotnetSettings.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MakeCncSettingsHelper_SettingsFilePath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_NCMaker_ICamIpcMakeCncDotnetSettings__"></a> SettingsFilePath\(ComWrapper<ICamIpcMakeCncDotnetSettings\>\)

Path to XML-settings file of the dotnet postprocessor

```csharp
public static string SettingsFilePath(this ComWrapper<ICamIpcMakeCncDotnetSettings> settingsCom)
```

#### Parameters

`settingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMakeCncDotnetSettings](CAMIPC.NCMaker.ICamIpcMakeCncDotnetSettings.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

