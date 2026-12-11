# <a id="CAMIPC_DotnetHelper_ThemeHelper"></a> Class ThemeHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcTheme](CAMIPC.Application.ICamIpcTheme.md)

```csharp
public static class ThemeHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ThemeHelper](CAMIPC.DotnetHelper.ThemeHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ThemeHelper_GetColor_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcTheme__CAMAPI_Application_TCamApiColorKind_"></a> GetColor\(ComWrapper<ICamIpcTheme\>, TCamApiColorKind\)

Read color value (TColor as integer, BGR layout) for the requested palette slot

```csharp
public static int GetColor(this ComWrapper<ICamIpcTheme> themeCom, TCamApiColorKind colorKind)
```

#### Parameters

`themeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTheme](CAMIPC.Application.ICamIpcTheme.md)\>

`colorKind` [TCamApiColorKind](CAMAPI.Application.TCamApiColorKind.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ThemeHelper_GetIndex_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcTheme__"></a> GetIndex\(ComWrapper<ICamIpcTheme\>\)

Index of the theme in the list <code>app.GetThemes()</code> gives, the value <code>app.SetTheme</code> takes

```csharp
public static int GetIndex(this ComWrapper<ICamIpcTheme> themeCom)
```

#### Parameters

`themeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTheme](CAMIPC.Application.ICamIpcTheme.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ThemeHelper_GetIsDark_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcTheme__"></a> GetIsDark\(ComWrapper<ICamIpcTheme\>\)

True if the active theme uses a dark background palette

```csharp
public static bool GetIsDark(this ComWrapper<ICamIpcTheme> themeCom)
```

#### Parameters

`themeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTheme](CAMIPC.Application.ICamIpcTheme.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ThemeHelper_GetKind_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcTheme__"></a> GetKind\(ComWrapper<ICamIpcTheme\>\)

UI engine family the theme belongs to

```csharp
public static TCamApiThemeKind GetKind(this ComWrapper<ICamIpcTheme> themeCom)
```

#### Parameters

`themeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTheme](CAMIPC.Application.ICamIpcTheme.md)\>

#### Returns

 [TCamApiThemeKind](CAMAPI.Application.TCamApiThemeKind.md)

### <a id="CAMIPC_DotnetHelper_ThemeHelper_GetName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcTheme__"></a> GetName\(ComWrapper<ICamIpcTheme\>\)

Theme variant name (e.g. "White", "Outer_Space")

```csharp
public static string GetName(this ComWrapper<ICamIpcTheme> themeCom)
```

#### Parameters

`themeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTheme](CAMIPC.Application.ICamIpcTheme.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

