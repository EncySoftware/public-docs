# <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper"></a> Class MachineEvaluatorHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)

```csharp
public static class MachineEvaluatorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MachineEvaluatorHelper](CAMAPI.DotnetHelper.MachineEvaluatorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_AxisCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__"></a> AxisCount\(ComWrapper<ICamApiMachineEvaluator\>\)

Number of machine axes

```csharp
public static int AxisCount(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_CalcNextPos_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__STTypes_TST5DPoint_System_Boolean_System_Boolean_System_Boolean_"></a> CalcNextPos\(ComWrapper<ICamApiMachineEvaluator\>, TST5DPoint, bool, bool, bool\)

Calculate machine position by 5D point and AngleAroundTool. Result in NextPos

```csharp
public static bool CalcNextPos(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom, TST5DPoint p, bool alternate, bool checkAllVariants, bool ignoreRailsLimits)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

[Machine](CAMAPI.Machine.md) evaluator

`p` [TST5DPoint](STTypes.TST5DPoint.md)

5D point

`alternate` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

take alternative solution

`checkAllVariants` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

check all solutions

`ignoreRailsLimits` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

ignore rails limits

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

true if succeeded

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_CalcNextPos5D_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__STTypes_TST5DPoint_System_Boolean_System_Boolean_System_Boolean_"></a> CalcNextPos5D\(ComWrapper<ICamApiMachineEvaluator\>, TST5DPoint, bool, bool, bool\)

Calculate machine position by 5D point. Result in NextPos

```csharp
public static bool CalcNextPos5D(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom, TST5DPoint p, bool alternate, bool checkAllVariants, bool ignoreRailsLimits)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

[Machine](CAMAPI.Machine.md) evaluator

`p` [TST5DPoint](STTypes.TST5DPoint.md)

5D point

`alternate` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

take alternative solution

`checkAllVariants` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

check all solutions

`ignoreRailsLimits` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

ignore rails limits

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

true if succeeded

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_CalcNextPos6D_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__STTypes_TST3DMatrix_System_Boolean_System_Boolean_"></a> CalcNextPos6D\(ComWrapper<ICamApiMachineEvaluator\>, TST3DMatrix, bool, bool\)

Calculate machine position by 6D point. Result in NextPos

```csharp
public static bool CalcNextPos6D(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom, TST3DMatrix p, bool alternate, bool checkAllVariants)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

[Machine](CAMAPI.Machine.md) evaluator

`p` [TST3DMatrix](STTypes.TST3DMatrix.md)

6D point

`alternate` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

take alternative solution

`checkAllVariants` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

check all solutions

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

true if succeeded

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_GeomToNC_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__STTypes_TST3DMatrix_"></a> GeomToNC\(ComWrapper<ICamApiMachineEvaluator\>, TST3DMatrix\)

Convert matrix from geometry to NC coordinates

```csharp
public static TST3DMatrix GeomToNC(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom, TST3DMatrix matrix)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_GetAbsoluteMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__"></a> GetAbsoluteMatrix\(ComWrapper<ICamApiMachineEvaluator\>\)

Get the absolute position of the current tool's coordinate system relative to the current workpiece coordinate system

```csharp
public static TST3DMatrix GetAbsoluteMatrix(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_GetAxisDefined_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__System_Int32_"></a> GetAxisDefined\(ComWrapper<ICamApiMachineEvaluator\>, int\)

Whether the axis at the given index has a defined value

```csharp
public static bool GetAxisDefined(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom, int index)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_GetAxisInfo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__System_Int32_"></a> GetAxisInfo\(ComWrapper<ICamApiMachineEvaluator\>, int\)

Static information about the axis at the given index (0..AxisCount-1)

```csharp
public static TCamApiMachineAxisInfo GetAxisInfo(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom, int index)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TCamApiMachineAxisInfo](CAMAPI.Machine.TCamApiMachineAxisInfo.md)

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_GetAxisValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__System_Int32_"></a> GetAxisValue\(ComWrapper<ICamApiMachineEvaluator\>, int\)

Current value of the axis at the given index (0..AxisCount-1)

```csharp
public static double GetAxisValue(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom, int index)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_GetCurrentWorkpieceCSID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__"></a> GetCurrentWorkpieceCSID\(ComWrapper<ICamApiMachineEvaluator\>\)

Returns the current workpiece CS (G54) identifier, e.g. "G54"

```csharp
public static string GetCurrentWorkpieceCSID(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_GetCurrentWorkpieceCSMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__"></a> GetCurrentWorkpieceCSMatrix\(ComWrapper<ICamApiMachineEvaluator\>\)

Returns the current workpiece CS (G54) matrix relative to the workpiece connector

```csharp
public static TST3DMatrix GetCurrentWorkpieceCSMatrix(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_GetCurrentWorkpieceCSWorldMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__"></a> GetCurrentWorkpieceCSWorldMatrix\(ComWrapper<ICamApiMachineEvaluator\>\)

Returns the current workpiece CS (G54) matrix relative to the world CS. The result depends on TCPM mode.

```csharp
public static TST3DMatrix GetCurrentWorkpieceCSWorldMatrix(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_GetFlip_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__CAMAPI_Machine_TCamApiRobotFlip_"></a> GetFlip\(ComWrapper<ICamApiMachineEvaluator\>, TCamApiRobotFlip\)

Robot joint configuration flag: false - direct, true - inverted

```csharp
public static bool GetFlip(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom, TCamApiRobotFlip flip)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

`flip` [TCamApiRobotFlip](CAMAPI.Machine.TCamApiRobotFlip.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_GetRailControlMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__System_Int32_"></a> GetRailControlMode\(ComWrapper<ICamApiMachineEvaluator\>, int\)

How the redundant rail at the given index (0..RailCount-1) is resolved

```csharp
public static TCamApiRailControlMode GetRailControlMode(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom, int index)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TCamApiRailControlMode](CAMAPI.Machine.TCamApiRailControlMode.md)

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_GetWorldWorkpieceConnectorMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__System_Int32_"></a> GetWorldWorkpieceConnectorMatrix\(ComWrapper<ICamApiMachineEvaluator\>, int\)

Get the world position of workpiece connector with specific index

```csharp
public static TST3DMatrix GetWorldWorkpieceConnectorMatrix(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom, int workpieceConnectorIndex)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

[Machine](CAMAPI.Machine.md) evaluator

`workpieceConnectorIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Index of the workpiece connector

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_IsRobot_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__"></a> IsRobot\(ComWrapper<ICamApiMachineEvaluator\>\)

Whether the machine schema is a robot (robot flips and rails apply)

```csharp
public static bool IsRobot(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_NCToGeom_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__STTypes_TST3DMatrix_"></a> NCToGeom\(ComWrapper<ICamApiMachineEvaluator\>, TST3DMatrix\)

Convert matrix from NC to geometry coordinates

```csharp
public static TST3DMatrix NCToGeom(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom, TST3DMatrix matrix)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_NextPosOutOfLimits_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__"></a> NextPosOutOfLimits\(ComWrapper<ICamApiMachineEvaluator\>\)

True when the position found by the last CalcNextPos call is unreachable: either no
solution was found, or an axis, a robot joint or a positioner axis is beyond its limit.
This is the same check that turns an axis value red in the machine control panel.

```csharp
public static bool NextPosOutOfLimits(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_PutNextPosInLimits_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__"></a> PutNextPosInLimits\(ComWrapper<ICamApiMachineEvaluator\>\)

Bring the position computed by CalcNextPos into the axis travel limits. False when no
in-limits solution exists

```csharp
public static bool PutNextPosInLimits(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_RailCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__"></a> RailCount\(ComWrapper<ICamApiMachineEvaluator\>\)

Number of redundant robot rail axes

```csharp
public static int RailCount(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_SetAxisDefined_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__System_Int32_System_Boolean_"></a> SetAxisDefined\(ComWrapper<ICamApiMachineEvaluator\>, int, bool\)

Mark the axis at the given index as defined or undefined, without changing its value

```csharp
public static void SetAxisDefined(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom, int index, bool defined)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`defined` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_SetAxisValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__System_Int32_System_Double_"></a> SetAxisValue\(ComWrapper<ICamApiMachineEvaluator\>, int, double\)

Set the value of the axis at the given index (0..AxisCount-1) and mark it defined

```csharp
public static void SetAxisValue(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom, int index, double value)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_SetFlip_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__CAMAPI_Machine_TCamApiRobotFlip_System_Boolean_"></a> SetFlip\(ComWrapper<ICamApiMachineEvaluator\>, TCamApiRobotFlip, bool\)

Set the robot joint configuration flag. Affects the solution picked by CalcNextPos

```csharp
public static void SetFlip(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom, TCamApiRobotFlip flip, bool value)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

`flip` [TCamApiRobotFlip](CAMAPI.Machine.TCamApiRobotFlip.md)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_SetNextPos_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__System_Boolean_"></a> SetNextPos\(ComWrapper<ICamApiMachineEvaluator\>, bool\)

Set the machine to the position by the previous call of CalcNextPos

```csharp
public static void SetNextPos(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom, bool rotaryOnly)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

[Machine](CAMAPI.Machine.md) evaluator

`rotaryOnly` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

If true, only rotary axes are moved

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_SetRailControlMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__System_Int32_CAMAPI_Machine_TCamApiRailControlMode_"></a> SetRailControlMode\(ComWrapper<ICamApiMachineEvaluator\>, int, TCamApiRailControlMode\)

Set how the redundant rail at the given index is resolved

```csharp
public static void SetRailControlMode(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom, int index, TCamApiRailControlMode mode)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`mode` [TCamApiRailControlMode](CAMAPI.Machine.TCamApiRailControlMode.md)

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_SetTCPMEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__System_Boolean_"></a> SetTCPMEnabled\(ComWrapper<ICamApiMachineEvaluator\>, bool\)

Set state of the Tool center point management (TCPM) mode

```csharp
public static void SetTCPMEnabled(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom, bool value)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineEvaluatorHelper_TCPMEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__"></a> TCPMEnabled\(ComWrapper<ICamApiMachineEvaluator\>\)

Current state of the Tool center point management (TCPM) mode

```csharp
public static bool TCPMEnabled(this ComWrapper<ICamApiMachineEvaluator> evaluatorCom)
```

#### Parameters

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

