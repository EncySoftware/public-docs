# <a id="CAMAPI_Machine_ICamApiMachineEvaluator"></a> Interface ICamApiMachineEvaluator

Namespace: [CAMAPI.Machine](CAMAPI.Machine.md)  
Assembly: CAMAPI.Machine.dll  

```csharp
[Guid("B14BEFD9-E63F-4E87-BA5B-0AEC1AA97F46")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiMachineEvaluator
```

## Properties

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_ActiveSpindleIndex"></a> ActiveSpindleIndex

```csharp
int ActiveSpindleIndex { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_AxisCount"></a> AxisCount

```csharp
int AxisCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_ChannelCount"></a> ChannelCount

```csharp
int ChannelCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_IsRobot"></a> IsRobot

```csharp
bool IsRobot { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_NextPosOutOfLimits"></a> NextPosOutOfLimits

```csharp
bool NextPosOutOfLimits { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_RailCount"></a> RailCount

```csharp
int RailCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_SpindleCount"></a> SpindleCount

```csharp
int SpindleCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_TCPMEnabled"></a> TCPMEnabled

```csharp
bool TCPMEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_CalcNextPos_STTypes_TST5DPoint_System_Boolean_System_Boolean_System_Boolean_"></a> CalcNextPos\(TST5DPoint, bool, bool, bool\)

```csharp
bool CalcNextPos(TST5DPoint p, bool Alternate, bool CheckAllVariants, bool IgnoreRailsLimits)
```

#### Parameters

`p` [TST5DPoint](STTypes.TST5DPoint.md)

`Alternate` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`CheckAllVariants` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`IgnoreRailsLimits` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_CalcNextPos5D_STTypes_TST5DPoint_System_Boolean_System_Boolean_System_Boolean_"></a> CalcNextPos5D\(TST5DPoint, bool, bool, bool\)

```csharp
bool CalcNextPos5D(TST5DPoint p, bool Alternate, bool CheckAllVariants, bool IgnoreRailsLimits)
```

#### Parameters

`p` [TST5DPoint](STTypes.TST5DPoint.md)

`Alternate` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`CheckAllVariants` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`IgnoreRailsLimits` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_CalcNextPos6D_STTypes_TST3DMatrix_System_Boolean_System_Boolean_"></a> CalcNextPos6D\(TST3DMatrix, bool, bool\)

```csharp
bool CalcNextPos6D(TST3DMatrix p, bool Alternate, bool CheckAllVariants)
```

#### Parameters

`p` [TST3DMatrix](STTypes.TST3DMatrix.md)

`Alternate` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`CheckAllVariants` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_GeomToNC_STTypes_TST3DMatrix_"></a> GeomToNC\(TST3DMatrix\)

```csharp
TST3DMatrix GeomToNC(TST3DMatrix matrix)
```

#### Parameters

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_GetAbsoluteMatrix"></a> GetAbsoluteMatrix\(\)

```csharp
TST3DMatrix GetAbsoluteMatrix()
```

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_GetAxisDefined_System_Int32_"></a> GetAxisDefined\(int\)

```csharp
bool GetAxisDefined(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_GetAxisInfo_System_Int32_"></a> GetAxisInfo\(int\)

```csharp
TCamApiMachineAxisInfo GetAxisInfo(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TCamApiMachineAxisInfo](CAMAPI.Machine.TCamApiMachineAxisInfo.md)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_GetAxisValue_System_Int32_"></a> GetAxisValue\(int\)

```csharp
double GetAxisValue(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_GetChannelFeed_System_Int32_"></a> GetChannelFeed\(int\)

```csharp
TCamApiChannelFeedState GetChannelFeed(int ChannelIndex)
```

#### Parameters

`ChannelIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TCamApiChannelFeedState](CAMAPI.Machine.TCamApiChannelFeedState.md)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_GetCurrentWorkpieceCSID"></a> GetCurrentWorkpieceCSID\(\)

```csharp
string GetCurrentWorkpieceCSID()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_GetCurrentWorkpieceCSMatrix"></a> GetCurrentWorkpieceCSMatrix\(\)

```csharp
TST3DMatrix GetCurrentWorkpieceCSMatrix()
```

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_GetCurrentWorkpieceCSWorldMatrix"></a> GetCurrentWorkpieceCSWorldMatrix\(\)

```csharp
TST3DMatrix GetCurrentWorkpieceCSWorldMatrix()
```

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_GetFlip_CAMAPI_Machine_TCamApiRobotFlip_"></a> GetFlip\(TCamApiRobotFlip\)

```csharp
bool GetFlip(TCamApiRobotFlip Flip)
```

#### Parameters

`Flip` [TCamApiRobotFlip](CAMAPI.Machine.TCamApiRobotFlip.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_GetRailControlMode_System_Int32_"></a> GetRailControlMode\(int\)

```csharp
TCamApiRailControlMode GetRailControlMode(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TCamApiRailControlMode](CAMAPI.Machine.TCamApiRailControlMode.md)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_GetSpindleSpeed_System_Int32_"></a> GetSpindleSpeed\(int\)

```csharp
TCamApiSpindleSpeedState GetSpindleSpeed(int SpindleIndex)
```

#### Parameters

`SpindleIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TCamApiSpindleSpeedState](CAMAPI.Machine.TCamApiSpindleSpeedState.md)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_GetWorldWorkpieceConnectorMatrix_System_Int32_"></a> GetWorldWorkpieceConnectorMatrix\(int\)

```csharp
TST3DMatrix GetWorldWorkpieceConnectorMatrix(int WorkpieceConnectorIndex)
```

#### Parameters

`WorkpieceConnectorIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_NCToGeom_STTypes_TST3DMatrix_"></a> NCToGeom\(TST3DMatrix\)

```csharp
TST3DMatrix NCToGeom(TST3DMatrix matrix)
```

#### Parameters

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_PutNextPosInLimits"></a> PutNextPosInLimits\(\)

```csharp
bool PutNextPosInLimits()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_SetAxisDefined_System_Int32_System_Boolean_"></a> SetAxisDefined\(int, bool\)

```csharp
void SetAxisDefined(int Index, bool Defined)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Defined` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_SetAxisValue_System_Int32_System_Double_"></a> SetAxisValue\(int, double\)

```csharp
void SetAxisValue(int Index, double Value)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_SetFlip_CAMAPI_Machine_TCamApiRobotFlip_System_Boolean_"></a> SetFlip\(TCamApiRobotFlip, bool\)

```csharp
void SetFlip(TCamApiRobotFlip Flip, bool Value)
```

#### Parameters

`Flip` [TCamApiRobotFlip](CAMAPI.Machine.TCamApiRobotFlip.md)

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_SetNextPos_System_Boolean_"></a> SetNextPos\(bool\)

```csharp
void SetNextPos(bool RotaryOnly)
```

#### Parameters

`RotaryOnly` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Machine_ICamApiMachineEvaluator_SetRailControlMode_System_Int32_CAMAPI_Machine_TCamApiRailControlMode_"></a> SetRailControlMode\(int, TCamApiRailControlMode\)

```csharp
void SetRailControlMode(int Index, TCamApiRailControlMode Mode)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Mode` [TCamApiRailControlMode](CAMAPI.Machine.TCamApiRailControlMode.md)

