# <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobotRotaryTable"></a> Interface ICamApiMachineConfigurationRobotRotaryTable

Namespace: [CAMAPI.MachineConfiguration](CAMAPI.MachineConfiguration.md)  
Assembly: CAMAPI.MachineConfiguration.dll  

```csharp
[Guid("E529A299-1EC6-41DC-8122-EE5A764CD715")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiMachineConfigurationRobotRotaryTable
```

## Properties

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobotRotaryTable_PositioningMode"></a> PositioningMode

```csharp
TRobotRotaryTablePositioningMode PositioningMode { get; }
```

#### Property Value

 [TRobotRotaryTablePositioningMode](CAMAPI.MachineConfiguration.TRobotRotaryTablePositioningMode.md)

## Methods

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobotRotaryTable_IsVec_CAMAPI_MachineConfiguration_TRobotRotaryTableVecType__CAMAPI_MachineConfiguration_TRobotRotaryTablePositioningMode__"></a> IsVec\(out TRobotRotaryTableVecType, out TRobotRotaryTablePositioningMode\)

```csharp
bool IsVec(out TRobotRotaryTableVecType VecType, out TRobotRotaryTablePositioningMode PositioningMode)
```

#### Parameters

`VecType` [TRobotRotaryTableVecType](CAMAPI.MachineConfiguration.TRobotRotaryTableVecType.md)

`PositioningMode` [TRobotRotaryTablePositioningMode](CAMAPI.MachineConfiguration.TRobotRotaryTablePositioningMode.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobotRotaryTable_IsVecCustom_STTypes_TST3DPoint__CAMAPI_MachineConfiguration_TRobotRotaryTablePositioningMode__"></a> IsVecCustom\(out TST3DPoint, out TRobotRotaryTablePositioningMode\)

```csharp
bool IsVecCustom(out TST3DPoint CustomVec, out TRobotRotaryTablePositioningMode PositioningMode)
```

#### Parameters

`CustomVec` [TST3DPoint](STTypes.TST3DPoint.md)

`PositioningMode` [TRobotRotaryTablePositioningMode](CAMAPI.MachineConfiguration.TRobotRotaryTablePositioningMode.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobotRotaryTable_SetPositioningMode_CAMAPI_MachineConfiguration_TRobotRotaryTablePositioningMode_CAMAPI_ResultStatus_TResultStatus__"></a> SetPositioningMode\(TRobotRotaryTablePositioningMode, out TResultStatus\)

```csharp
void SetPositioningMode(TRobotRotaryTablePositioningMode Mode, out TResultStatus ResultStatus)
```

#### Parameters

`Mode` [TRobotRotaryTablePositioningMode](CAMAPI.MachineConfiguration.TRobotRotaryTablePositioningMode.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobotRotaryTable_SetVec_CAMAPI_MachineConfiguration_TRobotRotaryTableVecType_CAMAPI_MachineConfiguration_TRobotRotaryTablePositioningMode_CAMAPI_ResultStatus_TResultStatus__"></a> SetVec\(TRobotRotaryTableVecType, TRobotRotaryTablePositioningMode, out TResultStatus\)

```csharp
void SetVec(TRobotRotaryTableVecType VecType, TRobotRotaryTablePositioningMode PositioningMode, out TResultStatus ResultStatus)
```

#### Parameters

`VecType` [TRobotRotaryTableVecType](CAMAPI.MachineConfiguration.TRobotRotaryTableVecType.md)

`PositioningMode` [TRobotRotaryTablePositioningMode](CAMAPI.MachineConfiguration.TRobotRotaryTablePositioningMode.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobotRotaryTable_SetVecCustom_STTypes_TST3DPoint_CAMAPI_MachineConfiguration_TRobotRotaryTablePositioningMode_CAMAPI_ResultStatus_TResultStatus__"></a> SetVecCustom\(TST3DPoint, TRobotRotaryTablePositioningMode, out TResultStatus\)

```csharp
void SetVecCustom(TST3DPoint CustomVec, TRobotRotaryTablePositioningMode PositioningMode, out TResultStatus ResultStatus)
```

#### Parameters

`CustomVec` [TST3DPoint](STTypes.TST3DPoint.md)

`PositioningMode` [TRobotRotaryTablePositioningMode](CAMAPI.MachineConfiguration.TRobotRotaryTablePositioningMode.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

