# <a id="CAMAPI_DotnetHelper_OperationCatalogListHelper"></a> Class OperationCatalogListHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiOperationCatalogList](CAMAPI.Technologist.ICamApiOperationCatalogList.md)

```csharp
public static class OperationCatalogListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[OperationCatalogListHelper](CAMAPI.DotnetHelper.OperationCatalogListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_OperationCatalogListHelper_BeginUpdate_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogList__"></a> BeginUpdate\(ComWrapper<ICamApiOperationCatalogList\>\)

Begin a batch of edits: persisting is deferred until the matching EndUpdate. Calls may be nested

```csharp
public static void BeginUpdate(this ComWrapper<ICamApiOperationCatalogList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogList](CAMAPI.Technologist.ICamApiOperationCatalogList.md)\>

### <a id="CAMAPI_DotnetHelper_OperationCatalogListHelper_Catalog_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogList__System_Int32_"></a> Catalog\(ComWrapper<ICamApiOperationCatalogList\>, int\)

Get catalog by index (0..Count-1)

```csharp
public static ComWrapper<ICamApiOperationCatalog> Catalog(this ComWrapper<ICamApiOperationCatalogList> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogList](CAMAPI.Technologist.ICamApiOperationCatalogList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalog](CAMAPI.Technologist.ICamApiOperationCatalog.md)\>

### <a id="CAMAPI_DotnetHelper_OperationCatalogListHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogList__"></a> Count\(ComWrapper<ICamApiOperationCatalogList\>\)

Number of catalogs

```csharp
public static int Count(this ComWrapper<ICamApiOperationCatalogList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogList](CAMAPI.Technologist.ICamApiOperationCatalogList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_OperationCatalogListHelper_CreateCatalog_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogList__System_String_"></a> CreateCatalog\(ComWrapper<ICamApiOperationCatalogList\>, string\)

Create a new catalog as a copy of the currently active one

```csharp
public static ComWrapper<ICamApiOperationCatalog> CreateCatalog(this ComWrapper<ICamApiOperationCatalogList> listCom, string name)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogList](CAMAPI.Technologist.ICamApiOperationCatalogList.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalog](CAMAPI.Technologist.ICamApiOperationCatalog.md)\>

### <a id="CAMAPI_DotnetHelper_OperationCatalogListHelper_DeleteCatalog_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogList__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalog__"></a> DeleteCatalog\(ComWrapper<ICamApiOperationCatalogList\>, ComWrapper<ICamApiOperationCatalog\>\)

Delete the given catalog

```csharp
public static void DeleteCatalog(this ComWrapper<ICamApiOperationCatalogList> listCom, ComWrapper<ICamApiOperationCatalog> catalog)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogList](CAMAPI.Technologist.ICamApiOperationCatalogList.md)\>

`catalog` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalog](CAMAPI.Technologist.ICamApiOperationCatalog.md)\>

### <a id="CAMAPI_DotnetHelper_OperationCatalogListHelper_EndUpdate_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogList__"></a> EndUpdate\(ComWrapper<ICamApiOperationCatalogList\>\)

End a batch of edits, persisting the accumulated changes when the outermost pair closes

```csharp
public static void EndUpdate(this ComWrapper<ICamApiOperationCatalogList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogList](CAMAPI.Technologist.ICamApiOperationCatalogList.md)\>

### <a id="CAMAPI_DotnetHelper_OperationCatalogListHelper_EnumerateCatalogs_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogList__"></a> EnumerateCatalogs\(ComWrapper<ICamApiOperationCatalogList\>\)

Enumerate all catalogs

```csharp
public static IEnumerable<ComWrapper<ICamApiOperationCatalog>> EnumerateCatalogs(this ComWrapper<ICamApiOperationCatalogList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogList](CAMAPI.Technologist.ICamApiOperationCatalogList.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalog](CAMAPI.Technologist.ICamApiOperationCatalog.md)\>\>

### <a id="CAMAPI_DotnetHelper_OperationCatalogListHelper_Export_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogList__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalog__System_String_"></a> Export\(ComWrapper<ICamApiOperationCatalogList\>, ComWrapper<ICamApiOperationCatalog\>, string\)

Export the given catalog to a .zip file

```csharp
public static void Export(this ComWrapper<ICamApiOperationCatalogList> listCom, ComWrapper<ICamApiOperationCatalog> catalog, string filePath)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogList](CAMAPI.Technologist.ICamApiOperationCatalogList.md)\>

`catalog` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalog](CAMAPI.Technologist.ICamApiOperationCatalog.md)\>

`filePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_OperationCatalogListHelper_Import_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogList__System_String_"></a> Import\(ComWrapper<ICamApiOperationCatalogList\>, string\)

Import catalogs from a .zip file; imported catalogs appear in the list

```csharp
public static void Import(this ComWrapper<ICamApiOperationCatalogList> listCom, string filePath)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogList](CAMAPI.Technologist.ICamApiOperationCatalogList.md)\>

`filePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

