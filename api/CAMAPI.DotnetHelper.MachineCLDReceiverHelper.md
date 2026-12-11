# <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper"></a> Class MachineCLDReceiverHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md) - the machine-side aspect of
the CLData receiver a solver receives when the operation type declares MachineCLData.
Obtained by QueryInterface on [ICamApiCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiCLDReceiver.md):
<code>cldFormer as [ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)</code>, null on the geometric CLData path.

Both the receiver and the evaluator behind it are valid for the duration of the solver
call only - do not store either past MakeWorkPath.

```csharp
public static class MachineCLDReceiverHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MachineCLDReceiverHelper](CAMAPI.DotnetHelper.MachineCLDReceiverHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_AddAxisBrake_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__System_Int32_System_Boolean_"></a> AddAxisBrake\(ComWrapper<ICamApiMachineCLDReceiver\>, int, bool\)

Apply or release the brake of the axis at the given index (AXESBRAKE)

```csharp
public static void AddAxisBrake(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom, int axisIndex, bool applied)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

`axisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`applied` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_AddCallSub_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__System_Int32_"></a> AddCallSub\(ComWrapper<ICamApiMachineCLDReceiver\>, int\)

Append a call of the subroutine with the given identifier (CALLSUB)

```csharp
public static void AddCallSub(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom, int subId)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

`subId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_AddClamp_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__System_Int32_System_Boolean_"></a> AddClamp\(ComWrapper<ICamApiMachineCLDReceiver\>, int, bool\)

Append a clamp command (CLAMP): true clamps, false releases

```csharp
public static void AddClamp(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom, int clampId, bool clamped)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

`clampId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`clamped` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_AddFrom_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__STTypes_TST3DPoint_"></a> AddFrom\(ComWrapper<ICamApiMachineCLDReceiver\>, TST3DPoint\)

Append a start-point command (FROM) at the given point

```csharp
public static void AddFrom(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom, TST3DPoint fromPoint)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

`fromPoint` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_AddGoHome_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__STTypes_TST3DPoint_"></a> AddGoHome\(ComWrapper<ICamApiMachineCLDReceiver\>, TST3DPoint\)

Append a go-home command (GOHOME) to the given point in machine coordinates

```csharp
public static void AddGoHome(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom, TST3DPoint homePoint)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

`homePoint` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_AddMotion_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__System_Int32_System_Double_"></a> AddMotion\(ComWrapper<ICamApiMachineCLDReceiver\>, int, double\)

Set the value of one machine axis in the open frame

```csharp
public static void AddMotion(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom, int axisIndex, double value)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

`axisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_AddOrigin_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__STTypes_TST3DMatrix_CAMAPI_MCDFormerTypes_TCamApiLocalCSPositioningMode_"></a> AddOrigin\(ComWrapper<ICamApiMachineCLDReceiver\>, TST3DMatrix, TCamApiLocalCSPositioningMode\)

Append a local coordinate system (ORIGIN) given by its matrix

```csharp
public static void AddOrigin(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom, TST3DMatrix m, TCamApiLocalCSPositioningMode positioningMode)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

`m` [TST3DMatrix](STTypes.TST3DMatrix.md)

`positioningMode` [TCamApiLocalCSPositioningMode](CAMAPI.MCDFormerTypes.TCamApiLocalCSPositioningMode.md)

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_AddOriginByShift_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__STTypes_TST3DMatrix_"></a> AddOriginByShift\(ComWrapper<ICamApiMachineCLDReceiver\>, TST3DMatrix\)

Append a local coordinate system (ORIGIN) given as a shift of the current one (G52)

```csharp
public static void AddOriginByShift(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom, TST3DMatrix shiftMatrix)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

`shiftMatrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_AddPPFun_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__System_Int32_System_Collections_Generic_IReadOnlyDictionary_System_Int32_System_Double__"></a> AddPPFun\(ComWrapper<ICamApiMachineCLDReceiver\>, int, IReadOnlyDictionary<int, double\>\)

Append a postprocessor-function command (PPFUN) with the given subcode and parameters,
indexed from 1 as the postprocessor numbers them

```csharp
public static void AddPPFun(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom, int subCode, IReadOnlyDictionary<int, double> parameters)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

`subCode` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`parameters` [IReadOnlyDictionary](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlydictionary\-2)<[int](https://learn.microsoft.com/dotnet/api/system.int32), [double](https://learn.microsoft.com/dotnet/api/system.double)\>

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_AddPartNo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__System_String_"></a> AddPartNo\(ComWrapper<ICamApiMachineCLDReceiver\>, string\)

Append a program-name command (PARTNO)

```csharp
public static void AddPartNo(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom, string name)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_AddRapid_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__"></a> AddRapid\(ComWrapper<ICamApiMachineCLDReceiver\>\)

Switch the following moves to the rapid feed (RAPID)

```csharp
public static void AddRapid(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_AddRotaryTable_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__System_Boolean_System_Double_System_Boolean_System_Int32_"></a> AddRotaryTable\(ComWrapper<ICamApiMachineCLDReceiver\>, bool, double, bool, int\)

Append a rotary-table positioning command (ROTABLE) for the given plane

```csharp
public static void AddRotaryTable(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom, bool incremental, double position, bool counterClockwise, int plane)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

`incremental` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`position` [double](https://learn.microsoft.com/dotnet/api/system.double)

`counterClockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`plane` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_AddSafePos_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__System_Int32_STTypes_TST3DPoint_"></a> AddSafePos\(ComWrapper<ICamApiMachineCLDReceiver\>, int, TST3DPoint\)

Append a safe-position command (SAFPOS): the numbered safe point, or the coordinates
when the machine has no numbered points

```csharp
public static void AddSafePos(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom, int pointNumber, TST3DPoint safePoint)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

`pointNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`safePoint` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_AddSelWorkpiece_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__System_String_"></a> AddSelWorkpiece\(ComWrapper<ICamApiMachineCLDReceiver\>, string\)

Append an active-workpiece command (SELWORKPIECE) for the given holder

```csharp
public static void AddSelWorkpiece(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom, string workpieceHolderId)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

`workpieceHolderId` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_AddStop_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__"></a> AddStop\(ComWrapper<ICamApiMachineCLDReceiver\>\)

Append an unconditional program stop (STOP)

```csharp
public static void AddStop(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_AddSyncAxes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__System_Boolean_System_String_System_String_"></a> AddSyncAxes\(ComWrapper<ICamApiMachineCLDReceiver\>, bool, string, string\)

Turn synchronization of the two axes on or off (SYNCAXES)

```csharp
public static void AddSyncAxes(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom, bool isOn, string axisId1, string axisId2)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

`isOn` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`axisId1` [string](https://learn.microsoft.com/dotnet/api/system.string)

`axisId2` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_AddTakeover_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__System_Int32_System_String_"></a> AddTakeover\(ComWrapper<ICamApiMachineCLDReceiver\>, int, string\)

Append a workpiece-takeover command (TAKEOVER)

```csharp
public static void AddTakeover(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom, int partIndex, string workpieceHolderId)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

`partIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`workpieceHolderId` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_AddThread_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__System_Int32_System_Int32_System_Double_System_Double_"></a> AddThread\(ComWrapper<ICamApiMachineCLDReceiver\>, int, int, double, double\)

Append a single-pass thread command (THREAD)

```csharp
public static void AddThread(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom, int orient, int leadType, double step, double startAngle)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

`orient` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`leadType` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`step` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_CloseMultiMotion_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__"></a> CloseMultiMotion\(ComWrapper<ICamApiMachineCLDReceiver\>\)

Close the frame opened by OpenMultiMotion and append it to the toolpath

```csharp
public static void CloseMultiMotion(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_EndMakeWorkPath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__"></a> EndMakeWorkPath\(ComWrapper<ICamApiMachineCLDReceiver\>\)

Tell the host that nothing more will be appended. Only needed by an external
application that got the receiver through the machine CLData event

```csharp
public static void EndMakeWorkPath(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_LoadTool_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__System_Int32_"></a> LoadTool\(ComWrapper<ICamApiMachineCLDReceiver\>, int\)

Append a tool-load command for the tool with the given number in the program

```csharp
public static void LoadTool(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom, int toolNumber)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

`toolNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_MachineEvaluator_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__"></a> MachineEvaluator\(ComWrapper<ICamApiMachineCLDReceiver\>\)

The live machine evaluator of the former: kinematics, axis state, robot configuration

```csharp
public static ComWrapper<ICamApiMachineEvaluator> MachineEvaluator(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_OpenMultiMotion_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__CAMAPI_MCDFormerTypes_TCamApiGotoMode_"></a> OpenMultiMotion\(ComWrapper<ICamApiMachineCLDReceiver\>, TCamApiGotoMode\)

Begin a frame whose axis values are supplied by the caller via AddMotion

```csharp
public static void OpenMultiMotion(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom, TCamApiGotoMode mode)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

`mode` [TCamApiGotoMode](CAMAPI.MCDFormerTypes.TCamApiGotoMode.md)

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_OutEvaluatorState_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__CAMAPI_MCDFormerTypes_TCamApiGotoMode_"></a> OutEvaluatorState\(ComWrapper<ICamApiMachineCLDReceiver\>, TCamApiGotoMode\)

Append one frame built from the current state of the machine evaluator

```csharp
public static void OutEvaluatorState(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom, TCamApiGotoMode mode)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

`mode` [TCamApiGotoMode](CAMAPI.MCDFormerTypes.TCamApiGotoMode.md)

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_OutInterpolation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__System_Boolean_"></a> OutInterpolation\(ComWrapper<ICamApiMachineCLDReceiver\>, bool\)

Append the switch of the control system to the mode asked for (INTERP)

```csharp
public static void OutInterpolation(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom, bool enable)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

`enable` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_ResetOrigin_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__"></a> ResetOrigin\(ComWrapper<ICamApiMachineCLDReceiver\>\)

Drop the local coordinate system appended last

```csharp
public static void ResetOrigin(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_SetInterpolationMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__CAMAPI_MCDFormerTypes_TCamApiInterpolationMode_"></a> SetInterpolationMode\(ComWrapper<ICamApiMachineCLDReceiver\>, TCamApiInterpolationMode\)

Ask for the interpolation mode the following moves are output in

```csharp
public static void SetInterpolationMode(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom, TCamApiInterpolationMode mode)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

`mode` [TCamApiInterpolationMode](CAMAPI.MCDFormerTypes.TCamApiInterpolationMode.md)

### <a id="CAMAPI_DotnetHelper_MachineCLDReceiverHelper_SetTCPM_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver__System_Boolean_"></a> SetTCPM\(ComWrapper<ICamApiMachineCLDReceiver\>, bool\)

Turn the tool centre point management of the control system on or off (RTCP)

```csharp
public static void SetTCPM(this ComWrapper<ICamApiMachineCLDReceiver> receiverCom, bool isOn)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)\>

`isOn` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

