# <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper"></a> Class MachineConfigurationHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)

```csharp
public static class MachineConfigurationHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MachineConfigurationHelper](CAMAPI.DotnetHelper.MachineConfigurationHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_AxesCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__"></a> AxesCount\(ComWrapper<ICamApiMachineConfiguration\>\)

Count of axes in machine configuration

```csharp
public static int AxesCount(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

Machine configuration

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_AxisAvailable_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__System_Int32_"></a> AxisAvailable\(ComWrapper<ICamApiMachineConfiguration\>, int\)

Get whether axis is available in machine configuration

```csharp
public static bool AxisAvailable(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom, int index)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

Machine configuration

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Axis index

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_AxisDefined_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__System_Int32_"></a> AxisDefined\(ComWrapper<ICamApiMachineConfiguration\>, int\)

Get whether axis value is defined in machine configuration

```csharp
public static bool AxisDefined(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom, int index)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

Machine configuration

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Axis index

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_AxisId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__System_Int32_"></a> AxisId\(ComWrapper<ICamApiMachineConfiguration\>, int\)

Get axis ID by index (0..AxesCount-1)

```csharp
public static string AxisId(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom, int index)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

Machine configuration

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Axis index

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_AxisLimitMax_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__System_Int32_"></a> AxisLimitMax\(ComWrapper<ICamApiMachineConfiguration\>, int\)

Get per-operation axis upper limit

```csharp
public static double AxisLimitMax(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom, int index)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_AxisLimitMin_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__System_Int32_"></a> AxisLimitMin\(ComWrapper<ICamApiMachineConfiguration\>, int\)

Get per-operation axis lower limit

```csharp
public static double AxisLimitMin(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom, int index)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_AxisLimitsEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__System_Int32_"></a> AxisLimitsEnabled\(ComWrapper<ICamApiMachineConfiguration\>, int\)

Get whether per-operation axis limits are active (true) or inherited (false)

```csharp
public static bool AxisLimitsEnabled(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom, int index)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_AxisValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__System_Int32_"></a> AxisValue\(ComWrapper<ICamApiMachineConfiguration\>, int\)

Get axis value in machine configuration

```csharp
public static double AxisValue(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom, int index)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

Machine configuration

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Axis index

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_FlipCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__System_Int32_"></a> FlipCaption\(ComWrapper<ICamApiMachineConfiguration\>, int\)

Get flip caption (depends on localization) by index (0..FlipsCount-1)

```csharp
public static string FlipCaption(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom, int index)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

Machine configuration

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Flip index

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_FlipEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__System_Int32_"></a> FlipEnabled\(ComWrapper<ICamApiMachineConfiguration\>, int\)

Get whether flip is enabled in machine configuration

```csharp
public static bool FlipEnabled(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom, int index)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

Machine configuration

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Flip index

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_FlipId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__System_Int32_"></a> FlipId\(ComWrapper<ICamApiMachineConfiguration\>, int\)

Get flip ID by index (0..FlipsCount-1)

```csharp
public static string FlipId(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom, int index)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

Machine configuration

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Flip index

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_FlipsCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__"></a> FlipsCount\(ComWrapper<ICamApiMachineConfiguration\>\)

Count of flips in machine configuration

```csharp
public static int FlipsCount(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

Machine configuration

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_GetAxisIndexOf_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__System_String_"></a> GetAxisIndexOf\(ComWrapper<ICamApiMachineConfiguration\>, string\)

Get index of axis by its ID (or -1 if axis with such ID is not in configuration)

```csharp
public static int GetAxisIndexOf(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom, string axisId)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

Machine configuration

`axisId` [string](https://learn.microsoft.com/dotnet/api/system.string)

Axis ID

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_GetFlipIndexOf_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__System_String_"></a> GetFlipIndexOf\(ComWrapper<ICamApiMachineConfiguration\>, string\)

Get index of flip by its ID (or -1 if flip with such ID is not in configuration)

```csharp
public static int GetFlipIndexOf(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom, string flipId)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

Machine configuration

`flipId` [string](https://learn.microsoft.com/dotnet/api/system.string)

Flip ID

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_Robot6thAxisControl_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__"></a> Robot6thAxisControl\(ComWrapper<ICamApiMachineConfiguration\>\)

6th axis control settings for robot operations (IsNull if not applicable)

```csharp
public static ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl> Robot6thAxisControl(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfigurationRobot6thAxisControl](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobot6thAxisControl.md)\>

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_RobotRailMoveEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__System_Int32_"></a> RobotRailMoveEnabled\(ComWrapper<ICamApiMachineConfiguration\>, int\)

Get whether "Move up" is enabled for robot rail axis (index 0..RobotRailsCount-1)

```csharp
public static bool RobotRailMoveEnabled(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom, int index)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

Machine configuration

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Rail axis index

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_RobotRailsCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__"></a> RobotRailsCount\(ComWrapper<ICamApiMachineConfiguration\>\)

Count of robot rail axes (linear external axes, max 3)

```csharp
public static int RobotRailsCount(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

Machine configuration

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_RobotRotaryTable_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__"></a> RobotRotaryTable\(ComWrapper<ICamApiMachineConfiguration\>\)

Rotary table vector settings for robot operations (IsNull if not applicable)

```csharp
public static ComWrapper<ICamApiMachineConfigurationRobotRotaryTable> RobotRotaryTable(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfigurationRobotRotaryTable](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobotRotaryTable.md)\>

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_RobotTableAxesCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__"></a> RobotTableAxesCount\(ComWrapper<ICamApiMachineConfiguration\>\)

Count of robot table axes (rotary external axes, max 2)

```csharp
public static int RobotTableAxesCount(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

Machine configuration

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_RobotTableMoveEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__System_Int32_"></a> RobotTableMoveEnabled\(ComWrapper<ICamApiMachineConfiguration\>, int\)

Get whether "Move up" is enabled for robot table axis (index 0..RobotTableAxesCount-1)

```csharp
public static bool RobotTableMoveEnabled(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom, int index)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

Machine configuration

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Table axis index

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_SetAxesValues_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__System_Boolean_"></a> SetAxesValues\(ComWrapper<ICamApiMachineConfiguration\>, ComWrapper<ICamApiMachineEvaluator\>, bool\)

Set all axes values according to current position of machine evaluator

```csharp
public static void SetAxesValues(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom, ComWrapper<ICamApiMachineEvaluator> machineEvaluator, bool rotaryAxesOnly)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

Machine configuration

`machineEvaluator` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

Machine evaluator

`rotaryAxesOnly` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

True if only rotary axes should be set

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_SetAxisDefined_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__System_Int32_System_Boolean_"></a> SetAxisDefined\(ComWrapper<ICamApiMachineConfiguration\>, int, bool\)

Set whether axis value is defined in machine configuration

```csharp
public static void SetAxisDefined(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom, int index, bool value)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

Machine configuration

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Axis index

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

True to mark axis as defined

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_SetAxisLimitMax_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__System_Int32_System_Double_"></a> SetAxisLimitMax\(ComWrapper<ICamApiMachineConfiguration\>, int, double\)

Set per-operation axis upper limit

```csharp
public static void SetAxisLimitMax(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom, int index, double value)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_SetAxisLimitMin_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__System_Int32_System_Double_"></a> SetAxisLimitMin\(ComWrapper<ICamApiMachineConfiguration\>, int, double\)

Set per-operation axis lower limit

```csharp
public static void SetAxisLimitMin(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom, int index, double value)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_SetAxisLimitsEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__System_Int32_System_Boolean_"></a> SetAxisLimitsEnabled\(ComWrapper<ICamApiMachineConfiguration\>, int, bool\)

Set whether per-operation axis limits are active (true) or inherited (false)

```csharp
public static void SetAxisLimitsEnabled(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom, int index, bool value)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_SetAxisValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__System_Int32_System_Double_"></a> SetAxisValue\(ComWrapper<ICamApiMachineConfiguration\>, int, double\)

Set axis value in machine configuration

```csharp
public static void SetAxisValue(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom, int index, double value)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

Machine configuration

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Axis index

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

Axis value

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_SetFlipEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__System_Int32_System_Boolean_"></a> SetFlipEnabled\(ComWrapper<ICamApiMachineConfiguration\>, int, bool\)

Set whether flip is enabled in machine configuration

```csharp
public static void SetFlipEnabled(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom, int index, bool value)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

Machine configuration

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Flip index

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

True to enable flip

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_SetRobotRailMoveEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__System_Int32_System_Boolean_"></a> SetRobotRailMoveEnabled\(ComWrapper<ICamApiMachineConfiguration\>, int, bool\)

Set whether "Move up" is enabled for robot rail axis (index 0..RobotRailsCount-1)

```csharp
public static void SetRobotRailMoveEnabled(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom, int index, bool value)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

Machine configuration

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Rail axis index

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

True to enable move-up

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_SetRobotTableMoveEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__System_Int32_System_Boolean_"></a> SetRobotTableMoveEnabled\(ComWrapper<ICamApiMachineConfiguration\>, int, bool\)

Set whether "Move up" is enabled for robot table axis (index 0..RobotTableAxesCount-1)

```csharp
public static void SetRobotTableMoveEnabled(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom, int index, bool value)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

Machine configuration

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Table axis index

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

True to enable move-up

### <a id="CAMAPI_DotnetHelper_MachineConfigurationHelper_SetToolOrientationFromEvaluator_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfiguration__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__"></a> SetToolOrientationFromEvaluator\(ComWrapper<ICamApiMachineConfiguration\>, ComWrapper<ICamApiMachineEvaluator\>\)

Store the pose the evaluator currently holds into the operation, indexing the axes that carry
the tool orientation. Works on an operation created programmatically, where SetAxesValues has
no axes to update yet.

```csharp
public static void SetToolOrientationFromEvaluator(this ComWrapper<ICamApiMachineConfiguration> machineConfigurationCom, ComWrapper<ICamApiMachineEvaluator> machineEvaluator)
```

#### Parameters

`machineConfigurationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

Machine configuration

`machineEvaluator` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

Machine evaluator seeded with InitMachineEvaluator and solved with CalcNextPos5D + SetNextPos

