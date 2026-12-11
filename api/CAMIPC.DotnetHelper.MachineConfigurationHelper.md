# <a id="CAMIPC_DotnetHelper_MachineConfigurationHelper"></a> Class MachineConfigurationHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcMachineConfiguration](CAMIPC.MachineConfiguration.ICamIpcMachineConfiguration.md), the machine axis state of a
technological operation. Obtained from <code>ICamIpcTechOperation.GetMachineConfiguration</code>.

```csharp
public static class MachineConfigurationHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MachineConfigurationHelper](CAMIPC.DotnetHelper.MachineConfigurationHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_MachineConfigurationHelper_AxisAvailable_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration__System_Int32_"></a> AxisAvailable\(ComWrapper<ICamIpcMachineConfiguration\>, int\)

Get axis is available in machine configuration (not all axes can be available for current machine)

```csharp
public static bool AxisAvailable(this ComWrapper<ICamIpcMachineConfiguration> configCom, int index)
```

#### Parameters

`configCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfiguration](CAMIPC.MachineConfiguration.ICamIpcMachineConfiguration.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationHelper_Robot6thAxisControl_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration__"></a> Robot6thAxisControl\(ComWrapper<ICamIpcMachineConfiguration\>\)

6th axis control settings for robot operations (IsNull if not applicable)

```csharp
public static ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl> Robot6thAxisControl(this ComWrapper<ICamIpcMachineConfiguration> configCom)
```

#### Parameters

`configCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfiguration](CAMIPC.MachineConfiguration.ICamIpcMachineConfiguration.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfigurationRobot6thAxisControl](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobot6thAxisControl.md)\>

### <a id="CAMIPC_DotnetHelper_MachineConfigurationHelper_RobotRailMoveEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration__System_Int32_"></a> RobotRailMoveEnabled\(ComWrapper<ICamIpcMachineConfiguration\>, int\)

Is "Move up" enabled for robot rail axis (index 0..RobotRailsCount-1)

```csharp
public static bool RobotRailMoveEnabled(this ComWrapper<ICamIpcMachineConfiguration> configCom, int index)
```

#### Parameters

`configCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfiguration](CAMIPC.MachineConfiguration.ICamIpcMachineConfiguration.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationHelper_RobotRailsCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration__"></a> RobotRailsCount\(ComWrapper<ICamIpcMachineConfiguration\>\)

Count of robot rail axes (linear external axes, max 3)

```csharp
public static int RobotRailsCount(this ComWrapper<ICamIpcMachineConfiguration> configCom)
```

#### Parameters

`configCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfiguration](CAMIPC.MachineConfiguration.ICamIpcMachineConfiguration.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationHelper_RobotRotaryTable_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration__"></a> RobotRotaryTable\(ComWrapper<ICamIpcMachineConfiguration\>\)

Rotary table vector settings for robot operations, the "Align tool" of the setup tab (IsNull if not applicable)

```csharp
public static ComWrapper<ICamIpcMachineConfigurationRobotRotaryTable> RobotRotaryTable(this ComWrapper<ICamIpcMachineConfiguration> configCom)
```

#### Parameters

`configCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfiguration](CAMIPC.MachineConfiguration.ICamIpcMachineConfiguration.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfigurationRobotRotaryTable](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobotRotaryTable.md)\>

### <a id="CAMIPC_DotnetHelper_MachineConfigurationHelper_RobotTableAxesCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration__"></a> RobotTableAxesCount\(ComWrapper<ICamIpcMachineConfiguration\>\)

Count of robot table axes (rotary external axes, max 2)

```csharp
public static int RobotTableAxesCount(this ComWrapper<ICamIpcMachineConfiguration> configCom)
```

#### Parameters

`configCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfiguration](CAMIPC.MachineConfiguration.ICamIpcMachineConfiguration.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationHelper_RobotTableMoveEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration__System_Int32_"></a> RobotTableMoveEnabled\(ComWrapper<ICamIpcMachineConfiguration\>, int\)

Is "Move up" enabled for robot table axis (index 0..RobotTableAxesCount-1)

```csharp
public static bool RobotTableMoveEnabled(this ComWrapper<ICamIpcMachineConfiguration> configCom, int index)
```

#### Parameters

`configCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfiguration](CAMIPC.MachineConfiguration.ICamIpcMachineConfiguration.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationHelper_SetRobotRailMoveEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration__System_Int32_System_Boolean_"></a> SetRobotRailMoveEnabled\(ComWrapper<ICamIpcMachineConfiguration\>, int, bool\)

Set "Move up" for robot rail axis (index 0..RobotRailsCount-1)

```csharp
public static void SetRobotRailMoveEnabled(this ComWrapper<ICamIpcMachineConfiguration> configCom, int index, bool value)
```

#### Parameters

`configCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfiguration](CAMIPC.MachineConfiguration.ICamIpcMachineConfiguration.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationHelper_SetRobotTableMoveEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration__System_Int32_System_Boolean_"></a> SetRobotTableMoveEnabled\(ComWrapper<ICamIpcMachineConfiguration\>, int, bool\)

Set "Move up" for robot table axis (index 0..RobotTableAxesCount-1)

```csharp
public static void SetRobotTableMoveEnabled(this ComWrapper<ICamIpcMachineConfiguration> configCom, int index, bool value)
```

#### Parameters

`configCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfiguration](CAMIPC.MachineConfiguration.ICamIpcMachineConfiguration.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationHelper_SetToolOrientationFromEvaluator_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfiguration__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__"></a> SetToolOrientationFromEvaluator\(ComWrapper<ICamIpcMachineConfiguration\>, ComWrapper<ICamIpcMachineEvaluator\>\)

Store the pose the evaluator currently holds into the operation, indexing the axes that carry
the tool orientation - the programmatic equivalent of picking a face in "Setup tab / Tool orientation".
Unlike SetAxesValues, which updates axes the operation already indexes, this defines them from scratch,
so it works on an operation created programmatically.
Feed it an evaluator that has been seeded with InitMachineEvaluator and solved with CalcNextPos5D + SetNextPos.

```csharp
public static void SetToolOrientationFromEvaluator(this ComWrapper<ICamIpcMachineConfiguration> configCom, ComWrapper<ICamIpcMachineEvaluator> evalCom)
```

#### Parameters

`configCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfiguration](CAMIPC.MachineConfiguration.ICamIpcMachineConfiguration.md)\>

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

