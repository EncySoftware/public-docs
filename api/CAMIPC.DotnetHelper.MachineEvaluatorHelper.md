# <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper"></a> Class MachineEvaluatorHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md).

Obtained either from <code>ICamIpcMachine.CreateEvaluator</code> (a standalone kinematic
solver) or from <code>ICamIpcMcdChannel.GetMachineEvaluator</code> (the live evaluator of
the simulation cursor). For the live evaluator use the read methods
([AbsoluteMatrix(ComWrapper\<ICamIpcMachineEvaluator\>)](CAMIPC.DotnetHelper.MachineEvaluatorHelper.md#CAMIPC_DotnetHelper_MachineEvaluatorHelper_AbsoluteMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__), [CurrentWorkpieceCSWorldMatrix(ComWrapper\<ICamIpcMachineEvaluator\>)](CAMIPC.DotnetHelper.MachineEvaluatorHelper.md#CAMIPC_DotnetHelper_MachineEvaluatorHelper_CurrentWorkpieceCSWorldMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__)) to query
the current tool position; the mutating methods ([SetNextPos(ComWrapper\<ICamIpcMachineEvaluator\>, bool)](CAMIPC.DotnetHelper.MachineEvaluatorHelper.md#CAMIPC_DotnetHelper_MachineEvaluatorHelper_SetNextPos_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__System_Boolean_),
[CalcNextPos5D(ComWrapper\<ICamIpcMachineEvaluator\>, TST5DPoint, bool, bool, bool)](CAMIPC.DotnetHelper.MachineEvaluatorHelper.md#CAMIPC_DotnetHelper_MachineEvaluatorHelper_CalcNextPos5D_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__STTypes_TST5DPoint_System_Boolean_System_Boolean_System_Boolean_), [SetTcpmEnabled(ComWrapper\<ICamIpcMachineEvaluator\>, bool)](CAMIPC.DotnetHelper.MachineEvaluatorHelper.md#CAMIPC_DotnetHelper_MachineEvaluatorHelper_SetTcpmEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__System_Boolean_)) act on the live
simulation machine state.

```csharp
public static class MachineEvaluatorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MachineEvaluatorHelper](CAMIPC.DotnetHelper.MachineEvaluatorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_AbsoluteMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__"></a> AbsoluteMatrix\(ComWrapper<ICamIpcMachineEvaluator\>\)

Tool control-point matrix in the workpiece (geometric) coordinate system.

```csharp
public static TST3DMatrix AbsoluteMatrix(this ComWrapper<ICamIpcMachineEvaluator> evalCom)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_ActiveSpindleIndex_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__"></a> ActiveSpindleIndex\(ComWrapper<ICamIpcMachineEvaluator\>\)

Index of the currently active spindle, or -1 if no spindle is active.

```csharp
public static int ActiveSpindleIndex(this ComWrapper<ICamIpcMachineEvaluator> evalCom)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_AxisCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__"></a> AxisCount\(ComWrapper<ICamIpcMachineEvaluator\>\)

Number of axes in the machine schema. Axes are shared across all channels;
per-channel state of an axis is read with [AxisValue(ComWrapper\<ICamIpcMachineEvaluator\>, int)](CAMIPC.DotnetHelper.MachineEvaluatorHelper.md#CAMIPC_DotnetHelper_MachineEvaluatorHelper_AxisValue_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__System_Int32_).

```csharp
public static int AxisCount(this ComWrapper<ICamIpcMachineEvaluator> evalCom)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_AxisDefined_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__System_Int32_"></a> AxisDefined\(ComWrapper<ICamIpcMachineEvaluator\>, int\)

Whether the axis at the given index has a defined value.

```csharp
public static bool AxisDefined(this ComWrapper<ICamIpcMachineEvaluator> evalCom, int index)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_AxisInfo_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__System_Int32_"></a> AxisInfo\(ComWrapper<ICamIpcMachineEvaluator\>, int\)

Static info about the axis at the given index (0..AxisCount-1).

```csharp
public static TCamApiMachineAxisInfo AxisInfo(this ComWrapper<ICamIpcMachineEvaluator> evalCom, int index)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TCamApiMachineAxisInfo](CAMAPI.Machine.TCamApiMachineAxisInfo.md)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_AxisValue_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__System_Int32_"></a> AxisValue\(ComWrapper<ICamIpcMachineEvaluator\>, int\)

Live value of the axis at the given index (0..AxisCount-1) for the current
simulation frame.

```csharp
public static double AxisValue(this ComWrapper<ICamIpcMachineEvaluator> evalCom, int index)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_CalcNextPos_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__STTypes_TST5DPoint_System_Boolean_System_Boolean_System_Boolean_"></a> CalcNextPos\(ComWrapper<ICamIpcMachineEvaluator\>, TST5DPoint, bool, bool, bool\)

Calculate machine position by 5D point and AngleAroundTool. Apply with [SetNextPos(ComWrapper\<ICamIpcMachineEvaluator\>, bool)](CAMIPC.DotnetHelper.MachineEvaluatorHelper.md#CAMIPC_DotnetHelper_MachineEvaluatorHelper_SetNextPos_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__System_Boolean_).
Returns true if a solution was found.

```csharp
public static bool CalcNextPos(this ComWrapper<ICamIpcMachineEvaluator> evalCom, TST5DPoint p, bool alternate, bool checkAllVariants, bool ignoreRailsLimits)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

`p` [TST5DPoint](STTypes.TST5DPoint.md)

`alternate` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`checkAllVariants` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ignoreRailsLimits` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_CalcNextPos5D_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__STTypes_TST5DPoint_System_Boolean_System_Boolean_System_Boolean_"></a> CalcNextPos5D\(ComWrapper<ICamIpcMachineEvaluator\>, TST5DPoint, bool, bool, bool\)

Calculate machine position by 5D point. Apply the result with [SetNextPos(ComWrapper\<ICamIpcMachineEvaluator\>, bool)](CAMIPC.DotnetHelper.MachineEvaluatorHelper.md#CAMIPC_DotnetHelper_MachineEvaluatorHelper_SetNextPos_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__System_Boolean_).
Returns true if a solution was found.

```csharp
public static bool CalcNextPos5D(this ComWrapper<ICamIpcMachineEvaluator> evalCom, TST5DPoint p, bool alternate, bool checkAllVariants, bool ignoreRailsLimits)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

`p` [TST5DPoint](STTypes.TST5DPoint.md)

`alternate` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`checkAllVariants` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ignoreRailsLimits` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_CalcNextPos6D_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__STTypes_TST3DMatrix_System_Boolean_System_Boolean_"></a> CalcNextPos6D\(ComWrapper<ICamIpcMachineEvaluator\>, TST3DMatrix, bool, bool\)

Calculate machine position by 6D point (matrix). Apply with [SetNextPos(ComWrapper\<ICamIpcMachineEvaluator\>, bool)](CAMIPC.DotnetHelper.MachineEvaluatorHelper.md#CAMIPC_DotnetHelper_MachineEvaluatorHelper_SetNextPos_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__System_Boolean_).
Returns true if a solution was found.

```csharp
public static bool CalcNextPos6D(this ComWrapper<ICamIpcMachineEvaluator> evalCom, TST3DMatrix matrix, bool alternate, bool checkAllVariants)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`alternate` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`checkAllVariants` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_ChannelCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__"></a> ChannelCount\(ComWrapper<ICamIpcMachineEvaluator\>\)

Number of simulation channels addressed by [ChannelFeed(ComWrapper\<ICamIpcMachineEvaluator\>, int)](CAMIPC.DotnetHelper.MachineEvaluatorHelper.md#CAMIPC_DotnetHelper_MachineEvaluatorHelper_ChannelFeed_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__System_Int32_).

```csharp
public static int ChannelCount(this ComWrapper<ICamIpcMachineEvaluator> evalCom)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_ChannelFeed_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__System_Int32_"></a> ChannelFeed\(ComWrapper<ICamIpcMachineEvaluator\>, int\)

Current feedrate state of the channel at the given index (0..ChannelCount-1).

```csharp
public static TCamApiChannelFeedState ChannelFeed(this ComWrapper<ICamIpcMachineEvaluator> evalCom, int channelIndex)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

`channelIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TCamApiChannelFeedState](CAMAPI.Machine.TCamApiChannelFeedState.md)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_CurrentWorkpieceCSID_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__"></a> CurrentWorkpieceCSID\(ComWrapper<ICamIpcMachineEvaluator\>\)

Current workpiece CS (G54) identifier, "G54" for example.

```csharp
public static string CurrentWorkpieceCSID(this ComWrapper<ICamIpcMachineEvaluator> evalCom)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_CurrentWorkpieceCSMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__"></a> CurrentWorkpieceCSMatrix\(ComWrapper<ICamIpcMachineEvaluator\>\)

Current workpiece CS (G54) matrix relative to the workpiece connector.

```csharp
public static TST3DMatrix CurrentWorkpieceCSMatrix(this ComWrapper<ICamIpcMachineEvaluator> evalCom)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_CurrentWorkpieceCSWorldMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__"></a> CurrentWorkpieceCSWorldMatrix\(ComWrapper<ICamIpcMachineEvaluator\>\)

Current workpiece CS (G54) matrix relative to the world CS (WCS). Depends on TCPM mode.

```csharp
public static TST3DMatrix CurrentWorkpieceCSWorldMatrix(this ComWrapper<ICamIpcMachineEvaluator> evalCom)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_Flip_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__CAMAPI_Machine_TCamApiRobotFlip_"></a> Flip\(ComWrapper<ICamIpcMachineEvaluator\>, TCamApiRobotFlip\)

Robot joint configuration flag: false - direct, true - inverted.

```csharp
public static bool Flip(this ComWrapper<ICamIpcMachineEvaluator> evalCom, TCamApiRobotFlip flip)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

`flip` [TCamApiRobotFlip](CAMAPI.Machine.TCamApiRobotFlip.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_GeomToNc_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__STTypes_TST3DMatrix_"></a> GeomToNc\(ComWrapper<ICamIpcMachineEvaluator\>, TST3DMatrix\)

Convert a matrix from the geometric coordinate system to the NC coordinate system.

```csharp
public static TST3DMatrix GeomToNc(this ComWrapper<ICamIpcMachineEvaluator> evalCom, TST3DMatrix matrix)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_IsRobot_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__"></a> IsRobot\(ComWrapper<ICamIpcMachineEvaluator\>\)

Whether the machine schema is a robot (robot flips and rails apply).

```csharp
public static bool IsRobot(this ComWrapper<ICamIpcMachineEvaluator> evalCom)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_NcToGeom_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__STTypes_TST3DMatrix_"></a> NcToGeom\(ComWrapper<ICamIpcMachineEvaluator\>, TST3DMatrix\)

Convert a matrix from the NC coordinate system to the geometric coordinate system.

```csharp
public static TST3DMatrix NcToGeom(this ComWrapper<ICamIpcMachineEvaluator> evalCom, TST3DMatrix matrix)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_NextPosOutOfLimits_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__"></a> NextPosOutOfLimits\(ComWrapper<ICamIpcMachineEvaluator\>\)

True when the position found by the last CalcNextPos call is unreachable: either no
solution was found, or an axis, a robot joint or a positioner axis is beyond its limit.
This is the same check that turns an axis value red in the machine control panel.

```csharp
public static bool NextPosOutOfLimits(this ComWrapper<ICamIpcMachineEvaluator> evalCom)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_PutNextPosInLimits_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__"></a> PutNextPosInLimits\(ComWrapper<ICamIpcMachineEvaluator\>\)

Bring the position computed by CalcNextPos into the axis travel limits. False when
no in-limits solution exists.

```csharp
public static bool PutNextPosInLimits(this ComWrapper<ICamIpcMachineEvaluator> evalCom)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_RailControlMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__System_Int32_"></a> RailControlMode\(ComWrapper<ICamIpcMachineEvaluator\>, int\)

How the redundant rail at the given index (0..RailCount-1) is resolved.

```csharp
public static TCamApiRailControlMode RailControlMode(this ComWrapper<ICamIpcMachineEvaluator> evalCom, int index)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TCamApiRailControlMode](CAMAPI.Machine.TCamApiRailControlMode.md)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_RailCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__"></a> RailCount\(ComWrapper<ICamIpcMachineEvaluator\>\)

Number of redundant robot rail axes.

```csharp
public static int RailCount(this ComWrapper<ICamIpcMachineEvaluator> evalCom)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_SetAxisDefined_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__System_Int32_System_Boolean_"></a> SetAxisDefined\(ComWrapper<ICamIpcMachineEvaluator\>, int, bool\)

Mark the axis at the given index as defined or undefined, without changing its value.

```csharp
public static void SetAxisDefined(this ComWrapper<ICamIpcMachineEvaluator> evalCom, int index, bool defined)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`defined` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_SetAxisValue_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__System_Int32_System_Double_"></a> SetAxisValue\(ComWrapper<ICamIpcMachineEvaluator\>, int, double\)

Set the value of the axis at the given index (0..AxisCount-1) and mark it defined.

```csharp
public static void SetAxisValue(this ComWrapper<ICamIpcMachineEvaluator> evalCom, int index, double value)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_SetFlip_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__CAMAPI_Machine_TCamApiRobotFlip_System_Boolean_"></a> SetFlip\(ComWrapper<ICamIpcMachineEvaluator\>, TCamApiRobotFlip, bool\)

Set the robot joint configuration flag. Affects the solution picked by CalcNextPos.

```csharp
public static void SetFlip(this ComWrapper<ICamIpcMachineEvaluator> evalCom, TCamApiRobotFlip flip, bool value)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

`flip` [TCamApiRobotFlip](CAMAPI.Machine.TCamApiRobotFlip.md)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_SetNextPos_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__System_Boolean_"></a> SetNextPos\(ComWrapper<ICamIpcMachineEvaluator\>, bool\)

Set the machine to the position computed by the previous CalcNextPos* call.

```csharp
public static void SetNextPos(this ComWrapper<ICamIpcMachineEvaluator> evalCom, bool rotaryOnly)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

`rotaryOnly` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_SetRailControlMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__System_Int32_CAMAPI_Machine_TCamApiRailControlMode_"></a> SetRailControlMode\(ComWrapper<ICamIpcMachineEvaluator\>, int, TCamApiRailControlMode\)

Set how the redundant rail at the given index is resolved.

```csharp
public static void SetRailControlMode(this ComWrapper<ICamIpcMachineEvaluator> evalCom, int index, TCamApiRailControlMode mode)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`mode` [TCamApiRailControlMode](CAMAPI.Machine.TCamApiRailControlMode.md)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_SetTcpmEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__System_Boolean_"></a> SetTcpmEnabled\(ComWrapper<ICamIpcMachineEvaluator\>, bool\)

Enable or disable the Tool center point management (TCPM) mode.

```csharp
public static void SetTcpmEnabled(this ComWrapper<ICamIpcMachineEvaluator> evalCom, bool value)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_SpindleCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__"></a> SpindleCount\(ComWrapper<ICamIpcMachineEvaluator\>\)

Number of spindles in the machine schema.

```csharp
public static int SpindleCount(this ComWrapper<ICamIpcMachineEvaluator> evalCom)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_SpindleSpeed_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__System_Int32_"></a> SpindleSpeed\(ComWrapper<ICamIpcMachineEvaluator\>, int\)

Current speed state of the spindle at the given index (0..SpindleCount-1).

```csharp
public static TCamApiSpindleSpeedState SpindleSpeed(this ComWrapper<ICamIpcMachineEvaluator> evalCom, int spindleIndex)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

`spindleIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TCamApiSpindleSpeedState](CAMAPI.Machine.TCamApiSpindleSpeedState.md)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_TcpmEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__"></a> TcpmEnabled\(ComWrapper<ICamIpcMachineEvaluator\>\)

Current state of the Tool center point management (TCPM) mode.

```csharp
public static bool TcpmEnabled(this ComWrapper<ICamIpcMachineEvaluator> evalCom)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineEvaluatorHelper_WorldWorkpieceConnectorMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__System_Int32_"></a> WorldWorkpieceConnectorMatrix\(ComWrapper<ICamIpcMachineEvaluator\>, int\)

World position of the workpiece connector with the specified index.

```csharp
public static TST3DMatrix WorldWorkpieceConnectorMatrix(this ComWrapper<ICamIpcMachineEvaluator> evalCom, int workpieceConnectorIndex)
```

#### Parameters

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

`workpieceConnectorIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

