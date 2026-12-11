# <a id="CAMAPI_DotnetHelper_ThemeInfoHelper"></a> Class ThemeInfoHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiThemeInfo](CAMAPI.Application.ICamApiThemeInfo.md)

```csharp
public static class ThemeInfoHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ThemeInfoHelper](CAMAPI.DotnetHelper.ThemeInfoHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ThemeInfoHelper_Caption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiThemeInfo__"></a> Caption\(ComWrapper<ICamApiThemeInfo\>\)

Name of the theme in the language of the application, as the settings show it

```csharp
public static string Caption(this ComWrapper<ICamApiThemeInfo> themeInfoCom)
```

#### Parameters

`themeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThemeInfo](CAMAPI.Application.ICamApiThemeInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ThemeInfoHelper_Index_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiThemeInfo__"></a> Index\(ComWrapper<ICamApiThemeInfo\>\)

Index of the theme, the value <code>appCom.SetTheme</code> takes and [Index(ComWrapper\<ICamApiTheme\>)](CAMAPI.DotnetHelper.ThemeHelper.md#CAMAPI_DotnetHelper_ThemeHelper_Index_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiTheme__) gives

```csharp
public static int Index(this ComWrapper<ICamApiThemeInfo> themeInfoCom)
```

#### Parameters

`themeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThemeInfo](CAMAPI.Application.ICamApiThemeInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ThemeInfoHelper_IsDark_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiThemeInfo__"></a> IsDark\(ComWrapper<ICamApiThemeInfo\>\)

True if the theme uses a dark background palette

```csharp
public static bool IsDark(this ComWrapper<ICamApiThemeInfo> themeInfoCom)
```

#### Parameters

`themeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThemeInfo](CAMAPI.Application.ICamApiThemeInfo.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ThemeInfoHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiThemeInfo__"></a> Name\(ComWrapper<ICamApiThemeInfo\>\)

Name of the theme, the one [Name(ComWrapper\<ICamApiTheme\>)](CAMAPI.DotnetHelper.ThemeHelper.md#CAMAPI_DotnetHelper_ThemeHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiTheme__) gives while the theme is active
(e.g. "Outer_Space", "Studio_White")

```csharp
public static string Name(this ComWrapper<ICamApiThemeInfo> themeInfoCom)
```

#### Parameters

`themeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThemeInfo](CAMAPI.Application.ICamApiThemeInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

