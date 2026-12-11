# <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper"></a> Class PnPModelItemsHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for Pick and Place item interfaces:
[ICamApiPnPStartItem](CAMAPI.ModelFormerTypes.ICamApiPnPStartItem.md), [ICamApiPnPPickItem](CAMAPI.ModelFormerTypes.ICamApiPnPPickItem.md),
[ICamApiPnPPlaceItem](CAMAPI.ModelFormerTypes.ICamApiPnPPlaceItem.md), [ICamApiPnPEndItem](CAMAPI.ModelFormerTypes.ICamApiPnPEndItem.md),
[ICamApiPnPMoveItem](CAMAPI.ModelFormerTypes.ICamApiPnPMoveItem.md), [ICamApiPnPClearanceItem](CAMAPI.ModelFormerTypes.ICamApiPnPClearanceItem.md).

```csharp
public static class PnPModelItemsHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PnPModelItemsHelper](CAMAPI.DotnetHelper.PnPModelItemsHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_GetAxesMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPClearanceItem__"></a> GetAxesMode\(ComWrapper<ICamApiPnPClearanceItem\>\)

Axes mode for the clearance move (all axes, position only, etc.).

```csharp
public static TModelFormerPnPAxesMode GetAxesMode(this ComWrapper<ICamApiPnPClearanceItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPClearanceItem](CAMAPI.ModelFormerTypes.ICamApiPnPClearanceItem.md)\>

#### Returns

 [TModelFormerPnPAxesMode](CAMAPI.ModelFormerTypes.TModelFormerPnPAxesMode.md)

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_GetClearanceItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPPickItem__"></a> GetClearanceItem\(ComWrapper<ICamApiPnPPickItem\>\)

Returns the clearance item associated with the pick point.

```csharp
public static ComWrapper<ICamApiPnPClearanceItem> GetClearanceItem(this ComWrapper<ICamApiPnPPickItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPPickItem](CAMAPI.ModelFormerTypes.ICamApiPnPPickItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPClearanceItem](CAMAPI.ModelFormerTypes.ICamApiPnPClearanceItem.md)\>

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_GetClearanceItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPPlaceItem__"></a> GetClearanceItem\(ComWrapper<ICamApiPnPPlaceItem\>\)

Returns the clearance item associated with the place point.

```csharp
public static ComWrapper<ICamApiPnPClearanceItem> GetClearanceItem(this ComWrapper<ICamApiPnPPlaceItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPPlaceItem](CAMAPI.ModelFormerTypes.ICamApiPnPPlaceItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPClearanceItem](CAMAPI.ModelFormerTypes.ICamApiPnPClearanceItem.md)\>

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_GetIs6D_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPMoveItem__"></a> GetIs6D\(ComWrapper<ICamApiPnPMoveItem\>\)

When true, the move uses 6D positioning (position + orientation).

```csharp
public static bool GetIs6D(this ComWrapper<ICamApiPnPMoveItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPMoveItem](CAMAPI.ModelFormerTypes.ICamApiPnPMoveItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_GetMachineConfiguration_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPPickItem__"></a> GetMachineConfiguration\(ComWrapper<ICamApiPnPPickItem\>\)

Returns the machine configuration (axes, flips) for the pick point.

```csharp
public static ComWrapper<ICamApiMachineConfiguration> GetMachineConfiguration(this ComWrapper<ICamApiPnPPickItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPPickItem](CAMAPI.ModelFormerTypes.ICamApiPnPPickItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_GetMachineConfiguration_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPPlaceItem__"></a> GetMachineConfiguration\(ComWrapper<ICamApiPnPPlaceItem\>\)

Returns the machine configuration (axes, flips) for the place point.

```csharp
public static ComWrapper<ICamApiMachineConfiguration> GetMachineConfiguration(this ComWrapper<ICamApiPnPPlaceItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPPlaceItem](CAMAPI.ModelFormerTypes.ICamApiPnPPlaceItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_GetMachineConfiguration_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPMoveItem__"></a> GetMachineConfiguration\(ComWrapper<ICamApiPnPMoveItem\>\)

Returns the machine configuration (axes, flips) for the move point.

```csharp
public static ComWrapper<ICamApiMachineConfiguration> GetMachineConfiguration(this ComWrapper<ICamApiPnPMoveItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPMoveItem](CAMAPI.ModelFormerTypes.ICamApiPnPMoveItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_GetMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPStartItem__"></a> GetMatrix\(ComWrapper<ICamApiPnPStartItem\>\)

Position and orientation of the start point (4×4 homogeneous matrix).

```csharp
public static TST3DMatrix GetMatrix(this ComWrapper<ICamApiPnPStartItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPStartItem](CAMAPI.ModelFormerTypes.ICamApiPnPStartItem.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_GetMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPPickItem__"></a> GetMatrix\(ComWrapper<ICamApiPnPPickItem\>\)

Position and orientation of the pick point (4×4 homogeneous matrix).

```csharp
public static TST3DMatrix GetMatrix(this ComWrapper<ICamApiPnPPickItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPPickItem](CAMAPI.ModelFormerTypes.ICamApiPnPPickItem.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_GetMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPEndItem__"></a> GetMatrix\(ComWrapper<ICamApiPnPEndItem\>\)

Position and orientation of the end (return) point (4×4 homogeneous matrix).

```csharp
public static TST3DMatrix GetMatrix(this ComWrapper<ICamApiPnPEndItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPEndItem](CAMAPI.ModelFormerTypes.ICamApiPnPEndItem.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_GetMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPMoveItem__"></a> GetMatrix\(ComWrapper<ICamApiPnPMoveItem\>\)

Position and orientation of the intermediate move point (4×4 homogeneous matrix).

```csharp
public static TST3DMatrix GetMatrix(this ComWrapper<ICamApiPnPMoveItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPMoveItem](CAMAPI.ModelFormerTypes.ICamApiPnPMoveItem.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_GetMotionType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPMoveItem__"></a> GetMotionType\(ComWrapper<ICamApiPnPMoveItem\>\)

Motion type (linear, circular, etc.) for this intermediate point.

```csharp
public static TModelFormerPnPMotionType GetMotionType(this ComWrapper<ICamApiPnPMoveItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPMoveItem](CAMAPI.ModelFormerTypes.ICamApiPnPMoveItem.md)\>

#### Returns

 [TModelFormerPnPMotionType](CAMAPI.ModelFormerTypes.TModelFormerPnPMotionType.md)

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_GetMotionType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPClearanceItem__"></a> GetMotionType\(ComWrapper<ICamApiPnPClearanceItem\>\)

Motion type for the clearance move.

```csharp
public static TModelFormerPnPMotionType GetMotionType(this ComWrapper<ICamApiPnPClearanceItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPClearanceItem](CAMAPI.ModelFormerTypes.ICamApiPnPClearanceItem.md)\>

#### Returns

 [TModelFormerPnPMotionType](CAMAPI.ModelFormerTypes.TModelFormerPnPMotionType.md)

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_GetPickOnly_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPPickItem__"></a> GetPickOnly\(ComWrapper<ICamApiPnPPickItem\>\)

When true, the robot only picks (no placement).

```csharp
public static bool GetPickOnly(this ComWrapper<ICamApiPnPPickItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPPickItem](CAMAPI.ModelFormerTypes.ICamApiPnPPickItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_GetPointEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPEndItem__"></a> GetPointEnabled\(ComWrapper<ICamApiPnPEndItem\>\)

When true, the robot returns to the end point after placing.

```csharp
public static bool GetPointEnabled(this ComWrapper<ICamApiPnPEndItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPEndItem](CAMAPI.ModelFormerTypes.ICamApiPnPEndItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_GetPosLength_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPClearanceItem__"></a> GetPosLength\(ComWrapper<ICamApiPnPClearanceItem\>\)

Clearance distance along the axis (used when PositionType is AlongAxis).

```csharp
public static double GetPosLength(this ComWrapper<ICamApiPnPClearanceItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPClearanceItem](CAMAPI.ModelFormerTypes.ICamApiPnPClearanceItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_GetPositionType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPClearanceItem__"></a> GetPositionType\(ComWrapper<ICamApiPnPClearanceItem\>\)

How the clearance position is calculated (along axis, custom point, etc.).

```csharp
public static TModelFormerPnPClearanceType GetPositionType(this ComWrapper<ICamApiPnPClearanceItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPClearanceItem](CAMAPI.ModelFormerTypes.ICamApiPnPClearanceItem.md)\>

#### Returns

 [TModelFormerPnPClearanceType](CAMAPI.ModelFormerTypes.TModelFormerPnPClearanceType.md)

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_GetRelativeTo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPMoveItem__"></a> GetRelativeTo\(ComWrapper<ICamApiPnPMoveItem\>\)

Specifies what the intermediate point is relative to (world, pick, place, etc.).

```csharp
public static TModelFormerPnPRelativeType GetRelativeTo(this ComWrapper<ICamApiPnPMoveItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPMoveItem](CAMAPI.ModelFormerTypes.ICamApiPnPMoveItem.md)\>

#### Returns

 [TModelFormerPnPRelativeType](CAMAPI.ModelFormerTypes.TModelFormerPnPRelativeType.md)

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_GetWorkpieceSetup_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPPlaceItem__"></a> GetWorkpieceSetup\(ComWrapper<ICamApiPnPPlaceItem\>\)

Returns the workpiece setup for the place point (connector, offset).

```csharp
public static ComWrapper<ICamApiWorkpieceSetup> GetWorkpieceSetup(this ComWrapper<ICamApiPnPPlaceItem> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPPlaceItem](CAMAPI.ModelFormerTypes.ICamApiPnPPlaceItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWorkpieceSetup](CAMAPI.Workpiece.ICamApiWorkpieceSetup.md)\>

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_SetAxesMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPClearanceItem__CAMAPI_ModelFormerTypes_TModelFormerPnPAxesMode_"></a> SetAxesMode\(ComWrapper<ICamApiPnPClearanceItem\>, TModelFormerPnPAxesMode\)

Sets the axes mode for the clearance move.

```csharp
public static void SetAxesMode(this ComWrapper<ICamApiPnPClearanceItem> c, TModelFormerPnPAxesMode value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPClearanceItem](CAMAPI.ModelFormerTypes.ICamApiPnPClearanceItem.md)\>

`value` [TModelFormerPnPAxesMode](CAMAPI.ModelFormerTypes.TModelFormerPnPAxesMode.md)

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_SetIs6D_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPMoveItem__System_Boolean_"></a> SetIs6D\(ComWrapper<ICamApiPnPMoveItem\>, bool\)

Sets whether 6D positioning is used for this move point.

```csharp
public static void SetIs6D(this ComWrapper<ICamApiPnPMoveItem> c, bool value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPMoveItem](CAMAPI.ModelFormerTypes.ICamApiPnPMoveItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_SetMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPPickItem__STTypes_TST3DMatrix_"></a> SetMatrix\(ComWrapper<ICamApiPnPPickItem\>, TST3DMatrix\)

Sets the position and orientation of the pick point.

```csharp
public static void SetMatrix(this ComWrapper<ICamApiPnPPickItem> c, TST3DMatrix value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPPickItem](CAMAPI.ModelFormerTypes.ICamApiPnPPickItem.md)\>

`value` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_SetMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPMoveItem__STTypes_TST3DMatrix_"></a> SetMatrix\(ComWrapper<ICamApiPnPMoveItem\>, TST3DMatrix\)

Sets the position and orientation of the intermediate move point.

```csharp
public static void SetMatrix(this ComWrapper<ICamApiPnPMoveItem> c, TST3DMatrix value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPMoveItem](CAMAPI.ModelFormerTypes.ICamApiPnPMoveItem.md)\>

`value` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_SetMotionType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPMoveItem__CAMAPI_ModelFormerTypes_TModelFormerPnPMotionType_"></a> SetMotionType\(ComWrapper<ICamApiPnPMoveItem\>, TModelFormerPnPMotionType\)

Sets the motion type for this intermediate point.

```csharp
public static void SetMotionType(this ComWrapper<ICamApiPnPMoveItem> c, TModelFormerPnPMotionType value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPMoveItem](CAMAPI.ModelFormerTypes.ICamApiPnPMoveItem.md)\>

`value` [TModelFormerPnPMotionType](CAMAPI.ModelFormerTypes.TModelFormerPnPMotionType.md)

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_SetMotionType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPClearanceItem__CAMAPI_ModelFormerTypes_TModelFormerPnPMotionType_"></a> SetMotionType\(ComWrapper<ICamApiPnPClearanceItem\>, TModelFormerPnPMotionType\)

Sets the motion type for the clearance move.

```csharp
public static void SetMotionType(this ComWrapper<ICamApiPnPClearanceItem> c, TModelFormerPnPMotionType value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPClearanceItem](CAMAPI.ModelFormerTypes.ICamApiPnPClearanceItem.md)\>

`value` [TModelFormerPnPMotionType](CAMAPI.ModelFormerTypes.TModelFormerPnPMotionType.md)

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_SetPickOnly_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPPickItem__System_Boolean_"></a> SetPickOnly\(ComWrapper<ICamApiPnPPickItem\>, bool\)

Sets whether the operation is pick-only (no placement).

```csharp
public static void SetPickOnly(this ComWrapper<ICamApiPnPPickItem> c, bool value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPPickItem](CAMAPI.ModelFormerTypes.ICamApiPnPPickItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_SetPointEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPEndItem__System_Boolean_"></a> SetPointEnabled\(ComWrapper<ICamApiPnPEndItem\>, bool\)

Sets whether the end (return) point is active.

```csharp
public static void SetPointEnabled(this ComWrapper<ICamApiPnPEndItem> c, bool value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPEndItem](CAMAPI.ModelFormerTypes.ICamApiPnPEndItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_SetPosLength_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPClearanceItem__System_Double_"></a> SetPosLength\(ComWrapper<ICamApiPnPClearanceItem\>, double\)

Sets the clearance distance along the axis.

```csharp
public static void SetPosLength(this ComWrapper<ICamApiPnPClearanceItem> c, double value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPClearanceItem](CAMAPI.ModelFormerTypes.ICamApiPnPClearanceItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_SetPositionType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPClearanceItem__CAMAPI_ModelFormerTypes_TModelFormerPnPClearanceType_"></a> SetPositionType\(ComWrapper<ICamApiPnPClearanceItem\>, TModelFormerPnPClearanceType\)

Sets how the clearance position is calculated.

```csharp
public static void SetPositionType(this ComWrapper<ICamApiPnPClearanceItem> c, TModelFormerPnPClearanceType value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPClearanceItem](CAMAPI.ModelFormerTypes.ICamApiPnPClearanceItem.md)\>

`value` [TModelFormerPnPClearanceType](CAMAPI.ModelFormerTypes.TModelFormerPnPClearanceType.md)

### <a id="CAMAPI_DotnetHelper_PnPModelItemsHelper_SetRelativeTo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPnPMoveItem__CAMAPI_ModelFormerTypes_TModelFormerPnPRelativeType_"></a> SetRelativeTo\(ComWrapper<ICamApiPnPMoveItem\>, TModelFormerPnPRelativeType\)

Sets what the intermediate point is relative to.

```csharp
public static void SetRelativeTo(this ComWrapper<ICamApiPnPMoveItem> c, TModelFormerPnPRelativeType value)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPnPMoveItem](CAMAPI.ModelFormerTypes.ICamApiPnPMoveItem.md)\>

`value` [TModelFormerPnPRelativeType](CAMAPI.ModelFormerTypes.TModelFormerPnPRelativeType.md)

