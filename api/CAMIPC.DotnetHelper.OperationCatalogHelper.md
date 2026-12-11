# <a id="CAMIPC_DotnetHelper_OperationCatalogHelper"></a> Class OperationCatalogHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcOperationCatalog](CAMIPC.Technologist.ICamIpcOperationCatalog.md)

```csharp
public static class OperationCatalogHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[OperationCatalogHelper](CAMIPC.DotnetHelper.OperationCatalogHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_OperationCatalogHelper_Activate_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalog__"></a> Activate\(ComWrapper<ICamIpcOperationCatalog\>\)

Make this catalog the active one

```csharp
public static void Activate(this ComWrapper<ICamIpcOperationCatalog> catalogCom)
```

#### Parameters

`catalogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalog](CAMIPC.Technologist.ICamIpcOperationCatalog.md)\>

### <a id="CAMIPC_DotnetHelper_OperationCatalogHelper_AddGroup_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalog__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogItem__System_Int32_System_String_"></a> AddGroup\(ComWrapper<ICamIpcOperationCatalog\>, ComWrapper<ICamIpcOperationCatalogItem\>?, int, string\)

Add a group under parent (null = top level) at the given index (out of range = append)

```csharp
public static ComWrapper<ICamIpcOperationCatalogGroup> AddGroup(this ComWrapper<ICamIpcOperationCatalog> catalogCom, ComWrapper<ICamIpcOperationCatalogItem>? parent, int index, string caption)
```

#### Parameters

`catalogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalog](CAMIPC.Technologist.ICamIpcOperationCatalog.md)\>

`parent` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogItem](CAMIPC.Technologist.ICamIpcOperationCatalogItem.md)\>?

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogGroup](CAMIPC.Technologist.ICamIpcOperationCatalogGroup.md)\>

### <a id="CAMIPC_DotnetHelper_OperationCatalogHelper_DeleteItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalog__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogItem__"></a> DeleteItem\(ComWrapper<ICamIpcOperationCatalog\>, ComWrapper<ICamIpcOperationCatalogItem\>\)

Delete item (a group or a user operation entry)

```csharp
public static void DeleteItem(this ComWrapper<ICamIpcOperationCatalog> catalogCom, ComWrapper<ICamIpcOperationCatalogItem> item)
```

#### Parameters

`catalogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalog](CAMIPC.Technologist.ICamIpcOperationCatalog.md)\>

`item` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogItem](CAMIPC.Technologist.ICamIpcOperationCatalogItem.md)\>

### <a id="CAMIPC_DotnetHelper_OperationCatalogHelper_EnumerateItems_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalog__"></a> EnumerateItems\(ComWrapper<ICamIpcOperationCatalog\>\)

Enumerate all items of the catalog (groups and operations, depth-first)

```csharp
public static IEnumerable<ComWrapper<ICamIpcOperationCatalogItem>> EnumerateItems(this ComWrapper<ICamIpcOperationCatalog> catalogCom)
```

#### Parameters

`catalogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalog](CAMIPC.Technologist.ICamIpcOperationCatalog.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogItem](CAMIPC.Technologist.ICamIpcOperationCatalogItem.md)\>\>

### <a id="CAMIPC_DotnetHelper_OperationCatalogHelper_FindOperation_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalog__System_String_"></a> FindOperation\(ComWrapper<ICamIpcOperationCatalog\>, string\)

Find the operation entry for the given type id anywhere in the catalog; a null wrapper if not found

```csharp
public static ComWrapper<ICamIpcOperationCatalogOperation> FindOperation(this ComWrapper<ICamIpcOperationCatalog> catalogCom, string typeId)
```

#### Parameters

`catalogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalog](CAMIPC.Technologist.ICamIpcOperationCatalog.md)\>

`typeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogOperation](CAMIPC.Technologist.ICamIpcOperationCatalogOperation.md)\>

### <a id="CAMIPC_DotnetHelper_OperationCatalogHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalog__"></a> Id\(ComWrapper<ICamIpcOperationCatalog\>\)

Unique identifier of the catalog

```csharp
public static string Id(this ComWrapper<ICamIpcOperationCatalog> catalogCom)
```

#### Parameters

`catalogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalog](CAMIPC.Technologist.ICamIpcOperationCatalog.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_OperationCatalogHelper_IsActive_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalog__"></a> IsActive\(ComWrapper<ICamIpcOperationCatalog\>\)

Whether the catalog is the currently active one

```csharp
public static bool IsActive(this ComWrapper<ICamIpcOperationCatalog> catalogCom)
```

#### Parameters

`catalogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalog](CAMIPC.Technologist.ICamIpcOperationCatalog.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_OperationCatalogHelper_MoveItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalog__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogItem__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogItem__System_Int32_"></a> MoveItem\(ComWrapper<ICamIpcOperationCatalog\>, ComWrapper<ICamIpcOperationCatalogItem\>, ComWrapper<ICamIpcOperationCatalogItem\>?, int\)

Move item under newParent (null = top level) to the given index

```csharp
public static void MoveItem(this ComWrapper<ICamIpcOperationCatalog> catalogCom, ComWrapper<ICamIpcOperationCatalogItem> item, ComWrapper<ICamIpcOperationCatalogItem>? newParent, int index)
```

#### Parameters

`catalogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalog](CAMIPC.Technologist.ICamIpcOperationCatalog.md)\>

`item` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogItem](CAMIPC.Technologist.ICamIpcOperationCatalogItem.md)\>

`newParent` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogItem](CAMIPC.Technologist.ICamIpcOperationCatalogItem.md)\>?

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_OperationCatalogHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalog__"></a> Name\(ComWrapper<ICamIpcOperationCatalog\>\)

Catalog name shown in the configurations list

```csharp
public static string Name(this ComWrapper<ICamIpcOperationCatalog> catalogCom)
```

#### Parameters

`catalogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalog](CAMIPC.Technologist.ICamIpcOperationCatalog.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_OperationCatalogHelper_SetName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalog__System_String_"></a> SetName\(ComWrapper<ICamIpcOperationCatalog\>, string\)

Rename the catalog

```csharp
public static void SetName(this ComWrapper<ICamIpcOperationCatalog> catalogCom, string value)
```

#### Parameters

`catalogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalog](CAMIPC.Technologist.ICamIpcOperationCatalog.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

