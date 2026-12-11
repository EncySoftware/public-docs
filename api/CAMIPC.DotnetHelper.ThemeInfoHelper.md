# <a id="CAMIPC_DotnetHelper_ThemeInfoHelper"></a> Class ThemeInfoHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcThemeInfo](CAMIPC.Application.ICamIpcThemeInfo.md)

```csharp
public static class ThemeInfoHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ThemeInfoHelper](CAMIPC.DotnetHelper.ThemeInfoHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ThemeInfoHelper_GetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcThemeInfo__"></a> GetCaption\(ComWrapper<ICamIpcThemeInfo\>\)

Name of the theme in the language of the application, as the settings show it

```csharp
public static string GetCaption(this ComWrapper<ICamIpcThemeInfo> themeInfoCom)
```

#### Parameters

`themeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThemeInfo](CAMIPC.Application.ICamIpcThemeInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ThemeInfoHelper_GetIndex_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcThemeInfo__"></a> GetIndex\(ComWrapper<ICamIpcThemeInfo\>\)

Index of the theme, the value <code>app.SetTheme</code> takes and [GetIndex(ComWrapper\<ICamIpcTheme\>)](CAMIPC.DotnetHelper.ThemeHelper.md#CAMIPC_DotnetHelper_ThemeHelper_GetIndex_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcTheme__) gives

```csharp
public static int GetIndex(this ComWrapper<ICamIpcThemeInfo> themeInfoCom)
```

#### Parameters

`themeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThemeInfo](CAMIPC.Application.ICamIpcThemeInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ThemeInfoHelper_GetIsDark_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcThemeInfo__"></a> GetIsDark\(ComWrapper<ICamIpcThemeInfo\>\)

True if the theme uses a dark background palette

```csharp
public static bool GetIsDark(this ComWrapper<ICamIpcThemeInfo> themeInfoCom)
```

#### Parameters

`themeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThemeInfo](CAMIPC.Application.ICamIpcThemeInfo.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ThemeInfoHelper_GetName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcThemeInfo__"></a> GetName\(ComWrapper<ICamIpcThemeInfo\>\)

Name of the theme, the one [GetName(ComWrapper\<ICamIpcTheme\>)](CAMIPC.DotnetHelper.ThemeHelper.md#CAMIPC_DotnetHelper_ThemeHelper_GetName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcTheme__) gives while the theme is active
(e.g. "Outer_Space", "Studio_White")

```csharp
public static string GetName(this ComWrapper<ICamIpcThemeInfo> themeInfoCom)
```

#### Parameters

`themeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThemeInfo](CAMIPC.Application.ICamIpcThemeInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

