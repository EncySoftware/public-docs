# <a id="CAMAPI_DotnetHelper_OperationCatalogHelper"></a> Class OperationCatalogHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiOperationCatalog](CAMAPI.Technologist.ICamApiOperationCatalog.md)

```csharp
public static class OperationCatalogHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[OperationCatalogHelper](CAMAPI.DotnetHelper.OperationCatalogHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_OperationCatalogHelper_Activate_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalog__"></a> Activate\(ComWrapper<ICamApiOperationCatalog\>\)

Make this catalog the active one

```csharp
public static void Activate(this ComWrapper<ICamApiOperationCatalog> catalogCom)
```

#### Parameters

`catalogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalog](CAMAPI.Technologist.ICamApiOperationCatalog.md)\>

### <a id="CAMAPI_DotnetHelper_OperationCatalogHelper_AddGroup_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalog__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogItem__System_Int32_System_String_"></a> AddGroup\(ComWrapper<ICamApiOperationCatalog\>, ComWrapper<ICamApiOperationCatalogItem\>?, int, string\)

Add a group under parent (null = top level) at the given index (out of range = append)

```csharp
public static ComWrapper<ICamApiOperationCatalogGroup> AddGroup(this ComWrapper<ICamApiOperationCatalog> catalogCom, ComWrapper<ICamApiOperationCatalogItem>? parent, int index, string caption)
```

#### Parameters

`catalogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalog](CAMAPI.Technologist.ICamApiOperationCatalog.md)\>

`parent` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogItem](CAMAPI.Technologist.ICamApiOperationCatalogItem.md)\>?

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogGroup](CAMAPI.Technologist.ICamApiOperationCatalogGroup.md)\>

### <a id="CAMAPI_DotnetHelper_OperationCatalogHelper_DeleteItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalog__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogItem__"></a> DeleteItem\(ComWrapper<ICamApiOperationCatalog\>, ComWrapper<ICamApiOperationCatalogItem\>\)

Delete item (a group or a user operation entry; standard operation entries cannot be deleted)

```csharp
public static void DeleteItem(this ComWrapper<ICamApiOperationCatalog> catalogCom, ComWrapper<ICamApiOperationCatalogItem> item)
```

#### Parameters

`catalogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalog](CAMAPI.Technologist.ICamApiOperationCatalog.md)\>

`item` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogItem](CAMAPI.Technologist.ICamApiOperationCatalogItem.md)\>

### <a id="CAMAPI_DotnetHelper_OperationCatalogHelper_EnumerateItems_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalog__"></a> EnumerateItems\(ComWrapper<ICamApiOperationCatalog\>\)

Enumerate all items of the catalog (groups and operations, depth-first)

```csharp
public static IEnumerable<ComWrapper<ICamApiOperationCatalogItem>> EnumerateItems(this ComWrapper<ICamApiOperationCatalog> catalogCom)
```

#### Parameters

`catalogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalog](CAMAPI.Technologist.ICamApiOperationCatalog.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogItem](CAMAPI.Technologist.ICamApiOperationCatalogItem.md)\>\>

### <a id="CAMAPI_DotnetHelper_OperationCatalogHelper_FindOperation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalog__System_String_"></a> FindOperation\(ComWrapper<ICamApiOperationCatalog\>, string\)

Find the operation entry for the given type id anywhere in the catalog; a null wrapper if not found

```csharp
public static ComWrapper<ICamApiOperationCatalogOperation> FindOperation(this ComWrapper<ICamApiOperationCatalog> catalogCom, string typeId)
```

#### Parameters

`catalogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalog](CAMAPI.Technologist.ICamApiOperationCatalog.md)\>

`typeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogOperation](CAMAPI.Technologist.ICamApiOperationCatalogOperation.md)\>

### <a id="CAMAPI_DotnetHelper_OperationCatalogHelper_GetItems_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalog__"></a> GetItems\(ComWrapper<ICamApiOperationCatalog\>\)

Get iterator over all items of the catalog

```csharp
public static ComWrapper<ICamApiOperationCatalogItemIterator> GetItems(this ComWrapper<ICamApiOperationCatalog> catalogCom)
```

#### Parameters

`catalogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalog](CAMAPI.Technologist.ICamApiOperationCatalog.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogItemIterator](CAMAPI.Technologist.ICamApiOperationCatalogItemIterator.md)\>

### <a id="CAMAPI_DotnetHelper_OperationCatalogHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalog__"></a> Id\(ComWrapper<ICamApiOperationCatalog\>\)

Unique identifier of the catalog

```csharp
public static string Id(this ComWrapper<ICamApiOperationCatalog> catalogCom)
```

#### Parameters

`catalogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalog](CAMAPI.Technologist.ICamApiOperationCatalog.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_OperationCatalogHelper_IsActive_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalog__"></a> IsActive\(ComWrapper<ICamApiOperationCatalog\>\)

Whether the catalog is the currently active one

```csharp
public static bool IsActive(this ComWrapper<ICamApiOperationCatalog> catalogCom)
```

#### Parameters

`catalogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalog](CAMAPI.Technologist.ICamApiOperationCatalog.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_OperationCatalogHelper_MoveItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalog__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogItem__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogItem__System_Int32_"></a> MoveItem\(ComWrapper<ICamApiOperationCatalog\>, ComWrapper<ICamApiOperationCatalogItem\>, ComWrapper<ICamApiOperationCatalogItem\>?, int\)

Move item under newParent (null = top level) to the given index

```csharp
public static void MoveItem(this ComWrapper<ICamApiOperationCatalog> catalogCom, ComWrapper<ICamApiOperationCatalogItem> item, ComWrapper<ICamApiOperationCatalogItem>? newParent, int index)
```

#### Parameters

`catalogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalog](CAMAPI.Technologist.ICamApiOperationCatalog.md)\>

`item` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogItem](CAMAPI.Technologist.ICamApiOperationCatalogItem.md)\>

`newParent` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogItem](CAMAPI.Technologist.ICamApiOperationCatalogItem.md)\>?

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_OperationCatalogHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalog__"></a> Name\(ComWrapper<ICamApiOperationCatalog\>\)

Catalog name shown in the configurations list

```csharp
public static string Name(this ComWrapper<ICamApiOperationCatalog> catalogCom)
```

#### Parameters

`catalogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalog](CAMAPI.Technologist.ICamApiOperationCatalog.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_OperationCatalogHelper_SetName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalog__System_String_"></a> SetName\(ComWrapper<ICamApiOperationCatalog\>, string\)

Rename the catalog

```csharp
public static void SetName(this ComWrapper<ICamApiOperationCatalog> catalogCom, string value)
```

#### Parameters

`catalogCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalog](CAMAPI.Technologist.ICamApiOperationCatalog.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

