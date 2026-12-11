# <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver"></a> Interface ICamApiMachineCLDReceiver

Namespace: [CAMAPI.MCDFormerTypes](CAMAPI.MCDFormerTypes.md)  
Assembly: CAMAPI.MCDFormerTypes.dll  

```csharp
[Guid("58744EF8-5AE5-44C7-9600-E11B671EE5A7")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiMachineCLDReceiver
```

## Properties

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_MachineEvaluator"></a> MachineEvaluator

```csharp
ICamApiMachineEvaluator MachineEvaluator { get; }
```

#### Property Value

 [ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)

## Methods

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_AddAxisBrake_System_Int32_System_Boolean_"></a> AddAxisBrake\(int, bool\)

```csharp
void AddAxisBrake(int AxisIndex, bool Applied)
```

#### Parameters

`AxisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Applied` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_AddCallSub_System_Int32_"></a> AddCallSub\(int\)

```csharp
void AddCallSub(int SubID)
```

#### Parameters

`SubID` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_AddClamp_System_Int32_System_Boolean_"></a> AddClamp\(int, bool\)

```csharp
void AddClamp(int ClampID, bool Clamped)
```

#### Parameters

`ClampID` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Clamped` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_AddFrom_STTypes_TST3DPoint_"></a> AddFrom\(TST3DPoint\)

```csharp
void AddFrom(TST3DPoint FromPoint)
```

#### Parameters

`FromPoint` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_AddGoHome_STTypes_TST3DPoint_"></a> AddGoHome\(TST3DPoint\)

```csharp
void AddGoHome(TST3DPoint HomePoint)
```

#### Parameters

`HomePoint` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_AddMotion_System_Int32_System_Double_"></a> AddMotion\(int, double\)

```csharp
void AddMotion(int AxisIndex, double Value)
```

#### Parameters

`AxisIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_AddOrigin_STTypes_TST3DMatrix_CAMAPI_MCDFormerTypes_TCamApiLocalCSPositioningMode_"></a> AddOrigin\(TST3DMatrix, TCamApiLocalCSPositioningMode\)

```csharp
void AddOrigin(TST3DMatrix M, TCamApiLocalCSPositioningMode PositioningMode)
```

#### Parameters

`M` [TST3DMatrix](STTypes.TST3DMatrix.md)

`PositioningMode` [TCamApiLocalCSPositioningMode](CAMAPI.MCDFormerTypes.TCamApiLocalCSPositioningMode.md)

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_AddOriginByShift_STTypes_TST3DMatrix_"></a> AddOriginByShift\(TST3DMatrix\)

```csharp
void AddOriginByShift(TST3DMatrix ShiftMatrix)
```

#### Parameters

`ShiftMatrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_AddPPFunParam_System_Int32_System_Double_"></a> AddPPFunParam\(int, double\)

```csharp
void AddPPFunParam(int Index, double Value)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_AddPartNo_System_String_"></a> AddPartNo\(string\)

```csharp
void AddPartNo(string Name)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_AddRapid"></a> AddRapid\(\)

```csharp
void AddRapid()
```

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_AddRotaryTable_System_Boolean_System_Double_System_Boolean_System_Int32_"></a> AddRotaryTable\(bool, double, bool, int\)

```csharp
void AddRotaryTable(bool Incremental, double Position, bool CounterClockwise, int Plane)
```

#### Parameters

`Incremental` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Position` [double](https://learn.microsoft.com/dotnet/api/system.double)

`CounterClockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Plane` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_AddSafePos_System_Int32_STTypes_TST3DPoint_"></a> AddSafePos\(int, TST3DPoint\)

```csharp
void AddSafePos(int PointNumber, TST3DPoint SafePoint)
```

#### Parameters

`PointNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`SafePoint` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_AddSelWorkpiece_System_String_"></a> AddSelWorkpiece\(string\)

```csharp
void AddSelWorkpiece(string WorkpieceHolderID)
```

#### Parameters

`WorkpieceHolderID` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_AddStop"></a> AddStop\(\)

```csharp
void AddStop()
```

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_AddSyncAxes_System_Boolean_System_String_System_String_"></a> AddSyncAxes\(bool, string, string\)

```csharp
void AddSyncAxes(bool IsOn, string AxisID1, string AxisID2)
```

#### Parameters

`IsOn` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`AxisID1` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AxisID2` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_AddTakeover_System_Int32_System_String_"></a> AddTakeover\(int, string\)

```csharp
void AddTakeover(int PartIndex, string WorkpieceHolderID)
```

#### Parameters

`PartIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`WorkpieceHolderID` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_AddThread_System_Int32_System_Int32_System_Double_System_Double_"></a> AddThread\(int, int, double, double\)

```csharp
void AddThread(int Orient, int LeadType, double Step, double StartAngle)
```

#### Parameters

`Orient` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`LeadType` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Step` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_CloseMultiMotion"></a> CloseMultiMotion\(\)

```csharp
void CloseMultiMotion()
```

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_ClosePPFun"></a> ClosePPFun\(\)

```csharp
void ClosePPFun()
```

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_EndMakeWorkPath"></a> EndMakeWorkPath\(\)

```csharp
void EndMakeWorkPath()
```

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_LoadTool_System_Int32_"></a> LoadTool\(int\)

```csharp
void LoadTool(int ToolNumber)
```

#### Parameters

`ToolNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_OpenMultiMotion_CAMAPI_MCDFormerTypes_TCamApiGotoMode_"></a> OpenMultiMotion\(TCamApiGotoMode\)

```csharp
void OpenMultiMotion(TCamApiGotoMode mode)
```

#### Parameters

`mode` [TCamApiGotoMode](CAMAPI.MCDFormerTypes.TCamApiGotoMode.md)

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_OpenPPFun_System_Int32_"></a> OpenPPFun\(int\)

```csharp
void OpenPPFun(int SubCode)
```

#### Parameters

`SubCode` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_OutEvaluatorState_CAMAPI_MCDFormerTypes_TCamApiGotoMode_"></a> OutEvaluatorState\(TCamApiGotoMode\)

```csharp
void OutEvaluatorState(TCamApiGotoMode mode)
```

#### Parameters

`mode` [TCamApiGotoMode](CAMAPI.MCDFormerTypes.TCamApiGotoMode.md)

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_OutInterpolation_System_Boolean_"></a> OutInterpolation\(bool\)

```csharp
void OutInterpolation(bool Enable)
```

#### Parameters

`Enable` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_ResetOrigin"></a> ResetOrigin\(\)

```csharp
void ResetOrigin()
```

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_SetInterpolationMode_CAMAPI_MCDFormerTypes_TCamApiInterpolationMode_"></a> SetInterpolationMode\(TCamApiInterpolationMode\)

```csharp
void SetInterpolationMode(TCamApiInterpolationMode mode)
```

#### Parameters

`mode` [TCamApiInterpolationMode](CAMAPI.MCDFormerTypes.TCamApiInterpolationMode.md)

### <a id="CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_SetTCPM_System_Boolean_"></a> SetTCPM\(bool\)

```csharp
void SetTCPM(bool IsOn)
```

#### Parameters

`IsOn` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

