# <a id="CAMIPC_Machine_ICamIpcMachineEvaluator"></a> Interface ICamIpcMachineEvaluator

Namespace: [CAMIPC.Machine](CAMIPC.Machine.md)  
Assembly: CAMIPC.Machine.dll  

```csharp
[Guid("18CC27D0-9D02-4AD6-9C97-2A9A8862991A")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMachineEvaluator
```

## Properties

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_TCPMEnabled"></a> TCPMEnabled

```csharp
bool TCPMEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_CalcNextPos_STTypes_TST5DPoint_System_Boolean_System_Boolean_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> CalcNextPos\(TST5DPoint, bool, bool, bool, ref TExecuteContext\)

```csharp
bool CalcNextPos(TST5DPoint p, bool Alternate, bool CheckAllVariants, bool IgnoreRailsLimits, ref TExecuteContext ExecuteContext)
```

#### Parameters

`p` [TST5DPoint](STTypes.TST5DPoint.md)

`Alternate` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`CheckAllVariants` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`IgnoreRailsLimits` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_CalcNextPos5D_STTypes_TST5DPoint_System_Boolean_System_Boolean_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> CalcNextPos5D\(TST5DPoint, bool, bool, bool, ref TExecuteContext\)

```csharp
bool CalcNextPos5D(TST5DPoint p, bool Alternate, bool CheckAllVariants, bool IgnoreRailsLimits, ref TExecuteContext ExecuteContext)
```

#### Parameters

`p` [TST5DPoint](STTypes.TST5DPoint.md)

`Alternate` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`CheckAllVariants` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`IgnoreRailsLimits` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_CalcNextPos6D_STTypes_TST3DMatrix_System_Boolean_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> CalcNextPos6D\(TST3DMatrix, bool, bool, ref TExecuteContext\)

```csharp
bool CalcNextPos6D(TST3DMatrix matrix, bool Alternate, bool CheckAllVariants, ref TExecuteContext ExecuteContext)
```

#### Parameters

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`Alternate` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`CheckAllVariants` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_GeomToNC_STTypes_TST3DMatrix_CAMIPC_ExecuteContext_TExecuteContext__"></a> GeomToNC\(TST3DMatrix, ref TExecuteContext\)

```csharp
TST3DMatrix GeomToNC(TST3DMatrix matrix, ref TExecuteContext ExecuteContext)
```

#### Parameters

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_GetAbsoluteMatrix_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAbsoluteMatrix\(ref TExecuteContext\)

```csharp
TST3DMatrix GetAbsoluteMatrix(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_GetActiveSpindleIndex_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetActiveSpindleIndex\(ref TExecuteContext\)

```csharp
int GetActiveSpindleIndex(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_GetAxisCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAxisCount\(ref TExecuteContext\)

```csharp
int GetAxisCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_GetAxisDefined_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAxisDefined\(int, ref TExecuteContext\)

```csharp
bool GetAxisDefined(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_GetAxisInfo_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAxisInfo\(int, ref TExecuteContext\)

```csharp
TCamApiMachineAxisInfo GetAxisInfo(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TCamApiMachineAxisInfo](CAMAPI.Machine.TCamApiMachineAxisInfo.md)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_GetAxisValue_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAxisValue\(int, ref TExecuteContext\)

```csharp
double GetAxisValue(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_GetChannelCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetChannelCount\(ref TExecuteContext\)

```csharp
int GetChannelCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_GetChannelFeed_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetChannelFeed\(int, ref TExecuteContext\)

```csharp
TCamApiChannelFeedState GetChannelFeed(int ChannelIndex, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ChannelIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TCamApiChannelFeedState](CAMAPI.Machine.TCamApiChannelFeedState.md)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_GetCurrentWorkpieceCSID_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCurrentWorkpieceCSID\(ref TExecuteContext\)

```csharp
string GetCurrentWorkpieceCSID(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_GetCurrentWorkpieceCSMatrix_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCurrentWorkpieceCSMatrix\(ref TExecuteContext\)

```csharp
TST3DMatrix GetCurrentWorkpieceCSMatrix(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_GetCurrentWorkpieceCSWorldMatrix_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCurrentWorkpieceCSWorldMatrix\(ref TExecuteContext\)

```csharp
TST3DMatrix GetCurrentWorkpieceCSWorldMatrix(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_GetFlip_CAMAPI_Machine_TCamApiRobotFlip_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFlip\(TCamApiRobotFlip, ref TExecuteContext\)

```csharp
bool GetFlip(TCamApiRobotFlip Flip, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Flip` [TCamApiRobotFlip](CAMAPI.Machine.TCamApiRobotFlip.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_GetIsRobot_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsRobot\(ref TExecuteContext\)

```csharp
bool GetIsRobot(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_GetNextPosOutOfLimits_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetNextPosOutOfLimits\(ref TExecuteContext\)

```csharp
bool GetNextPosOutOfLimits(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_GetRailControlMode_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetRailControlMode\(int, ref TExecuteContext\)

```csharp
TCamApiRailControlMode GetRailControlMode(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TCamApiRailControlMode](CAMAPI.Machine.TCamApiRailControlMode.md)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_GetRailCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetRailCount\(ref TExecuteContext\)

```csharp
int GetRailCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_GetSpindleCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSpindleCount\(ref TExecuteContext\)

```csharp
int GetSpindleCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_GetSpindleSpeed_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSpindleSpeed\(int, ref TExecuteContext\)

```csharp
TCamApiSpindleSpeedState GetSpindleSpeed(int SpindleIndex, ref TExecuteContext ExecuteContext)
```

#### Parameters

`SpindleIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TCamApiSpindleSpeedState](CAMAPI.Machine.TCamApiSpindleSpeedState.md)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_GetWorldWorkpieceConnectorMatrix_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetWorldWorkpieceConnectorMatrix\(int, ref TExecuteContext\)

```csharp
TST3DMatrix GetWorldWorkpieceConnectorMatrix(int WorkpieceConnectorIndex, ref TExecuteContext ExecuteContext)
```

#### Parameters

`WorkpieceConnectorIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_NCToGeom_STTypes_TST3DMatrix_CAMIPC_ExecuteContext_TExecuteContext__"></a> NCToGeom\(TST3DMatrix, ref TExecuteContext\)

```csharp
TST3DMatrix NCToGeom(TST3DMatrix matrix, ref TExecuteContext ExecuteContext)
```

#### Parameters

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_PutNextPosInLimits_CAMIPC_ExecuteContext_TExecuteContext__"></a> PutNextPosInLimits\(ref TExecuteContext\)

```csharp
bool PutNextPosInLimits(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_SetAxisDefined_System_Int32_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetAxisDefined\(int, bool, ref TExecuteContext\)

```csharp
void SetAxisDefined(int Index, bool Defined, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Defined` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_SetAxisValue_System_Int32_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetAxisValue\(int, double, ref TExecuteContext\)

```csharp
void SetAxisValue(int Index, double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_SetFlip_CAMAPI_Machine_TCamApiRobotFlip_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetFlip\(TCamApiRobotFlip, bool, ref TExecuteContext\)

```csharp
void SetFlip(TCamApiRobotFlip Flip, bool Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Flip` [TCamApiRobotFlip](CAMAPI.Machine.TCamApiRobotFlip.md)

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_SetNextPos_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetNextPos\(bool, ref TExecuteContext\)

```csharp
void SetNextPos(bool RotaryOnly, ref TExecuteContext ExecuteContext)
```

#### Parameters

`RotaryOnly` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Machine_ICamIpcMachineEvaluator_SetRailControlMode_System_Int32_CAMAPI_Machine_TCamApiRailControlMode_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetRailControlMode\(int, TCamApiRailControlMode, ref TExecuteContext\)

```csharp
void SetRailControlMode(int Index, TCamApiRailControlMode Mode, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Mode` [TCamApiRailControlMode](CAMAPI.Machine.TCamApiRailControlMode.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

