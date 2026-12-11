# <a id="CAMAPI_DotnetHelper_MachineConfigurationRobotRotaryTableHelper"></a> Class MachineConfigurationRobotRotaryTableHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMachineConfigurationRobotRotaryTable](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobotRotaryTable.md)

```csharp
public static class MachineConfigurationRobotRotaryTableHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MachineConfigurationRobotRotaryTableHelper](CAMAPI.DotnetHelper.MachineConfigurationRobotRotaryTableHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MachineConfigurationRobotRotaryTableHelper_IsVec_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobotRotaryTable__CAMAPI_MachineConfiguration_TRobotRotaryTableVecType__CAMAPI_MachineConfiguration_TRobotRotaryTablePositioningMode__"></a> IsVec\(ComWrapper<ICamApiMachineConfigurationRobotRotaryTable\>, out TRobotRotaryTableVecType, out TRobotRotaryTablePositioningMode\)

Returns true if vector uses a preset (not Custom). Fills vecType and positioningMode.

```csharp
public static bool IsVec(this ComWrapper<ICamApiMachineConfigurationRobotRotaryTable> com, out TRobotRotaryTableVecType vecType, out TRobotRotaryTablePositioningMode positioningMode)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfigurationRobotRotaryTable](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobotRotaryTable.md)\>

`vecType` [TRobotRotaryTableVecType](CAMAPI.MachineConfiguration.TRobotRotaryTableVecType.md)

`positioningMode` [TRobotRotaryTablePositioningMode](CAMAPI.MachineConfiguration.TRobotRotaryTablePositioningMode.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationRobotRotaryTableHelper_IsVecCustom_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobotRotaryTable__STTypes_TST3DPoint__CAMAPI_MachineConfiguration_TRobotRotaryTablePositioningMode__"></a> IsVecCustom\(ComWrapper<ICamApiMachineConfigurationRobotRotaryTable\>, out TST3DPoint, out TRobotRotaryTablePositioningMode\)

Returns true if vector uses a custom direction. Fills customVec and positioningMode.

```csharp
public static bool IsVecCustom(this ComWrapper<ICamApiMachineConfigurationRobotRotaryTable> com, out TST3DPoint customVec, out TRobotRotaryTablePositioningMode positioningMode)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfigurationRobotRotaryTable](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobotRotaryTable.md)\>

`customVec` [TST3DPoint](STTypes.TST3DPoint.md)

`positioningMode` [TRobotRotaryTablePositioningMode](CAMAPI.MachineConfiguration.TRobotRotaryTablePositioningMode.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationRobotRotaryTableHelper_PositioningMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobotRotaryTable__"></a> PositioningMode\(ComWrapper<ICamApiMachineConfigurationRobotRotaryTable\>\)

Current positioning mode

```csharp
public static TRobotRotaryTablePositioningMode PositioningMode(this ComWrapper<ICamApiMachineConfigurationRobotRotaryTable> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfigurationRobotRotaryTable](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobotRotaryTable.md)\>

#### Returns

 [TRobotRotaryTablePositioningMode](CAMAPI.MachineConfiguration.TRobotRotaryTablePositioningMode.md)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationRobotRotaryTableHelper_SetPositioningMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobotRotaryTable__CAMAPI_MachineConfiguration_TRobotRotaryTablePositioningMode_"></a> SetPositioningMode\(ComWrapper<ICamApiMachineConfigurationRobotRotaryTable\>, TRobotRotaryTablePositioningMode\)

Change only the positioning mode, keeping the current vector

```csharp
public static void SetPositioningMode(this ComWrapper<ICamApiMachineConfigurationRobotRotaryTable> com, TRobotRotaryTablePositioningMode mode)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfigurationRobotRotaryTable](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobotRotaryTable.md)\>

`mode` [TRobotRotaryTablePositioningMode](CAMAPI.MachineConfiguration.TRobotRotaryTablePositioningMode.md)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationRobotRotaryTableHelper_SetVec_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobotRotaryTable__CAMAPI_MachineConfiguration_TRobotRotaryTableVecType_CAMAPI_MachineConfiguration_TRobotRotaryTablePositioningMode_"></a> SetVec\(ComWrapper<ICamApiMachineConfigurationRobotRotaryTable\>, TRobotRotaryTableVecType, TRobotRotaryTablePositioningMode\)

Set vector with a preset direction

```csharp
public static void SetVec(this ComWrapper<ICamApiMachineConfigurationRobotRotaryTable> com, TRobotRotaryTableVecType vecType, TRobotRotaryTablePositioningMode positioningMode)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfigurationRobotRotaryTable](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobotRotaryTable.md)\>

`vecType` [TRobotRotaryTableVecType](CAMAPI.MachineConfiguration.TRobotRotaryTableVecType.md)

`positioningMode` [TRobotRotaryTablePositioningMode](CAMAPI.MachineConfiguration.TRobotRotaryTablePositioningMode.md)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationRobotRotaryTableHelper_SetVecCustom_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobotRotaryTable__STTypes_TST3DPoint_CAMAPI_MachineConfiguration_TRobotRotaryTablePositioningMode_"></a> SetVecCustom\(ComWrapper<ICamApiMachineConfigurationRobotRotaryTable\>, TST3DPoint, TRobotRotaryTablePositioningMode\)

Set vector with a custom direction

```csharp
public static void SetVecCustom(this ComWrapper<ICamApiMachineConfigurationRobotRotaryTable> com, TST3DPoint customVec, TRobotRotaryTablePositioningMode positioningMode)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfigurationRobotRotaryTable](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobotRotaryTable.md)\>

`customVec` [TST3DPoint](STTypes.TST3DPoint.md)

`positioningMode` [TRobotRotaryTablePositioningMode](CAMAPI.MachineConfiguration.TRobotRotaryTablePositioningMode.md)

