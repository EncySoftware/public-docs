# <a id="CAMIPC_DotnetHelper_ModelFormerWithPnPItemsHelper"></a> Class ModelFormerWithPnPItemsHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcModelFormerWithPnPItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPnPItems.md)

```csharp
public static class ModelFormerWithPnPItemsHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithPnPItemsHelper](CAMIPC.DotnetHelper.ModelFormerWithPnPItemsHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPnPItemsHelper_AddMoveItemAfter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPnPItems__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelItem__"></a> AddMoveItemAfter\(ComWrapper<ICamIpcModelFormerWithPnPItems\>, ComWrapper<ICamIpcModelItem\>\)

Inserts a new intermediate move point after the given item.

```csharp
public static ComWrapper<ICamIpcPnPMoveItem> AddMoveItemAfter(this ComWrapper<ICamIpcModelFormerWithPnPItems> formerCom, ComWrapper<ICamIpcModelItem> afterItem)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPnPItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPnPItems.md)\>

`afterItem` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPnPMoveItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPnPItemsHelper_AddMoveItemBefore_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPnPItems__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelItem__"></a> AddMoveItemBefore\(ComWrapper<ICamIpcModelFormerWithPnPItems\>, ComWrapper<ICamIpcModelItem\>\)

Inserts a new intermediate move point before the given item.

```csharp
public static ComWrapper<ICamIpcPnPMoveItem> AddMoveItemBefore(this ComWrapper<ICamIpcModelFormerWithPnPItems> formerCom, ComWrapper<ICamIpcModelItem> beforeItem)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPnPItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPnPItems.md)\>

`beforeItem` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPnPMoveItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPnPItemsHelper_ClearMovePointItems_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPnPItems__"></a> ClearMovePointItems\(ComWrapper<ICamIpcModelFormerWithPnPItems\>\)

Removes all move point items from the job assignment.

```csharp
public static void ClearMovePointItems(this ComWrapper<ICamIpcModelFormerWithPnPItems> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPnPItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPnPItems.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPnPItemsHelper_DeleteMovePointItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPnPItems__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelItem__"></a> DeleteMovePointItem\(ComWrapper<ICamIpcModelFormerWithPnPItems\>, ComWrapper<ICamIpcModelItem\>\)

Deletes the given move point item from the PNP job assignment.

```csharp
public static void DeleteMovePointItem(this ComWrapper<ICamIpcModelFormerWithPnPItems> formerCom, ComWrapper<ICamIpcModelItem> item)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPnPItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPnPItems.md)\>

`item` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPnPItemsHelper_GetEndItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPnPItems__"></a> GetEndItem\(ComWrapper<ICamIpcModelFormerWithPnPItems\>\)

Returns the end item (return point after placing).

```csharp
public static ComWrapper<ICamIpcPnPEndItem> GetEndItem(this ComWrapper<ICamIpcModelFormerWithPnPItems> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPnPItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPnPItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPEndItem](CAMIPC.ModelFormerTypes.ICamIpcPnPEndItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPnPItemsHelper_GetMoveItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPnPItems__System_Int32_"></a> GetMoveItem\(ComWrapper<ICamIpcModelFormerWithPnPItems\>, int\)

Returns the intermediate move point at the given zero-based index.

```csharp
public static ComWrapper<ICamIpcPnPMoveItem> GetMoveItem(this ComWrapper<ICamIpcModelFormerWithPnPItems> formerCom, int index)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPnPItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPnPItems.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPnPMoveItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPnPItemsHelper_GetMoveItemCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPnPItems__"></a> GetMoveItemCount\(ComWrapper<ICamIpcModelFormerWithPnPItems\>\)

Returns the number of intermediate move points.

```csharp
public static int GetMoveItemCount(this ComWrapper<ICamIpcModelFormerWithPnPItems> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPnPItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPnPItems.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPnPItemsHelper_GetPickItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPnPItems__"></a> GetPickItem\(ComWrapper<ICamIpcModelFormerWithPnPItems\>\)

Returns the pick item (where the robot picks up the workpiece).

```csharp
public static ComWrapper<ICamIpcPnPPickItem> GetPickItem(this ComWrapper<ICamIpcModelFormerWithPnPItems> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPnPItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPnPItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPPickItem](CAMIPC.ModelFormerTypes.ICamIpcPnPPickItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPnPItemsHelper_GetPlaceItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPnPItems__"></a> GetPlaceItem\(ComWrapper<ICamIpcModelFormerWithPnPItems\>\)

Returns the place item (where the robot places the workpiece).

```csharp
public static ComWrapper<ICamIpcPnPPlaceItem> GetPlaceItem(this ComWrapper<ICamIpcModelFormerWithPnPItems> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPnPItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPnPItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPPlaceItem](CAMIPC.ModelFormerTypes.ICamIpcPnPPlaceItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPnPItemsHelper_GetStartItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPnPItems__"></a> GetStartItem\(ComWrapper<ICamIpcModelFormerWithPnPItems\>\)

Returns the start item (origin point of the operation).

```csharp
public static ComWrapper<ICamIpcPnPStartItem> GetStartItem(this ComWrapper<ICamIpcModelFormerWithPnPItems> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPnPItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPnPItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPStartItem](CAMIPC.ModelFormerTypes.ICamIpcPnPStartItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPnPItemsHelper_MoveItems_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPnPItems__"></a> MoveItems\(ComWrapper<ICamIpcModelFormerWithPnPItems\>\)

Enumerates all intermediate move points in order.

```csharp
public static IEnumerable<ComWrapper<ICamIpcPnPMoveItem>> MoveItems(this ComWrapper<ICamIpcModelFormerWithPnPItems> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPnPItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPnPItems.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPnPMoveItem.md)\>\>

