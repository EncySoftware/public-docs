# <a id="CAMAPI_DotnetHelper_ModelFormerWithPnPItemsHelper"></a> Class ModelFormerWithPnPItemsHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelFormerWithPnPItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPnPItems.md)

```csharp
public static class ModelFormerWithPnPItemsHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithPnPItemsHelper](CAMAPI.DotnetHelper.ModelFormerWithPnPItemsHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPnPItemsHelper_AddMoveItemAfter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPnPItems__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelItem__"></a> AddMoveItemAfter\(ComWrapper<ICamApiModelFormerWithPnPItems\>, ComWrapper<ICamApiModelItem\>\)

Inserts a new intermediate move point after the given item.

```csharp
public static ComWrapper<ICamApiPnPMoveItem> AddMoveItemAfter(this ComWrapper<ICamApiModelFormerWithPnPItems> formerCom, ComWrapper<ICamApiModelItem> afterItem)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPnPItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPnPItems.md)\>

`afterItem` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPMoveItem](CAMAPI.ModelFormerTypes.ICamApiPnPMoveItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPnPItemsHelper_AddMoveItemBefore_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPnPItems__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelItem__"></a> AddMoveItemBefore\(ComWrapper<ICamApiModelFormerWithPnPItems\>, ComWrapper<ICamApiModelItem\>\)

Inserts a new intermediate move point before the given item.

```csharp
public static ComWrapper<ICamApiPnPMoveItem> AddMoveItemBefore(this ComWrapper<ICamApiModelFormerWithPnPItems> formerCom, ComWrapper<ICamApiModelItem> beforeItem)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPnPItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPnPItems.md)\>

`beforeItem` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPMoveItem](CAMAPI.ModelFormerTypes.ICamApiPnPMoveItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPnPItemsHelper_ClearMovePointItems_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPnPItems__"></a> ClearMovePointItems\(ComWrapper<ICamApiModelFormerWithPnPItems\>\)

Removes all move points from the job assignment.

```csharp
public static void ClearMovePointItems(this ComWrapper<ICamApiModelFormerWithPnPItems> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPnPItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPnPItems.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPnPItemsHelper_DeleteMovePointItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPnPItems__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelItem__"></a> DeleteMovePointItem\(ComWrapper<ICamApiModelFormerWithPnPItems\>, ComWrapper<ICamApiModelItem\>\)

Deletes a move point from the PNP job assignment.

```csharp
public static void DeleteMovePointItem(this ComWrapper<ICamApiModelFormerWithPnPItems> formerCom, ComWrapper<ICamApiModelItem> item)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPnPItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPnPItems.md)\>

`item` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPnPItemsHelper_GetEndItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPnPItems__"></a> GetEndItem\(ComWrapper<ICamApiModelFormerWithPnPItems\>\)

Returns the end item (return point after placing).

```csharp
public static ComWrapper<ICamApiPnPEndItem> GetEndItem(this ComWrapper<ICamApiModelFormerWithPnPItems> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPnPItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPnPItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPEndItem](CAMAPI.ModelFormerTypes.ICamApiPnPEndItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPnPItemsHelper_GetMoveItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPnPItems__System_Int32_"></a> GetMoveItem\(ComWrapper<ICamApiModelFormerWithPnPItems\>, int\)

Returns the intermediate move point at the given zero-based index.

```csharp
public static ComWrapper<ICamApiPnPMoveItem> GetMoveItem(this ComWrapper<ICamApiModelFormerWithPnPItems> formerCom, int index)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPnPItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPnPItems.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPMoveItem](CAMAPI.ModelFormerTypes.ICamApiPnPMoveItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPnPItemsHelper_GetMoveItemCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPnPItems__"></a> GetMoveItemCount\(ComWrapper<ICamApiModelFormerWithPnPItems\>\)

Returns the number of intermediate move points.

```csharp
public static int GetMoveItemCount(this ComWrapper<ICamApiModelFormerWithPnPItems> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPnPItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPnPItems.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPnPItemsHelper_GetPickItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPnPItems__"></a> GetPickItem\(ComWrapper<ICamApiModelFormerWithPnPItems\>\)

Returns the pick item (where the robot picks up the workpiece).

```csharp
public static ComWrapper<ICamApiPnPPickItem> GetPickItem(this ComWrapper<ICamApiModelFormerWithPnPItems> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPnPItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPnPItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPPickItem](CAMAPI.ModelFormerTypes.ICamApiPnPPickItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPnPItemsHelper_GetPlaceItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPnPItems__"></a> GetPlaceItem\(ComWrapper<ICamApiModelFormerWithPnPItems\>\)

Returns the place item (where the robot places the workpiece).

```csharp
public static ComWrapper<ICamApiPnPPlaceItem> GetPlaceItem(this ComWrapper<ICamApiModelFormerWithPnPItems> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPnPItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPnPItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPPlaceItem](CAMAPI.ModelFormerTypes.ICamApiPnPPlaceItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPnPItemsHelper_GetStartItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPnPItems__"></a> GetStartItem\(ComWrapper<ICamApiModelFormerWithPnPItems\>\)

Returns the start item (origin point of the operation).

```csharp
public static ComWrapper<ICamApiPnPStartItem> GetStartItem(this ComWrapper<ICamApiModelFormerWithPnPItems> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPnPItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPnPItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPStartItem](CAMAPI.ModelFormerTypes.ICamApiPnPStartItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPnPItemsHelper_MoveItems_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPnPItems__"></a> MoveItems\(ComWrapper<ICamApiModelFormerWithPnPItems\>\)

Enumerates all intermediate move points in order.

```csharp
public static IEnumerable<ComWrapper<ICamApiPnPMoveItem>> MoveItems(this ComWrapper<ICamApiModelFormerWithPnPItems> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPnPItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPnPItems.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPMoveItem](CAMAPI.ModelFormerTypes.ICamApiPnPMoveItem.md)\>\>

