# <a id="CAMIPC_DotnetHelper_MachineConfigurationRobotRotaryTableHelper"></a> Class MachineConfigurationRobotRotaryTableHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcMachineConfigurationRobotRotaryTable](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobotRotaryTable.md), the "Align tool" of the setup tab.
Obtained from <code>MachineConfigurationHelper.RobotRotaryTable</code>.

```csharp
public static class MachineConfigurationRobotRotaryTableHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MachineConfigurationRobotRotaryTableHelper](CAMIPC.DotnetHelper.MachineConfigurationRobotRotaryTableHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_MachineConfigurationRobotRotaryTableHelper_IsVec_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobotRotaryTable__CAMAPI_MachineConfiguration_TRobotRotaryTableVecType__CAMAPI_MachineConfiguration_TRobotRotaryTablePositioningMode__"></a> IsVec\(ComWrapper<ICamIpcMachineConfigurationRobotRotaryTable\>, out TRobotRotaryTableVecType, out TRobotRotaryTablePositioningMode\)

Returns true if vector uses a preset (not Custom). Fills vecType and positioningMode.

```csharp
public static bool IsVec(this ComWrapper<ICamIpcMachineConfigurationRobotRotaryTable> com, out TRobotRotaryTableVecType vecType, out TRobotRotaryTablePositioningMode positioningMode)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfigurationRobotRotaryTable](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobotRotaryTable.md)\>

`vecType` [TRobotRotaryTableVecType](CAMAPI.MachineConfiguration.TRobotRotaryTableVecType.md)

`positioningMode` [TRobotRotaryTablePositioningMode](CAMAPI.MachineConfiguration.TRobotRotaryTablePositioningMode.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationRobotRotaryTableHelper_IsVecCustom_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobotRotaryTable__STTypes_TST3DPoint__CAMAPI_MachineConfiguration_TRobotRotaryTablePositioningMode__"></a> IsVecCustom\(ComWrapper<ICamIpcMachineConfigurationRobotRotaryTable\>, out TST3DPoint, out TRobotRotaryTablePositioningMode\)

Returns true if vector uses a custom direction. Fills customVec and positioningMode.

```csharp
public static bool IsVecCustom(this ComWrapper<ICamIpcMachineConfigurationRobotRotaryTable> com, out TST3DPoint customVec, out TRobotRotaryTablePositioningMode positioningMode)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfigurationRobotRotaryTable](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobotRotaryTable.md)\>

`customVec` [TST3DPoint](STTypes.TST3DPoint.md)

`positioningMode` [TRobotRotaryTablePositioningMode](CAMAPI.MachineConfiguration.TRobotRotaryTablePositioningMode.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationRobotRotaryTableHelper_PositioningMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobotRotaryTable__"></a> PositioningMode\(ComWrapper<ICamIpcMachineConfigurationRobotRotaryTable\>\)

Current positioning mode

```csharp
public static TRobotRotaryTablePositioningMode PositioningMode(this ComWrapper<ICamIpcMachineConfigurationRobotRotaryTable> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfigurationRobotRotaryTable](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobotRotaryTable.md)\>

#### Returns

 [TRobotRotaryTablePositioningMode](CAMAPI.MachineConfiguration.TRobotRotaryTablePositioningMode.md)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationRobotRotaryTableHelper_SetPositioningMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobotRotaryTable__CAMAPI_MachineConfiguration_TRobotRotaryTablePositioningMode_"></a> SetPositioningMode\(ComWrapper<ICamIpcMachineConfigurationRobotRotaryTable\>, TRobotRotaryTablePositioningMode\)

Change only the positioning mode, keeping the current vector

```csharp
public static void SetPositioningMode(this ComWrapper<ICamIpcMachineConfigurationRobotRotaryTable> com, TRobotRotaryTablePositioningMode mode)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfigurationRobotRotaryTable](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobotRotaryTable.md)\>

`mode` [TRobotRotaryTablePositioningMode](CAMAPI.MachineConfiguration.TRobotRotaryTablePositioningMode.md)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationRobotRotaryTableHelper_SetVec_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobotRotaryTable__CAMAPI_MachineConfiguration_TRobotRotaryTableVecType_CAMAPI_MachineConfiguration_TRobotRotaryTablePositioningMode_"></a> SetVec\(ComWrapper<ICamIpcMachineConfigurationRobotRotaryTable\>, TRobotRotaryTableVecType, TRobotRotaryTablePositioningMode\)

Set vector with a preset direction

```csharp
public static void SetVec(this ComWrapper<ICamIpcMachineConfigurationRobotRotaryTable> com, TRobotRotaryTableVecType vecType, TRobotRotaryTablePositioningMode positioningMode)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfigurationRobotRotaryTable](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobotRotaryTable.md)\>

`vecType` [TRobotRotaryTableVecType](CAMAPI.MachineConfiguration.TRobotRotaryTableVecType.md)

`positioningMode` [TRobotRotaryTablePositioningMode](CAMAPI.MachineConfiguration.TRobotRotaryTablePositioningMode.md)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationRobotRotaryTableHelper_SetVecCustom_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobotRotaryTable__STTypes_TST3DPoint_CAMAPI_MachineConfiguration_TRobotRotaryTablePositioningMode_"></a> SetVecCustom\(ComWrapper<ICamIpcMachineConfigurationRobotRotaryTable\>, TST3DPoint, TRobotRotaryTablePositioningMode\)

Set vector with a custom direction

```csharp
public static void SetVecCustom(this ComWrapper<ICamIpcMachineConfigurationRobotRotaryTable> com, TST3DPoint customVec, TRobotRotaryTablePositioningMode positioningMode)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfigurationRobotRotaryTable](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobotRotaryTable.md)\>

`customVec` [TST3DPoint](STTypes.TST3DPoint.md)

`positioningMode` [TRobotRotaryTablePositioningMode](CAMAPI.MachineConfiguration.TRobotRotaryTablePositioningMode.md)

