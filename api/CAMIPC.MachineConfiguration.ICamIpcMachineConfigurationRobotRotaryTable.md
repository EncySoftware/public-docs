# <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobotRotaryTable"></a> Interface ICamIpcMachineConfigurationRobotRotaryTable

Namespace: [CAMIPC.MachineConfiguration](CAMIPC.MachineConfiguration.md)  
Assembly: CAMIPC.MachineConfiguration.dll  

```csharp
[Guid("C7A169A3-3AC1-4E6E-BB8A-E007212FB0D5")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMachineConfigurationRobotRotaryTable
```

## Properties

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobotRotaryTable_PositioningMode"></a> PositioningMode

```csharp
TRobotRotaryTablePositioningMode PositioningMode { get; }
```

#### Property Value

 [TRobotRotaryTablePositioningMode](CAMAPI.MachineConfiguration.TRobotRotaryTablePositioningMode.md)

## Methods

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobotRotaryTable_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobotRotaryTable_IsVec_CAMAPI_MachineConfiguration_TRobotRotaryTableVecType__CAMAPI_MachineConfiguration_TRobotRotaryTablePositioningMode__"></a> IsVec\(out TRobotRotaryTableVecType, out TRobotRotaryTablePositioningMode\)

```csharp
bool IsVec(out TRobotRotaryTableVecType VecType, out TRobotRotaryTablePositioningMode PositioningMode)
```

#### Parameters

`VecType` [TRobotRotaryTableVecType](CAMAPI.MachineConfiguration.TRobotRotaryTableVecType.md)

`PositioningMode` [TRobotRotaryTablePositioningMode](CAMAPI.MachineConfiguration.TRobotRotaryTablePositioningMode.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobotRotaryTable_IsVecCustom_STTypes_TST3DPoint__CAMAPI_MachineConfiguration_TRobotRotaryTablePositioningMode__"></a> IsVecCustom\(out TST3DPoint, out TRobotRotaryTablePositioningMode\)

```csharp
bool IsVecCustom(out TST3DPoint CustomVec, out TRobotRotaryTablePositioningMode PositioningMode)
```

#### Parameters

`CustomVec` [TST3DPoint](STTypes.TST3DPoint.md)

`PositioningMode` [TRobotRotaryTablePositioningMode](CAMAPI.MachineConfiguration.TRobotRotaryTablePositioningMode.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobotRotaryTable_SetPositioningMode_CAMAPI_MachineConfiguration_TRobotRotaryTablePositioningMode_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetPositioningMode\(TRobotRotaryTablePositioningMode, ref TExecuteContext\)

```csharp
void SetPositioningMode(TRobotRotaryTablePositioningMode Mode, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Mode` [TRobotRotaryTablePositioningMode](CAMAPI.MachineConfiguration.TRobotRotaryTablePositioningMode.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobotRotaryTable_SetVec_CAMAPI_MachineConfiguration_TRobotRotaryTableVecType_CAMAPI_MachineConfiguration_TRobotRotaryTablePositioningMode_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetVec\(TRobotRotaryTableVecType, TRobotRotaryTablePositioningMode, ref TExecuteContext\)

```csharp
void SetVec(TRobotRotaryTableVecType VecType, TRobotRotaryTablePositioningMode PositioningMode, ref TExecuteContext ExecuteContext)
```

#### Parameters

`VecType` [TRobotRotaryTableVecType](CAMAPI.MachineConfiguration.TRobotRotaryTableVecType.md)

`PositioningMode` [TRobotRotaryTablePositioningMode](CAMAPI.MachineConfiguration.TRobotRotaryTablePositioningMode.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobotRotaryTable_SetVecCustom_STTypes_TST3DPoint_CAMAPI_MachineConfiguration_TRobotRotaryTablePositioningMode_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetVecCustom\(TST3DPoint, TRobotRotaryTablePositioningMode, ref TExecuteContext\)

```csharp
void SetVecCustom(TST3DPoint CustomVec, TRobotRotaryTablePositioningMode PositioningMode, ref TExecuteContext ExecuteContext)
```

#### Parameters

`CustomVec` [TST3DPoint](STTypes.TST3DPoint.md)

`PositioningMode` [TRobotRotaryTablePositioningMode](CAMAPI.MachineConfiguration.TRobotRotaryTablePositioningMode.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

