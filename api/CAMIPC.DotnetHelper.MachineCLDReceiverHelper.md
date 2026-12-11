# <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper"></a> Class MachineCLDReceiverHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md) — the machine-side aspect of
the IPC CLData receiver.

NOT REACHABLE over IPC yet: the receiver lives only for the duration of a solver call,
and a solver is an in-process CAMAPI plugin, so an external application is never handed
one. Mirrored for the G-code interpreter, which will run on the same commands. From a
plugin use CAMAPI.DotnetHelper.MachineCLDReceiverHelper instead.

```csharp
public static class MachineCLDReceiverHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MachineCLDReceiverHelper](CAMIPC.DotnetHelper.MachineCLDReceiverHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_AddAxisBrake_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__System_Int32_System_Boolean_"></a> AddAxisBrake\(ComWrapper<ICamIpcMachineCLDReceiver\>, int, bool\)

Apply or release the brake of the axis at the given index (AXESBRAKE).

```csharp
public static void AddAxisBrake(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom, int axisIndex, bool applied)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

`axisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`applied` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_AddCallSub_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__System_Int32_"></a> AddCallSub\(ComWrapper<ICamIpcMachineCLDReceiver\>, int\)

Append a call of the subroutine with the given identifier (CALLSUB).

```csharp
public static void AddCallSub(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom, int subId)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

`subId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_AddClamp_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__System_Int32_System_Boolean_"></a> AddClamp\(ComWrapper<ICamIpcMachineCLDReceiver\>, int, bool\)

Append a clamp command (CLAMP): true clamps, false releases.

```csharp
public static void AddClamp(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom, int clampId, bool clamped)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

`clampId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`clamped` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_AddFrom_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__STTypes_TST3DPoint_"></a> AddFrom\(ComWrapper<ICamIpcMachineCLDReceiver\>, TST3DPoint\)

Append a start-point command (FROM) at the given point.

```csharp
public static void AddFrom(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom, TST3DPoint fromPoint)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

`fromPoint` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_AddGoHome_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__STTypes_TST3DPoint_"></a> AddGoHome\(ComWrapper<ICamIpcMachineCLDReceiver\>, TST3DPoint\)

Append a go-home command (GOHOME) to the given point in machine coordinates.

```csharp
public static void AddGoHome(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom, TST3DPoint homePoint)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

`homePoint` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_AddMotion_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__System_Int32_System_Double_"></a> AddMotion\(ComWrapper<ICamIpcMachineCLDReceiver\>, int, double\)

Set the value of one machine axis in the open frame.

```csharp
public static void AddMotion(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom, int axisIndex, double value)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

`axisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_AddOrigin_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__STTypes_TST3DMatrix_CAMAPI_MCDFormerTypes_TCamApiLocalCSPositioningMode_"></a> AddOrigin\(ComWrapper<ICamIpcMachineCLDReceiver\>, TST3DMatrix, TCamApiLocalCSPositioningMode\)

Append a local coordinate system (ORIGIN) given by its matrix.

```csharp
public static void AddOrigin(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom, TST3DMatrix m, TCamApiLocalCSPositioningMode positioningMode)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

`m` [TST3DMatrix](STTypes.TST3DMatrix.md)

`positioningMode` [TCamApiLocalCSPositioningMode](CAMAPI.MCDFormerTypes.TCamApiLocalCSPositioningMode.md)

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_AddOriginByShift_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__STTypes_TST3DMatrix_"></a> AddOriginByShift\(ComWrapper<ICamIpcMachineCLDReceiver\>, TST3DMatrix\)

Append a local coordinate system (ORIGIN) given as a shift of the current one (G52).

```csharp
public static void AddOriginByShift(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom, TST3DMatrix shiftMatrix)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

`shiftMatrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_AddPPFun_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__System_Int32_System_Collections_Generic_IReadOnlyDictionary_System_Int32_System_Double__"></a> AddPPFun\(ComWrapper<ICamIpcMachineCLDReceiver\>, int, IReadOnlyDictionary<int, double\>\)

Append a postprocessor-function command (PPFUN) with the given subcode and parameters,
indexed from 1 as the postprocessor numbers them.

```csharp
public static void AddPPFun(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom, int subCode, IReadOnlyDictionary<int, double> parameters)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

`subCode` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`parameters` [IReadOnlyDictionary](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlydictionary\-2)<[int](https://learn.microsoft.com/dotnet/api/system.int32), [double](https://learn.microsoft.com/dotnet/api/system.double)\>

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_AddPartNo_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__System_String_"></a> AddPartNo\(ComWrapper<ICamIpcMachineCLDReceiver\>, string\)

Append a program-name command (PARTNO).

```csharp
public static void AddPartNo(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom, string name)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_AddRapid_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__"></a> AddRapid\(ComWrapper<ICamIpcMachineCLDReceiver\>\)

Switch the following moves to the rapid feed (RAPID).

```csharp
public static void AddRapid(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_AddRotaryTable_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__System_Boolean_System_Double_System_Boolean_System_Int32_"></a> AddRotaryTable\(ComWrapper<ICamIpcMachineCLDReceiver\>, bool, double, bool, int\)

Append a rotary-table positioning command (ROTABLE) for the given plane.

```csharp
public static void AddRotaryTable(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom, bool incremental, double position, bool counterClockwise, int plane)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

`incremental` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`position` [double](https://learn.microsoft.com/dotnet/api/system.double)

`counterClockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`plane` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_AddSafePos_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__System_Int32_STTypes_TST3DPoint_"></a> AddSafePos\(ComWrapper<ICamIpcMachineCLDReceiver\>, int, TST3DPoint\)

Append a safe-position command (SAFPOS).

```csharp
public static void AddSafePos(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom, int pointNumber, TST3DPoint safePoint)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

`pointNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`safePoint` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_AddSelWorkpiece_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__System_String_"></a> AddSelWorkpiece\(ComWrapper<ICamIpcMachineCLDReceiver\>, string\)

Append an active-workpiece command (SELWORKPIECE) for the given holder.

```csharp
public static void AddSelWorkpiece(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom, string workpieceHolderId)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

`workpieceHolderId` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_AddStop_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__"></a> AddStop\(ComWrapper<ICamIpcMachineCLDReceiver\>\)

Append an unconditional program stop (STOP).

```csharp
public static void AddStop(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_AddSyncAxes_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__System_Boolean_System_String_System_String_"></a> AddSyncAxes\(ComWrapper<ICamIpcMachineCLDReceiver\>, bool, string, string\)

Turn synchronization of the two axes on or off (SYNCAXES).

```csharp
public static void AddSyncAxes(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom, bool isOn, string axisId1, string axisId2)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

`isOn` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`axisId1` [string](https://learn.microsoft.com/dotnet/api/system.string)

`axisId2` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_AddTakeover_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__System_Int32_System_String_"></a> AddTakeover\(ComWrapper<ICamIpcMachineCLDReceiver\>, int, string\)

Append a workpiece-takeover command (TAKEOVER).

```csharp
public static void AddTakeover(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom, int partIndex, string workpieceHolderId)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

`partIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`workpieceHolderId` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_AddThread_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__System_Int32_System_Int32_System_Double_System_Double_"></a> AddThread\(ComWrapper<ICamIpcMachineCLDReceiver\>, int, int, double, double\)

Append a single-pass thread command (THREAD).

```csharp
public static void AddThread(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom, int orient, int leadType, double step, double startAngle)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

`orient` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`leadType` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`step` [double](https://learn.microsoft.com/dotnet/api/system.double)

`startAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_CloseMultiMotion_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__"></a> CloseMultiMotion\(ComWrapper<ICamIpcMachineCLDReceiver\>\)

Close the frame opened by OpenMultiMotion and append it to the toolpath.

```csharp
public static void CloseMultiMotion(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_EndMakeWorkPath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__"></a> EndMakeWorkPath\(ComWrapper<ICamIpcMachineCLDReceiver\>\)

Tell CAM that nothing more will be appended, so the calculation waiting for this
receiver can go on. Call it as the last thing in the event handler.

```csharp
public static void EndMakeWorkPath(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_LoadTool_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__System_Int32_"></a> LoadTool\(ComWrapper<ICamIpcMachineCLDReceiver\>, int\)

Append a tool-load command for the tool with the given number.

```csharp
public static void LoadTool(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom, int toolNumber)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

`toolNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_MachineEvaluator_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__"></a> MachineEvaluator\(ComWrapper<ICamIpcMachineCLDReceiver\>\)

The live machine evaluator of the former.

```csharp
public static ComWrapper<ICamIpcMachineEvaluator> MachineEvaluator(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_OpenMultiMotion_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__CAMAPI_MCDFormerTypes_TCamApiGotoMode_"></a> OpenMultiMotion\(ComWrapper<ICamIpcMachineCLDReceiver\>, TCamApiGotoMode\)

Begin a frame whose axis values are supplied by the caller via AddMotion.

```csharp
public static void OpenMultiMotion(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom, TCamApiGotoMode mode)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

`mode` [TCamApiGotoMode](CAMAPI.MCDFormerTypes.TCamApiGotoMode.md)

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_OutEvaluatorState_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__CAMAPI_MCDFormerTypes_TCamApiGotoMode_"></a> OutEvaluatorState\(ComWrapper<ICamIpcMachineCLDReceiver\>, TCamApiGotoMode\)

Append one frame built from the current state of the machine evaluator.

```csharp
public static void OutEvaluatorState(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom, TCamApiGotoMode mode)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

`mode` [TCamApiGotoMode](CAMAPI.MCDFormerTypes.TCamApiGotoMode.md)

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_OutInterpolation_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__System_Boolean_"></a> OutInterpolation\(ComWrapper<ICamIpcMachineCLDReceiver\>, bool\)

Append the switch of the control system to the mode asked for (INTERP).

```csharp
public static void OutInterpolation(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom, bool enable)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

`enable` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_ResetOrigin_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__"></a> ResetOrigin\(ComWrapper<ICamIpcMachineCLDReceiver\>\)

Drop the local coordinate system appended last.

```csharp
public static void ResetOrigin(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_SetInterpolationMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__CAMAPI_MCDFormerTypes_TCamApiInterpolationMode_"></a> SetInterpolationMode\(ComWrapper<ICamIpcMachineCLDReceiver\>, TCamApiInterpolationMode\)

Ask for the interpolation mode the following moves are output in.

```csharp
public static void SetInterpolationMode(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom, TCamApiInterpolationMode mode)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

`mode` [TCamApiInterpolationMode](CAMAPI.MCDFormerTypes.TCamApiInterpolationMode.md)

### <a id="CAMIPC_DotnetHelper_MachineCLDReceiverHelper_SetTCPM_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver__System_Boolean_"></a> SetTCPM\(ComWrapper<ICamIpcMachineCLDReceiver\>, bool\)

Turn the tool centre point management of the control system on or off (RTCP).

```csharp
public static void SetTCPM(this ComWrapper<ICamIpcMachineCLDReceiver> receiverCom, bool isOn)
```

#### Parameters

`receiverCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)\>

`isOn` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

