# <a id="CAMAPI_DotnetHelper_ThemeHelper"></a> Class ThemeHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Extension methods over [ICamApiTheme](CAMAPI.Application.ICamApiTheme.md). Plugins normally
obtain the theme via <code>appCom.Theme()</code>.

```csharp
public static class ThemeHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ThemeHelper](CAMAPI.DotnetHelper.ThemeHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ThemeHelper_GetColor_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiTheme__CAMAPI_Application_TCamApiColorKind_"></a> GetColor\(ComWrapper<ICamApiTheme\>, TCamApiColorKind\)

Read color value (TColor as integer, BGR layout) for the
requested palette slot.

```csharp
public static int GetColor(this ComWrapper<ICamApiTheme> themeCom, TCamApiColorKind colorKind)
```

#### Parameters

`themeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTheme](CAMAPI.Application.ICamApiTheme.md)\>

`colorKind` [TCamApiColorKind](CAMAPI.Application.TCamApiColorKind.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ThemeHelper_Index_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiTheme__"></a> Index\(ComWrapper<ICamApiTheme\>\)

Index of the theme in the list <code>appCom.GetThemes()</code> gives,
the value <code>appCom.SetTheme</code> takes.

```csharp
public static int Index(this ComWrapper<ICamApiTheme> themeCom)
```

#### Parameters

`themeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTheme](CAMAPI.Application.ICamApiTheme.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ThemeHelper_IsDark_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiTheme__"></a> IsDark\(ComWrapper<ICamApiTheme\>\)

True if the active theme uses a dark background palette.
Cannot be derived from Kind alone - a single Kind may have
both dark and light variants.

```csharp
public static bool IsDark(this ComWrapper<ICamApiTheme> themeCom)
```

#### Parameters

`themeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTheme](CAMAPI.Application.ICamApiTheme.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ThemeHelper_Kind_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiTheme__"></a> Kind\(ComWrapper<ICamApiTheme\>\)

UI engine family the theme belongs to.

```csharp
public static TCamApiThemeKind Kind(this ComWrapper<ICamApiTheme> themeCom)
```

#### Parameters

`themeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTheme](CAMAPI.Application.ICamApiTheme.md)\>

#### Returns

 [TCamApiThemeKind](CAMAPI.Application.TCamApiThemeKind.md)

### <a id="CAMAPI_DotnetHelper_ThemeHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiTheme__"></a> Name\(ComWrapper<ICamApiTheme\>\)

Theme variant name (e.g. "White", "Outer_Space"). "Unknown" if the
host's ThemeIndex is outside the set known to this SDK version.

```csharp
public static string Name(this ComWrapper<ICamApiTheme> themeCom)
```

#### Parameters

`themeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTheme](CAMAPI.Application.ICamApiTheme.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

