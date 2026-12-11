# <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper"></a> Class PnPModelItemsHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for Pick and Place item interfaces:
[ICamIpcPnPStartItem](CAMIPC.ModelFormerTypes.ICamIpcPnPStartItem.md), [ICamIpcPnPPickItem](CAMIPC.ModelFormerTypes.ICamIpcPnPPickItem.md),
[ICamIpcPnPPlaceItem](CAMIPC.ModelFormerTypes.ICamIpcPnPPlaceItem.md), [ICamIpcPnPEndItem](CAMIPC.ModelFormerTypes.ICamIpcPnPEndItem.md),
[ICamIpcPnPMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPnPMoveItem.md), [ICamIpcPnPClearanceItem](CAMIPC.ModelFormerTypes.ICamIpcPnPClearanceItem.md).

```csharp
public static class PnPModelItemsHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PnPModelItemsHelper](CAMIPC.DotnetHelper.PnPModelItemsHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_GetAxesMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPClearanceItem__"></a> GetAxesMode\(ComWrapper<ICamIpcPnPClearanceItem\>\)

Axes mode for the clearance move (all axes, position only, etc.).

```csharp
public static TModelFormerPnPAxesMode GetAxesMode(this ComWrapper<ICamIpcPnPClearanceItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPClearanceItem](CAMIPC.ModelFormerTypes.ICamIpcPnPClearanceItem.md)\>

#### Returns

 [TModelFormerPnPAxesMode](CAMAPI.ModelFormerTypes.TModelFormerPnPAxesMode.md)

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_GetClearanceItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPPickItem__"></a> GetClearanceItem\(ComWrapper<ICamIpcPnPPickItem\>\)

Returns the clearance item associated with the pick point.

```csharp
public static ComWrapper<ICamIpcPnPClearanceItem> GetClearanceItem(this ComWrapper<ICamIpcPnPPickItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPPickItem](CAMIPC.ModelFormerTypes.ICamIpcPnPPickItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPClearanceItem](CAMIPC.ModelFormerTypes.ICamIpcPnPClearanceItem.md)\>

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_GetClearanceItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPPlaceItem__"></a> GetClearanceItem\(ComWrapper<ICamIpcPnPPlaceItem\>\)

Returns the clearance item associated with the place point.

```csharp
public static ComWrapper<ICamIpcPnPClearanceItem> GetClearanceItem(this ComWrapper<ICamIpcPnPPlaceItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPPlaceItem](CAMIPC.ModelFormerTypes.ICamIpcPnPPlaceItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPClearanceItem](CAMIPC.ModelFormerTypes.ICamIpcPnPClearanceItem.md)\>

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_GetIs6D_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPMoveItem__"></a> GetIs6D\(ComWrapper<ICamIpcPnPMoveItem\>\)

When true, the move uses 6D positioning (position + orientation).

```csharp
public static bool GetIs6D(this ComWrapper<ICamIpcPnPMoveItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPnPMoveItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_GetMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPStartItem__"></a> GetMatrix\(ComWrapper<ICamIpcPnPStartItem\>\)

Position and orientation of the start point (4×4 homogeneous matrix).

```csharp
public static TST3DMatrix GetMatrix(this ComWrapper<ICamIpcPnPStartItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPStartItem](CAMIPC.ModelFormerTypes.ICamIpcPnPStartItem.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_GetMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPPickItem__"></a> GetMatrix\(ComWrapper<ICamIpcPnPPickItem\>\)

Position and orientation of the pick point (4×4 homogeneous matrix).

```csharp
public static TST3DMatrix GetMatrix(this ComWrapper<ICamIpcPnPPickItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPPickItem](CAMIPC.ModelFormerTypes.ICamIpcPnPPickItem.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_GetMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPEndItem__"></a> GetMatrix\(ComWrapper<ICamIpcPnPEndItem\>\)

Position and orientation of the end (return) point (4×4 homogeneous matrix).

```csharp
public static TST3DMatrix GetMatrix(this ComWrapper<ICamIpcPnPEndItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPEndItem](CAMIPC.ModelFormerTypes.ICamIpcPnPEndItem.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_GetMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPMoveItem__"></a> GetMatrix\(ComWrapper<ICamIpcPnPMoveItem\>\)

Position and orientation of the intermediate move point (4×4 homogeneous matrix).

```csharp
public static TST3DMatrix GetMatrix(this ComWrapper<ICamIpcPnPMoveItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPnPMoveItem.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_GetMotionType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPMoveItem__"></a> GetMotionType\(ComWrapper<ICamIpcPnPMoveItem\>\)

Motion type (linear, circular, etc.) for this intermediate point.

```csharp
public static TModelFormerPnPMotionType GetMotionType(this ComWrapper<ICamIpcPnPMoveItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPnPMoveItem.md)\>

#### Returns

 [TModelFormerPnPMotionType](CAMAPI.ModelFormerTypes.TModelFormerPnPMotionType.md)

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_GetMotionType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPClearanceItem__"></a> GetMotionType\(ComWrapper<ICamIpcPnPClearanceItem\>\)

Motion type for the clearance move.

```csharp
public static TModelFormerPnPMotionType GetMotionType(this ComWrapper<ICamIpcPnPClearanceItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPClearanceItem](CAMIPC.ModelFormerTypes.ICamIpcPnPClearanceItem.md)\>

#### Returns

 [TModelFormerPnPMotionType](CAMAPI.ModelFormerTypes.TModelFormerPnPMotionType.md)

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_GetPickOnly_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPPickItem__"></a> GetPickOnly\(ComWrapper<ICamIpcPnPPickItem\>\)

When true, the robot only picks (no placement).

```csharp
public static bool GetPickOnly(this ComWrapper<ICamIpcPnPPickItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPPickItem](CAMIPC.ModelFormerTypes.ICamIpcPnPPickItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_GetPointEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPEndItem__"></a> GetPointEnabled\(ComWrapper<ICamIpcPnPEndItem\>\)

When true, the robot returns to the end point after placing.

```csharp
public static bool GetPointEnabled(this ComWrapper<ICamIpcPnPEndItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPEndItem](CAMIPC.ModelFormerTypes.ICamIpcPnPEndItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_GetPosLength_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPClearanceItem__"></a> GetPosLength\(ComWrapper<ICamIpcPnPClearanceItem\>\)

Clearance distance along the axis (used when PositionType is AlongAxis).

```csharp
public static double GetPosLength(this ComWrapper<ICamIpcPnPClearanceItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPClearanceItem](CAMIPC.ModelFormerTypes.ICamIpcPnPClearanceItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_GetPositionType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPClearanceItem__"></a> GetPositionType\(ComWrapper<ICamIpcPnPClearanceItem\>\)

How the clearance position is calculated (along axis, custom point, etc.).

```csharp
public static TModelFormerPnPClearanceType GetPositionType(this ComWrapper<ICamIpcPnPClearanceItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPClearanceItem](CAMIPC.ModelFormerTypes.ICamIpcPnPClearanceItem.md)\>

#### Returns

 [TModelFormerPnPClearanceType](CAMAPI.ModelFormerTypes.TModelFormerPnPClearanceType.md)

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_GetRelativeTo_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPMoveItem__"></a> GetRelativeTo\(ComWrapper<ICamIpcPnPMoveItem\>\)

Specifies what the intermediate point is relative to (world, pick, place, etc.).

```csharp
public static TModelFormerPnPRelativeType GetRelativeTo(this ComWrapper<ICamIpcPnPMoveItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPnPMoveItem.md)\>

#### Returns

 [TModelFormerPnPRelativeType](CAMAPI.ModelFormerTypes.TModelFormerPnPRelativeType.md)

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_SetAxesMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPClearanceItem__CAMAPI_ModelFormerTypes_TModelFormerPnPAxesMode_"></a> SetAxesMode\(ComWrapper<ICamIpcPnPClearanceItem\>, TModelFormerPnPAxesMode\)

Sets the axes mode for the clearance move.

```csharp
public static void SetAxesMode(this ComWrapper<ICamIpcPnPClearanceItem> c, TModelFormerPnPAxesMode value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPClearanceItem](CAMIPC.ModelFormerTypes.ICamIpcPnPClearanceItem.md)\>

`value` [TModelFormerPnPAxesMode](CAMAPI.ModelFormerTypes.TModelFormerPnPAxesMode.md)

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_SetIs6D_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPMoveItem__System_Boolean_"></a> SetIs6D\(ComWrapper<ICamIpcPnPMoveItem\>, bool\)

Sets whether 6D positioning is used for this move point.

```csharp
public static void SetIs6D(this ComWrapper<ICamIpcPnPMoveItem> c, bool value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPnPMoveItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_SetMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPPickItem__STTypes_TST3DMatrix_"></a> SetMatrix\(ComWrapper<ICamIpcPnPPickItem\>, TST3DMatrix\)

Sets the position and orientation of the pick point.

```csharp
public static void SetMatrix(this ComWrapper<ICamIpcPnPPickItem> c, TST3DMatrix value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPPickItem](CAMIPC.ModelFormerTypes.ICamIpcPnPPickItem.md)\>

`value` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_SetMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPMoveItem__STTypes_TST3DMatrix_"></a> SetMatrix\(ComWrapper<ICamIpcPnPMoveItem\>, TST3DMatrix\)

Sets the position and orientation of the intermediate move point.

```csharp
public static void SetMatrix(this ComWrapper<ICamIpcPnPMoveItem> c, TST3DMatrix value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPnPMoveItem.md)\>

`value` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_SetMotionType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPMoveItem__CAMAPI_ModelFormerTypes_TModelFormerPnPMotionType_"></a> SetMotionType\(ComWrapper<ICamIpcPnPMoveItem\>, TModelFormerPnPMotionType\)

Sets the motion type for this intermediate point.

```csharp
public static void SetMotionType(this ComWrapper<ICamIpcPnPMoveItem> c, TModelFormerPnPMotionType value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPnPMoveItem.md)\>

`value` [TModelFormerPnPMotionType](CAMAPI.ModelFormerTypes.TModelFormerPnPMotionType.md)

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_SetMotionType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPClearanceItem__CAMAPI_ModelFormerTypes_TModelFormerPnPMotionType_"></a> SetMotionType\(ComWrapper<ICamIpcPnPClearanceItem\>, TModelFormerPnPMotionType\)

Sets the motion type for the clearance move.

```csharp
public static void SetMotionType(this ComWrapper<ICamIpcPnPClearanceItem> c, TModelFormerPnPMotionType value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPClearanceItem](CAMIPC.ModelFormerTypes.ICamIpcPnPClearanceItem.md)\>

`value` [TModelFormerPnPMotionType](CAMAPI.ModelFormerTypes.TModelFormerPnPMotionType.md)

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_SetPickOnly_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPPickItem__System_Boolean_"></a> SetPickOnly\(ComWrapper<ICamIpcPnPPickItem\>, bool\)

Sets whether the operation is pick-only (no placement).

```csharp
public static void SetPickOnly(this ComWrapper<ICamIpcPnPPickItem> c, bool value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPPickItem](CAMIPC.ModelFormerTypes.ICamIpcPnPPickItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_SetPointEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPEndItem__System_Boolean_"></a> SetPointEnabled\(ComWrapper<ICamIpcPnPEndItem\>, bool\)

Sets whether the end (return) point is active.

```csharp
public static void SetPointEnabled(this ComWrapper<ICamIpcPnPEndItem> c, bool value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPEndItem](CAMIPC.ModelFormerTypes.ICamIpcPnPEndItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_SetPosLength_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPClearanceItem__System_Double_"></a> SetPosLength\(ComWrapper<ICamIpcPnPClearanceItem\>, double\)

Sets the clearance distance along the axis.

```csharp
public static void SetPosLength(this ComWrapper<ICamIpcPnPClearanceItem> c, double value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPClearanceItem](CAMIPC.ModelFormerTypes.ICamIpcPnPClearanceItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_SetPositionType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPClearanceItem__CAMAPI_ModelFormerTypes_TModelFormerPnPClearanceType_"></a> SetPositionType\(ComWrapper<ICamIpcPnPClearanceItem\>, TModelFormerPnPClearanceType\)

Sets how the clearance position is calculated.

```csharp
public static void SetPositionType(this ComWrapper<ICamIpcPnPClearanceItem> c, TModelFormerPnPClearanceType value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPClearanceItem](CAMIPC.ModelFormerTypes.ICamIpcPnPClearanceItem.md)\>

`value` [TModelFormerPnPClearanceType](CAMAPI.ModelFormerTypes.TModelFormerPnPClearanceType.md)

### <a id="CAMIPC_DotnetHelper_PnPModelItemsHelper_SetRelativeTo_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPnPMoveItem__CAMAPI_ModelFormerTypes_TModelFormerPnPRelativeType_"></a> SetRelativeTo\(ComWrapper<ICamIpcPnPMoveItem\>, TModelFormerPnPRelativeType\)

Sets what the intermediate point is relative to.

```csharp
public static void SetRelativeTo(this ComWrapper<ICamIpcPnPMoveItem> c, TModelFormerPnPRelativeType value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPnPMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPnPMoveItem.md)\>

`value` [TModelFormerPnPRelativeType](CAMAPI.ModelFormerTypes.TModelFormerPnPRelativeType.md)

