# <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration"></a> Interface ICamIpcMachineConfiguration

Namespace: [CAMIPC.MachineConfiguration](CAMIPC.MachineConfiguration.md)  
Assembly: CAMIPC.MachineConfiguration.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("687F5A11-67C1-4F1E-B259-26436FA703F5")]
public interface ICamIpcMachineConfiguration
```

## Properties

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration_AxesCount"></a> AxesCount

```csharp
int AxesCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration_AxisAvailable_System_Int32_"></a> AxisAvailable\[int\]

```csharp
bool AxisAvailable[int Index] { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration_AxisDefined_System_Int32_"></a> AxisDefined\[int\]

```csharp
bool AxisDefined[int Index] { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration_AxisId_System_Int32_"></a> AxisId\[int\]

```csharp
string AxisId[int Index] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration_AxisLimitMax_System_Int32_"></a> AxisLimitMax\[int\]

```csharp
double AxisLimitMax[int Index] { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration_AxisLimitMin_System_Int32_"></a> AxisLimitMin\[int\]

```csharp
double AxisLimitMin[int Index] { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration_AxisLimitsEnabled_System_Int32_"></a> AxisLimitsEnabled\[int\]

```csharp
bool AxisLimitsEnabled[int Index] { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration_AxisValue_System_Int32_"></a> AxisValue\[int\]

```csharp
double AxisValue[int Index] { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration_FlipCaption_System_Int32_"></a> FlipCaption\[int\]

```csharp
string FlipCaption[int Index] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration_FlipEnabled_System_Int32_"></a> FlipEnabled\[int\]

```csharp
bool FlipEnabled[int Index] { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration_FlipId_System_Int32_"></a> FlipId\[int\]

```csharp
string FlipId[int Index] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration_FlipsCount"></a> FlipsCount

```csharp
int FlipsCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration_RobotRailMoveEnabled_System_Int32_"></a> RobotRailMoveEnabled\[int\]

```csharp
bool RobotRailMoveEnabled[int Index] { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration_RobotRailsCount"></a> RobotRailsCount

```csharp
int RobotRailsCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration_RobotTableAxesCount"></a> RobotTableAxesCount

```csharp
int RobotTableAxesCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration_RobotTableMoveEnabled_System_Int32_"></a> RobotTableMoveEnabled\[int\]

```csharp
bool RobotTableMoveEnabled[int Index] { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration_GetAxisIndexOf_System_String_"></a> GetAxisIndexOf\(string\)

```csharp
int GetAxisIndexOf(string AxisId)
```

#### Parameters

`AxisId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration_GetRobot6thAxisControl"></a> GetRobot6thAxisControl\(\)

```csharp
ICamIpcMachineConfigurationRobot6thAxisControl GetRobot6thAxisControl()
```

#### Returns

 [ICamIpcMachineConfigurationRobot6thAxisControl](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobot6thAxisControl.md)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration_GetRobotRotaryTable"></a> GetRobotRotaryTable\(\)

```csharp
ICamIpcMachineConfigurationRobotRotaryTable GetRobotRotaryTable()
```

#### Returns

 [ICamIpcMachineConfigurationRobotRotaryTable](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobotRotaryTable.md)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration_SetAxesValues_CAMIPC_Machine_ICamIpcMachineEvaluator_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetAxesValues\(ICamIpcMachineEvaluator, bool, ref TExecuteContext\)

```csharp
void SetAxesValues(ICamIpcMachineEvaluator MachineEvaluator, bool RotaryAxesOnly, ref TExecuteContext ExecuteContext)
```

#### Parameters

`MachineEvaluator` [ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)

`RotaryAxesOnly` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration_SetToolOrientationFromEvaluator_CAMIPC_Machine_ICamIpcMachineEvaluator_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetToolOrientationFromEvaluator\(ICamIpcMachineEvaluator, ref TExecuteContext\)

```csharp
void SetToolOrientationFromEvaluator(ICamIpcMachineEvaluator MachineEvaluator, ref TExecuteContext ExecuteContext)
```

#### Parameters

`MachineEvaluator` [ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

