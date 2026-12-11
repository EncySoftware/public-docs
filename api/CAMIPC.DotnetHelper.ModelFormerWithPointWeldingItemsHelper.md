# <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper"></a> Class ModelFormerWithPointWeldingItemsHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md).
<p>Template semantics: the <code>ClearanceXxx</code> / <code>EngageXxx</code> / <code>RetractXxx</code> /
<code>FixVX</code> properties are read when a weld point is created. Changing them later does
not retroactively update existing weld points.</p>

```csharp
public static class ModelFormerWithPointWeldingItemsHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithPointWeldingItemsHelper](CAMIPC.DotnetHelper.ModelFormerWithPointWeldingItemsHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_AddMoveItemAfter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelItem__"></a> AddMoveItemAfter\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>, ComWrapper<ICamIpcModelItem\>\)

```csharp
public static ComWrapper<ICamIpcPointWeldingMoveItem> AddMoveItemAfter(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> formerCom, ComWrapper<ICamIpcModelItem> afterItem)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

`afterItem` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingMoveItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_AddMoveItemBefore_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelItem__"></a> AddMoveItemBefore\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>, ComWrapper<ICamIpcModelItem\>\)

```csharp
public static ComWrapper<ICamIpcPointWeldingMoveItem> AddMoveItemBefore(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> formerCom, ComWrapper<ICamIpcModelItem> beforeItem)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

`beforeItem` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingMoveItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_AddWeldItemAfter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelItem__"></a> AddWeldItemAfter\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>, ComWrapper<ICamIpcModelItem\>\)

```csharp
public static ComWrapper<ICamIpcPointWeldingWeldItem> AddWeldItemAfter(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> formerCom, ComWrapper<ICamIpcModelItem> afterItem)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

`afterItem` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingWeldItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingWeldItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_AddWeldItemBefore_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelItem__"></a> AddWeldItemBefore\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>, ComWrapper<ICamIpcModelItem\>\)

```csharp
public static ComWrapper<ICamIpcPointWeldingWeldItem> AddWeldItemBefore(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> formerCom, ComWrapper<ICamIpcModelItem> beforeItem)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

`beforeItem` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingWeldItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingWeldItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_ClearItems_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__"></a> ClearItems\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>\)

```csharp
public static void ClearItems(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_ClearanceAngle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__"></a> ClearanceAngle\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>\)

```csharp
public static double ClearanceAngle(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_ClearanceLength_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__"></a> ClearanceLength\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>\)

```csharp
public static double ClearanceLength(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_ClearanceMotionType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__"></a> ClearanceMotionType\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>\)

```csharp
public static TModelFormerPointWeldingMotionType ClearanceMotionType(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

#### Returns

 [TModelFormerPointWeldingMotionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingMotionType.md)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_ClearancePosType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__"></a> ClearancePosType\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>\)

```csharp
public static TModelFormerPointWeldingPositionType ClearancePosType(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

#### Returns

 [TModelFormerPointWeldingPositionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingPositionType.md)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_DeleteItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelItem__"></a> DeleteItem\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>, ComWrapper<ICamIpcModelItem\>\)

```csharp
public static void DeleteItem(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> formerCom, ComWrapper<ICamIpcModelItem> item)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

`item` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_EngageAngle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__"></a> EngageAngle\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>\)

```csharp
public static double EngageAngle(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_EngageLength_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__"></a> EngageLength\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>\)

```csharp
public static double EngageLength(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_EngageMotionType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__"></a> EngageMotionType\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>\)

```csharp
public static TModelFormerPointWeldingMotionType EngageMotionType(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

#### Returns

 [TModelFormerPointWeldingMotionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingMotionType.md)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_EngagePosType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__"></a> EngagePosType\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>\)

```csharp
public static TModelFormerPointWeldingPositionType EngagePosType(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

#### Returns

 [TModelFormerPointWeldingPositionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingPositionType.md)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_FixVX_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__"></a> FixVX\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>\)

```csharp
public static bool FixVX(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_GetMoveItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__System_Int32_"></a> GetMoveItem\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>, int\)

```csharp
public static ComWrapper<ICamIpcPointWeldingMoveItem> GetMoveItem(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> formerCom, int index)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingMoveItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_GetMoveItemCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__"></a> GetMoveItemCount\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>\)

```csharp
public static int GetMoveItemCount(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_GetWeldItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__System_Int32_"></a> GetWeldItem\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>, int\)

```csharp
public static ComWrapper<ICamIpcPointWeldingWeldItem> GetWeldItem(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> formerCom, int index)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingWeldItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingWeldItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_GetWeldItemCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__"></a> GetWeldItemCount\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>\)

```csharp
public static int GetWeldItemCount(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_MoveItems_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__"></a> MoveItems\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>\)

```csharp
public static IEnumerable<ComWrapper<ICamIpcPointWeldingMoveItem>> MoveItems(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingMoveItem.md)\>\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_RetractAngle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__"></a> RetractAngle\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>\)

```csharp
public static double RetractAngle(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_RetractLength_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__"></a> RetractLength\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>\)

```csharp
public static double RetractLength(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_RetractMotionType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__"></a> RetractMotionType\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>\)

```csharp
public static TModelFormerPointWeldingMotionType RetractMotionType(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

#### Returns

 [TModelFormerPointWeldingMotionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingMotionType.md)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_RetractPosType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__"></a> RetractPosType\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>\)

```csharp
public static TModelFormerPointWeldingPositionType RetractPosType(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

#### Returns

 [TModelFormerPointWeldingPositionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingPositionType.md)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetClearanceAngle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__System_Double_"></a> SetClearanceAngle\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>, double\)

```csharp
public static void SetClearanceAngle(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetClearanceLength_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__System_Double_"></a> SetClearanceLength\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>, double\)

```csharp
public static void SetClearanceLength(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetClearanceMotionType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__CAMAPI_ModelFormerTypes_TModelFormerPointWeldingMotionType_"></a> SetClearanceMotionType\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>, TModelFormerPointWeldingMotionType\)

```csharp
public static void SetClearanceMotionType(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com, TModelFormerPointWeldingMotionType value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

`value` [TModelFormerPointWeldingMotionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingMotionType.md)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetClearancePosType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__CAMAPI_ModelFormerTypes_TModelFormerPointWeldingPositionType_"></a> SetClearancePosType\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>, TModelFormerPointWeldingPositionType\)

```csharp
public static void SetClearancePosType(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com, TModelFormerPointWeldingPositionType value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

`value` [TModelFormerPointWeldingPositionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingPositionType.md)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetEngageAngle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__System_Double_"></a> SetEngageAngle\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>, double\)

```csharp
public static void SetEngageAngle(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetEngageLength_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__System_Double_"></a> SetEngageLength\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>, double\)

```csharp
public static void SetEngageLength(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetEngageMotionType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__CAMAPI_ModelFormerTypes_TModelFormerPointWeldingMotionType_"></a> SetEngageMotionType\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>, TModelFormerPointWeldingMotionType\)

```csharp
public static void SetEngageMotionType(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com, TModelFormerPointWeldingMotionType value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

`value` [TModelFormerPointWeldingMotionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingMotionType.md)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetEngagePosType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__CAMAPI_ModelFormerTypes_TModelFormerPointWeldingPositionType_"></a> SetEngagePosType\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>, TModelFormerPointWeldingPositionType\)

```csharp
public static void SetEngagePosType(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com, TModelFormerPointWeldingPositionType value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

`value` [TModelFormerPointWeldingPositionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingPositionType.md)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetFixVX_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__System_Boolean_"></a> SetFixVX\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>, bool\)

```csharp
public static void SetFixVX(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com, bool value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetRetractAngle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__System_Double_"></a> SetRetractAngle\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>, double\)

```csharp
public static void SetRetractAngle(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetRetractLength_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__System_Double_"></a> SetRetractLength\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>, double\)

```csharp
public static void SetRetractLength(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetRetractMotionType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__CAMAPI_ModelFormerTypes_TModelFormerPointWeldingMotionType_"></a> SetRetractMotionType\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>, TModelFormerPointWeldingMotionType\)

```csharp
public static void SetRetractMotionType(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com, TModelFormerPointWeldingMotionType value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

`value` [TModelFormerPointWeldingMotionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingMotionType.md)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_SetRetractPosType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__CAMAPI_ModelFormerTypes_TModelFormerPointWeldingPositionType_"></a> SetRetractPosType\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>, TModelFormerPointWeldingPositionType\)

```csharp
public static void SetRetractPosType(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> com, TModelFormerPointWeldingPositionType value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

`value` [TModelFormerPointWeldingPositionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingPositionType.md)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPointWeldingItemsHelper_WeldItems_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems__"></a> WeldItems\(ComWrapper<ICamIpcModelFormerWithPointWeldingItems\>\)

```csharp
public static IEnumerable<ComWrapper<ICamIpcPointWeldingWeldItem>> WeldItems(this ComWrapper<ICamIpcModelFormerWithPointWeldingItems> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPointWeldingItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPointWeldingItems.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPointWeldingWeldItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingWeldItem.md)\>\>

