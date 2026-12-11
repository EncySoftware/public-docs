# <a id="CAMIPC_DotnetHelper_ThemeListHelper"></a> Class ThemeListHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcThemeList](CAMIPC.Application.ICamIpcThemeList.md)

```csharp
public static class ThemeListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ThemeListHelper](CAMIPC.DotnetHelper.ThemeListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ThemeListHelper_EnumerateThemes_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcThemeList__"></a> EnumerateThemes\(ComWrapper<ICamIpcThemeList\>\)

Iterates over all themes in the order of their indexes.
Each item is disposed by the enumerator after the caller's loop body — do not dispose manually.

```csharp
public static IEnumerable<ComWrapper<ICamIpcThemeInfo>> EnumerateThemes(this ComWrapper<ICamIpcThemeList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThemeList](CAMIPC.Application.ICamIpcThemeList.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThemeInfo](CAMIPC.Application.ICamIpcThemeInfo.md)\>\>

### <a id="CAMIPC_DotnetHelper_ThemeListHelper_GetCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcThemeList__"></a> GetCount\(ComWrapper<ICamIpcThemeList\>\)

Number of themes

```csharp
public static int GetCount(this ComWrapper<ICamIpcThemeList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThemeList](CAMIPC.Application.ICamIpcThemeList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ThemeListHelper_GetItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcThemeList__System_Int32_"></a> GetItem\(ComWrapper<ICamIpcThemeList\>, int\)

Theme by its index from 0, the same as [GetIndex(ComWrapper\<ICamIpcThemeInfo\>)](CAMIPC.DotnetHelper.ThemeInfoHelper.md#CAMIPC_DotnetHelper_ThemeInfoHelper_GetIndex_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcThemeInfo__)

```csharp
public static ComWrapper<ICamIpcThemeInfo> GetItem(this ComWrapper<ICamIpcThemeList> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThemeList](CAMIPC.Application.ICamIpcThemeList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThemeInfo](CAMIPC.Application.ICamIpcThemeInfo.md)\>

