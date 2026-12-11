# <a id="CAMAPI_DotnetHelper_ThemeListHelper"></a> Class ThemeListHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiThemeList](CAMAPI.Application.ICamApiThemeList.md)

```csharp
public static class ThemeListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ThemeListHelper](CAMAPI.DotnetHelper.ThemeListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ThemeListHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiThemeList__"></a> Count\(ComWrapper<ICamApiThemeList\>\)

Number of themes

```csharp
public static int Count(this ComWrapper<ICamApiThemeList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThemeList](CAMAPI.Application.ICamApiThemeList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ThemeListHelper_EnumerateThemes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiThemeList__"></a> EnumerateThemes\(ComWrapper<ICamApiThemeList\>\)

Iterates over all themes in the order of their indexes.
Each item is disposed by the enumerator after the caller's loop body — do not dispose manually.

```csharp
public static IEnumerable<ComWrapper<ICamApiThemeInfo>> EnumerateThemes(this ComWrapper<ICamApiThemeList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThemeList](CAMAPI.Application.ICamApiThemeList.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThemeInfo](CAMAPI.Application.ICamApiThemeInfo.md)\>\>

### <a id="CAMAPI_DotnetHelper_ThemeListHelper_Item_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiThemeList__System_Int32_"></a> Item\(ComWrapper<ICamApiThemeList\>, int\)

Theme by its index from 0, the same as [Index(ComWrapper\<ICamApiThemeInfo\>)](CAMAPI.DotnetHelper.ThemeInfoHelper.md#CAMAPI_DotnetHelper_ThemeInfoHelper_Index_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiThemeInfo__)

```csharp
public static ComWrapper<ICamApiThemeInfo> Item(this ComWrapper<ICamApiThemeList> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThemeList](CAMAPI.Application.ICamApiThemeList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThemeInfo](CAMAPI.Application.ICamApiThemeInfo.md)\>

