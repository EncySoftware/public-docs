# <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper"></a> Class ModelFormerWithPointWeldingItemsHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md).

<p>Template semantics: the <code>ClearanceXxx</code> / <code>EngageXxx</code> / <code>RetractXxx</code>
/ <code>FixVX</code> properties are read when a weld point is created (via
[AddWeldItemBefore(ComWrapper\<ICamApiModelFormerWithPointWeldingItems\>, ComWrapper\<ICamApiModelItem\>)](CAMAPI.DotnetHelper.ModelFormerWithPointWeldingItemsHelper.md#CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_AddWeldItemBefore_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelItem__) / [AddWeldItemAfter(ComWrapper\<ICamApiModelFormerWithPointWeldingItems\>, ComWrapper\<ICamApiModelItem\>)](CAMAPI.DotnetHelper.ModelFormerWithPointWeldingItemsHelper.md#CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_AddWeldItemAfter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelItem__)). Changing
them later does <b>not</b> retroactively update existing weld points.</p>

```csharp
public static class ModelFormerWithPointWeldingItemsHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithPointWeldingItemsHelper](CAMAPI.DotnetHelper.ModelFormerWithPointWeldingItemsHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_AddMoveItemAfter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelItem__"></a> AddMoveItemAfter\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>, ComWrapper<ICamApiModelItem\>\)

Insert a new move point after the given item.

```csharp
public static ComWrapper<ICamApiPointWeldingMoveItem> AddMoveItemAfter(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> formerCom, ComWrapper<ICamApiModelItem> afterItem)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

`afterItem` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPointWeldingMoveItem](CAMAPI.ModelFormerTypes.ICamApiPointWeldingMoveItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_AddMoveItemBefore_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelItem__"></a> AddMoveItemBefore\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>, ComWrapper<ICamApiModelItem\>\)

Insert a new move point before the given item.

```csharp
public static ComWrapper<ICamApiPointWeldingMoveItem> AddMoveItemBefore(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> formerCom, ComWrapper<ICamApiModelItem> beforeItem)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

`beforeItem` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPointWeldingMoveItem](CAMAPI.ModelFormerTypes.ICamApiPointWeldingMoveItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_AddWeldItemAfter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelItem__"></a> AddWeldItemAfter\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>, ComWrapper<ICamApiModelItem\>\)

Insert a new weld point after the given item.

```csharp
public static ComWrapper<ICamApiPointWeldingWeldItem> AddWeldItemAfter(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> formerCom, ComWrapper<ICamApiModelItem> afterItem)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

`afterItem` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPointWeldingWeldItem](CAMAPI.ModelFormerTypes.ICamApiPointWeldingWeldItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_AddWeldItemBefore_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelItem__"></a> AddWeldItemBefore\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>, ComWrapper<ICamApiModelItem\>\)

Insert a new weld point before the given item.

```csharp
public static ComWrapper<ICamApiPointWeldingWeldItem> AddWeldItemBefore(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> formerCom, ComWrapper<ICamApiModelItem> beforeItem)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

`beforeItem` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPointWeldingWeldItem](CAMAPI.ModelFormerTypes.ICamApiPointWeldingWeldItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_ClearItems_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__"></a> ClearItems\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>\)

Remove all move and weld points.

```csharp
public static void ClearItems(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_ClearanceAngle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__"></a> ClearanceAngle\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>\)

```csharp
public static double ClearanceAngle(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_ClearanceLength_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__"></a> ClearanceLength\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>\)

```csharp
public static double ClearanceLength(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_ClearanceMotionType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__"></a> ClearanceMotionType\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>\)

```csharp
public static TModelFormerPointWeldingMotionType ClearanceMotionType(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

#### Returns

 [TModelFormerPointWeldingMotionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingMotionType.md)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_ClearancePosType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__"></a> ClearancePosType\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>\)

```csharp
public static TModelFormerPointWeldingPositionType ClearancePosType(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

#### Returns

 [TModelFormerPointWeldingPositionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingPositionType.md)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_DeleteItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelItem__"></a> DeleteItem\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>, ComWrapper<ICamApiModelItem\>\)

Delete a move or weld point. Auto-created clearance/engage/retract sub-points cannot be deleted.

```csharp
public static void DeleteItem(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> formerCom, ComWrapper<ICamApiModelItem> item)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

`item` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_EngageAngle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__"></a> EngageAngle\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>\)

```csharp
public static double EngageAngle(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_EngageLength_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__"></a> EngageLength\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>\)

```csharp
public static double EngageLength(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_EngageMotionType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__"></a> EngageMotionType\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>\)

```csharp
public static TModelFormerPointWeldingMotionType EngageMotionType(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

#### Returns

 [TModelFormerPointWeldingMotionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingMotionType.md)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_EngagePosType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__"></a> EngagePosType\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>\)

```csharp
public static TModelFormerPointWeldingPositionType EngagePosType(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

#### Returns

 [TModelFormerPointWeldingPositionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingPositionType.md)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_FixVX_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__"></a> FixVX\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>\)

```csharp
public static bool FixVX(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_GetMoveItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__System_Int32_"></a> GetMoveItem\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>, int\)

Get move point by 0-based index (among move points only).

```csharp
public static ComWrapper<ICamApiPointWeldingMoveItem> GetMoveItem(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> formerCom, int index)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPointWeldingMoveItem](CAMAPI.ModelFormerTypes.ICamApiPointWeldingMoveItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_GetMoveItemCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__"></a> GetMoveItemCount\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>\)

Number of move points.

```csharp
public static int GetMoveItemCount(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_GetWeldItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__System_Int32_"></a> GetWeldItem\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>, int\)

Get weld point by 0-based index (among weld points only).

```csharp
public static ComWrapper<ICamApiPointWeldingWeldItem> GetWeldItem(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> formerCom, int index)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPointWeldingWeldItem](CAMAPI.ModelFormerTypes.ICamApiPointWeldingWeldItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_GetWeldItemCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__"></a> GetWeldItemCount\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>\)

Number of weld points.

```csharp
public static int GetWeldItemCount(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_MoveItems_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__"></a> MoveItems\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>\)

Enumerate all move points in order.

```csharp
public static IEnumerable<ComWrapper<ICamApiPointWeldingMoveItem>> MoveItems(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPointWeldingMoveItem](CAMAPI.ModelFormerTypes.ICamApiPointWeldingMoveItem.md)\>\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_RetractAngle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__"></a> RetractAngle\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>\)

```csharp
public static double RetractAngle(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_RetractLength_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__"></a> RetractLength\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>\)

```csharp
public static double RetractLength(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_RetractMotionType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__"></a> RetractMotionType\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>\)

```csharp
public static TModelFormerPointWeldingMotionType RetractMotionType(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

#### Returns

 [TModelFormerPointWeldingMotionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingMotionType.md)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_RetractPosType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__"></a> RetractPosType\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>\)

```csharp
public static TModelFormerPointWeldingPositionType RetractPosType(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

#### Returns

 [TModelFormerPointWeldingPositionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingPositionType.md)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetClearanceAngle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__System_Double_"></a> SetClearanceAngle\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>, double\)

```csharp
public static void SetClearanceAngle(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetClearanceLength_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__System_Double_"></a> SetClearanceLength\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>, double\)

```csharp
public static void SetClearanceLength(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetClearanceMotionType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__CAMAPI_ModelFormerTypes_TModelFormerPointWeldingMotionType_"></a> SetClearanceMotionType\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>, TModelFormerPointWeldingMotionType\)

```csharp
public static void SetClearanceMotionType(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com, TModelFormerPointWeldingMotionType value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

`value` [TModelFormerPointWeldingMotionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingMotionType.md)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetClearancePosType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__CAMAPI_ModelFormerTypes_TModelFormerPointWeldingPositionType_"></a> SetClearancePosType\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>, TModelFormerPointWeldingPositionType\)

```csharp
public static void SetClearancePosType(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com, TModelFormerPointWeldingPositionType value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

`value` [TModelFormerPointWeldingPositionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingPositionType.md)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetEngageAngle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__System_Double_"></a> SetEngageAngle\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>, double\)

```csharp
public static void SetEngageAngle(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetEngageLength_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__System_Double_"></a> SetEngageLength\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>, double\)

```csharp
public static void SetEngageLength(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetEngageMotionType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__CAMAPI_ModelFormerTypes_TModelFormerPointWeldingMotionType_"></a> SetEngageMotionType\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>, TModelFormerPointWeldingMotionType\)

```csharp
public static void SetEngageMotionType(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com, TModelFormerPointWeldingMotionType value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

`value` [TModelFormerPointWeldingMotionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingMotionType.md)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetEngagePosType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__CAMAPI_ModelFormerTypes_TModelFormerPointWeldingPositionType_"></a> SetEngagePosType\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>, TModelFormerPointWeldingPositionType\)

```csharp
public static void SetEngagePosType(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com, TModelFormerPointWeldingPositionType value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

`value` [TModelFormerPointWeldingPositionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingPositionType.md)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetFixVX_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__System_Boolean_"></a> SetFixVX\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>, bool\)

```csharp
public static void SetFixVX(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com, bool value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetRetractAngle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__System_Double_"></a> SetRetractAngle\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>, double\)

```csharp
public static void SetRetractAngle(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetRetractLength_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__System_Double_"></a> SetRetractLength\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>, double\)

```csharp
public static void SetRetractLength(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetRetractMotionType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__CAMAPI_ModelFormerTypes_TModelFormerPointWeldingMotionType_"></a> SetRetractMotionType\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>, TModelFormerPointWeldingMotionType\)

```csharp
public static void SetRetractMotionType(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com, TModelFormerPointWeldingMotionType value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

`value` [TModelFormerPointWeldingMotionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingMotionType.md)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetRetractPosType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__CAMAPI_ModelFormerTypes_TModelFormerPointWeldingPositionType_"></a> SetRetractPosType\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>, TModelFormerPointWeldingPositionType\)

```csharp
public static void SetRetractPosType(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> com, TModelFormerPointWeldingPositionType value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

`value` [TModelFormerPointWeldingPositionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingPositionType.md)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_WeldItems_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems__"></a> WeldItems\(ComWrapper<ICamApiModelFormerWithPointWeldingItems\>\)

Enumerate all weld points in order.

```csharp
public static IEnumerable<ComWrapper<ICamApiPointWeldingWeldItem>> WeldItems(this ComWrapper<ICamApiModelFormerWithPointWeldingItems> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPointWeldingItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPointWeldingItems.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPointWeldingWeldItem](CAMAPI.ModelFormerTypes.ICamApiPointWeldingWeldItem.md)\>\>

