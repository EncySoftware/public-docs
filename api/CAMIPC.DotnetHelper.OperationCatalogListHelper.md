# <a id="CAMIPC_DotnetHelper_OperationCatalogListHelper"></a> Class OperationCatalogListHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcOperationCatalogList](CAMIPC.Technologist.ICamIpcOperationCatalogList.md)

```csharp
public static class OperationCatalogListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[OperationCatalogListHelper](CAMIPC.DotnetHelper.OperationCatalogListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_OperationCatalogListHelper_BeginUpdate_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogList__"></a> BeginUpdate\(ComWrapper<ICamIpcOperationCatalogList\>\)

Begin a batch of edits: persisting is deferred until the matching EndUpdate

```csharp
public static void BeginUpdate(this ComWrapper<ICamIpcOperationCatalogList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogList](CAMIPC.Technologist.ICamIpcOperationCatalogList.md)\>

### <a id="CAMIPC_DotnetHelper_OperationCatalogListHelper_Catalog_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogList__System_Int32_"></a> Catalog\(ComWrapper<ICamIpcOperationCatalogList\>, int\)

Get catalog by index (0..Count-1)

```csharp
public static ComWrapper<ICamIpcOperationCatalog> Catalog(this ComWrapper<ICamIpcOperationCatalogList> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogList](CAMIPC.Technologist.ICamIpcOperationCatalogList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalog](CAMIPC.Technologist.ICamIpcOperationCatalog.md)\>

### <a id="CAMIPC_DotnetHelper_OperationCatalogListHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogList__"></a> Count\(ComWrapper<ICamIpcOperationCatalogList\>\)

Number of catalogs

```csharp
public static int Count(this ComWrapper<ICamIpcOperationCatalogList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogList](CAMIPC.Technologist.ICamIpcOperationCatalogList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_OperationCatalogListHelper_CreateCatalog_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogList__System_String_"></a> CreateCatalog\(ComWrapper<ICamIpcOperationCatalogList\>, string\)

Create a new catalog as a copy of the currently active one

```csharp
public static ComWrapper<ICamIpcOperationCatalog> CreateCatalog(this ComWrapper<ICamIpcOperationCatalogList> listCom, string name)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogList](CAMIPC.Technologist.ICamIpcOperationCatalogList.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalog](CAMIPC.Technologist.ICamIpcOperationCatalog.md)\>

### <a id="CAMIPC_DotnetHelper_OperationCatalogListHelper_DeleteCatalog_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogList__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalog__"></a> DeleteCatalog\(ComWrapper<ICamIpcOperationCatalogList\>, ComWrapper<ICamIpcOperationCatalog\>\)

Delete the given catalog

```csharp
public static void DeleteCatalog(this ComWrapper<ICamIpcOperationCatalogList> listCom, ComWrapper<ICamIpcOperationCatalog> catalog)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogList](CAMIPC.Technologist.ICamIpcOperationCatalogList.md)\>

`catalog` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalog](CAMIPC.Technologist.ICamIpcOperationCatalog.md)\>

### <a id="CAMIPC_DotnetHelper_OperationCatalogListHelper_EndUpdate_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogList__"></a> EndUpdate\(ComWrapper<ICamIpcOperationCatalogList\>\)

End a batch of edits, persisting the accumulated changes when the outermost pair closes

```csharp
public static void EndUpdate(this ComWrapper<ICamIpcOperationCatalogList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogList](CAMIPC.Technologist.ICamIpcOperationCatalogList.md)\>

### <a id="CAMIPC_DotnetHelper_OperationCatalogListHelper_EnumerateCatalogs_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogList__"></a> EnumerateCatalogs\(ComWrapper<ICamIpcOperationCatalogList\>\)

Enumerate all catalogs

```csharp
public static IEnumerable<ComWrapper<ICamIpcOperationCatalog>> EnumerateCatalogs(this ComWrapper<ICamIpcOperationCatalogList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogList](CAMIPC.Technologist.ICamIpcOperationCatalogList.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalog](CAMIPC.Technologist.ICamIpcOperationCatalog.md)\>\>

### <a id="CAMIPC_DotnetHelper_OperationCatalogListHelper_Export_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogList__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalog__System_String_"></a> Export\(ComWrapper<ICamIpcOperationCatalogList\>, ComWrapper<ICamIpcOperationCatalog\>, string\)

Export the given catalog to a .zip file

```csharp
public static void Export(this ComWrapper<ICamIpcOperationCatalogList> listCom, ComWrapper<ICamIpcOperationCatalog> catalog, string filePath)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogList](CAMIPC.Technologist.ICamIpcOperationCatalogList.md)\>

`catalog` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalog](CAMIPC.Technologist.ICamIpcOperationCatalog.md)\>

`filePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_OperationCatalogListHelper_Import_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogList__System_String_"></a> Import\(ComWrapper<ICamIpcOperationCatalogList\>, string\)

Import catalogs from a .zip file; imported catalogs appear in the list

```csharp
public static void Import(this ComWrapper<ICamIpcOperationCatalogList> listCom, string filePath)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogList](CAMIPC.Technologist.ICamIpcOperationCatalogList.md)\>

`filePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

