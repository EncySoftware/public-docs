# <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfiguration"></a> Interface ICamApiMachineConfiguration

Namespace: [CAMAPI.MachineConfiguration](CAMAPI.MachineConfiguration.md)  
Assembly: CAMAPI.MachineConfiguration.dll  

```csharp
[Guid("FEEF5150-E500-4C54-9399-732FF1CAF3ED")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiMachineConfiguration
```

## Properties

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfiguration_AxesCount"></a> AxesCount

```csharp
int AxesCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfiguration_AxisAvailable_System_Int32_"></a> AxisAvailable\[int\]

```csharp
bool AxisAvailable[int Index] { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfiguration_AxisDefined_System_Int32_"></a> AxisDefined\[int\]

```csharp
bool AxisDefined[int Index] { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfiguration_AxisId_System_Int32_"></a> AxisId\[int\]

```csharp
string AxisId[int Index] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfiguration_AxisLimitMax_System_Int32_"></a> AxisLimitMax\[int\]

```csharp
double AxisLimitMax[int Index] { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfiguration_AxisLimitMin_System_Int32_"></a> AxisLimitMin\[int\]

```csharp
double AxisLimitMin[int Index] { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfiguration_AxisLimitsEnabled_System_Int32_"></a> AxisLimitsEnabled\[int\]

```csharp
bool AxisLimitsEnabled[int Index] { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfiguration_AxisValue_System_Int32_"></a> AxisValue\[int\]

```csharp
double AxisValue[int Index] { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfiguration_FlipCaption_System_Int32_"></a> FlipCaption\[int\]

```csharp
string FlipCaption[int Index] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfiguration_FlipEnabled_System_Int32_"></a> FlipEnabled\[int\]

```csharp
bool FlipEnabled[int Index] { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfiguration_FlipId_System_Int32_"></a> FlipId\[int\]

```csharp
string FlipId[int Index] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfiguration_FlipsCount"></a> FlipsCount

```csharp
int FlipsCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfiguration_RobotRailMoveEnabled_System_Int32_"></a> RobotRailMoveEnabled\[int\]

```csharp
bool RobotRailMoveEnabled[int Index] { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfiguration_RobotRailsCount"></a> RobotRailsCount

```csharp
int RobotRailsCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfiguration_RobotTableAxesCount"></a> RobotTableAxesCount

```csharp
int RobotTableAxesCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfiguration_RobotTableMoveEnabled_System_Int32_"></a> RobotTableMoveEnabled\[int\]

```csharp
bool RobotTableMoveEnabled[int Index] { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfiguration_GetAxisIndexOf_System_String_"></a> GetAxisIndexOf\(string\)

```csharp
int GetAxisIndexOf(string AxisId)
```

#### Parameters

`AxisId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfiguration_GetRobot6thAxisControl"></a> GetRobot6thAxisControl\(\)

```csharp
ICamApiMachineConfigurationRobot6thAxisControl GetRobot6thAxisControl()
```

#### Returns

 [ICamApiMachineConfigurationRobot6thAxisControl](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobot6thAxisControl.md)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfiguration_GetRobotRotaryTable"></a> GetRobotRotaryTable\(\)

```csharp
ICamApiMachineConfigurationRobotRotaryTable GetRobotRotaryTable()
```

#### Returns

 [ICamApiMachineConfigurationRobotRotaryTable](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobotRotaryTable.md)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfiguration_SetAxesValues_CAMAPI_Machine_ICamApiMachineEvaluator_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> SetAxesValues\(ICamApiMachineEvaluator, bool, out TResultStatus\)

```csharp
void SetAxesValues(ICamApiMachineEvaluator MachineEvaluator, bool RotaryAxesOnly, out TResultStatus ResultStatus)
```

#### Parameters

`MachineEvaluator` [ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)

`RotaryAxesOnly` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfiguration_SetToolOrientationFromEvaluator_CAMAPI_Machine_ICamApiMachineEvaluator_CAMAPI_ResultStatus_TResultStatus__"></a> SetToolOrientationFromEvaluator\(ICamApiMachineEvaluator, out TResultStatus\)

```csharp
void SetToolOrientationFromEvaluator(ICamApiMachineEvaluator MachineEvaluator, out TResultStatus ResultStatus)
```

#### Parameters

`MachineEvaluator` [ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

