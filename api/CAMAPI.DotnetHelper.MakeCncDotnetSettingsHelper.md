# <a id="CAMAPI_DotnetHelper_MakeCncDotnetSettingsHelper"></a> Class MakeCncDotnetSettingsHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMakeCncDotnetSettings](CAMAPI.NCMaker.ICamApiMakeCncDotnetSettings.md)

```csharp
public static class MakeCncDotnetSettingsHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MakeCncDotnetSettingsHelper](CAMAPI.DotnetHelper.MakeCncDotnetSettingsHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MakeCncDotnetSettingsHelper_SetSettingsFilePath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_NCMaker_ICamApiMakeCncDotnetSettings__System_String_"></a> SetSettingsFilePath\(ComWrapper<ICamApiMakeCncDotnetSettings\>, string\)

Path to XML-settings file

```csharp
public static void SetSettingsFilePath(this ComWrapper<ICamApiMakeCncDotnetSettings> makeCncDotnetSettingsCom, string value)
```

#### Parameters

`makeCncDotnetSettingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMakeCncDotnetSettings](CAMAPI.NCMaker.ICamApiMakeCncDotnetSettings.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MakeCncDotnetSettingsHelper_SettingsFilePath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_NCMaker_ICamApiMakeCncDotnetSettings__"></a> SettingsFilePath\(ComWrapper<ICamApiMakeCncDotnetSettings\>\)

Path to XML-settings file

```csharp
public static string SettingsFilePath(this ComWrapper<ICamApiMakeCncDotnetSettings> makeCncDotnetSettingsCom)
```

#### Parameters

`makeCncDotnetSettingsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMakeCncDotnetSettings](CAMAPI.NCMaker.ICamApiMakeCncDotnetSettings.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

