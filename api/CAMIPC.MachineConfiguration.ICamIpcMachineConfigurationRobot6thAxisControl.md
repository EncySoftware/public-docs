# <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl"></a> Interface ICamIpcMachineConfigurationRobot6thAxisControl

Namespace: [CAMIPC.MachineConfiguration](CAMIPC.MachineConfiguration.md)  
Assembly: CAMIPC.MachineConfiguration.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("61697D9F-E8E7-45C4-9F85-035EF6C8F56E")]
public interface ICamIpcMachineConfigurationRobot6thAxisControl
```

## Properties

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl_Mode"></a> Mode

```csharp
TRobot6thAxisMode Mode { get; }
```

#### Property Value

 [TRobot6thAxisMode](CAMAPI.MachineConfiguration.TRobot6thAxisMode.md)

## Methods

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl_IsLeadDir_System_Boolean__CAMAPI_MachineConfiguration_TRobot6thAxisLeadDirType__"></a> IsLeadDir\(out bool, out TRobot6thAxisLeadDirType\)

```csharp
bool IsLeadDir(out bool Enabled, out TRobot6thAxisLeadDirType DirType)
```

#### Parameters

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`DirType` [TRobot6thAxisLeadDirType](CAMAPI.MachineConfiguration.TRobot6thAxisLeadDirType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl_IsLeadDirCustom_System_Boolean__STTypes_TST3DPoint__STTypes_TST3DPoint__"></a> IsLeadDirCustom\(out bool, out TST3DPoint, out TST3DPoint\)

```csharp
bool IsLeadDirCustom(out bool Enabled, out TST3DPoint FromPoint, out TST3DPoint ToPoint)
```

#### Parameters

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`FromPoint` [TST3DPoint](STTypes.TST3DPoint.md)

`ToPoint` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl_IsPoint_CAMAPI_MachineConfiguration_TRobot6thAxisPointType__"></a> IsPoint\(out TRobot6thAxisPointType\)

```csharp
bool IsPoint(out TRobot6thAxisPointType PointType)
```

#### Parameters

`PointType` [TRobot6thAxisPointType](CAMAPI.MachineConfiguration.TRobot6thAxisPointType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl_IsPointCustom_STTypes_TST3DPoint__"></a> IsPointCustom\(out TST3DPoint\)

```csharp
bool IsPointCustom(out TST3DPoint CustomPoint)
```

#### Parameters

`CustomPoint` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl_IsToolPath_System_Double__CAMAPI_MachineConfiguration_TRobot6thAxisTangentApproxType__System_Double__"></a> IsToolPath\(out double, out TRobot6thAxisTangentApproxType, out double\)

```csharp
bool IsToolPath(out double Angle, out TRobot6thAxisTangentApproxType TangentApproxType, out double TangentApproxValue)
```

#### Parameters

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`TangentApproxType` [TRobot6thAxisTangentApproxType](CAMAPI.MachineConfiguration.TRobot6thAxisTangentApproxType.md)

`TangentApproxValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl_IsVector_CAMAPI_MachineConfiguration_TRobot6thAxisVecType__"></a> IsVector\(out TRobot6thAxisVecType\)

```csharp
bool IsVector(out TRobot6thAxisVecType VecType)
```

#### Parameters

`VecType` [TRobot6thAxisVecType](CAMAPI.MachineConfiguration.TRobot6thAxisVecType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl_IsVectorCustom_STTypes_TST3DPoint__"></a> IsVectorCustom\(out TST3DPoint\)

```csharp
bool IsVectorCustom(out TST3DPoint CustomVec)
```

#### Parameters

`CustomVec` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl_SetLeadDir_System_Boolean_CAMAPI_MachineConfiguration_TRobot6thAxisLeadDirType_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetLeadDir\(bool, TRobot6thAxisLeadDirType, ref TExecuteContext\)

```csharp
void SetLeadDir(bool Enabled, TRobot6thAxisLeadDirType DirType, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`DirType` [TRobot6thAxisLeadDirType](CAMAPI.MachineConfiguration.TRobot6thAxisLeadDirType.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl_SetLeadDirCustom_System_Boolean_STTypes_TST3DPoint_STTypes_TST3DPoint_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetLeadDirCustom\(bool, TST3DPoint, TST3DPoint, ref TExecuteContext\)

```csharp
void SetLeadDirCustom(bool Enabled, TST3DPoint FromPoint, TST3DPoint ToPoint, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`FromPoint` [TST3DPoint](STTypes.TST3DPoint.md)

`ToPoint` [TST3DPoint](STTypes.TST3DPoint.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl_SetModePoint_CAMAPI_MachineConfiguration_TRobot6thAxisPointType_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetModePoint\(TRobot6thAxisPointType, ref TExecuteContext\)

```csharp
void SetModePoint(TRobot6thAxisPointType PointType, ref TExecuteContext ExecuteContext)
```

#### Parameters

`PointType` [TRobot6thAxisPointType](CAMAPI.MachineConfiguration.TRobot6thAxisPointType.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl_SetModePointCustom_STTypes_TST3DPoint_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetModePointCustom\(TST3DPoint, ref TExecuteContext\)

```csharp
void SetModePointCustom(TST3DPoint CustomPoint, ref TExecuteContext ExecuteContext)
```

#### Parameters

`CustomPoint` [TST3DPoint](STTypes.TST3DPoint.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl_SetModeToolPath_System_Double_CAMAPI_MachineConfiguration_TRobot6thAxisTangentApproxType_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetModeToolPath\(double, TRobot6thAxisTangentApproxType, double, ref TExecuteContext\)

```csharp
void SetModeToolPath(double Angle, TRobot6thAxisTangentApproxType TangentApproxType, double TangentApproxValue, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`TangentApproxType` [TRobot6thAxisTangentApproxType](CAMAPI.MachineConfiguration.TRobot6thAxisTangentApproxType.md)

`TangentApproxValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl_SetModeVector_CAMAPI_MachineConfiguration_TRobot6thAxisVecType_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetModeVector\(TRobot6thAxisVecType, ref TExecuteContext\)

```csharp
void SetModeVector(TRobot6thAxisVecType VecType, ref TExecuteContext ExecuteContext)
```

#### Parameters

`VecType` [TRobot6thAxisVecType](CAMAPI.MachineConfiguration.TRobot6thAxisVecType.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl_SetModeVectorCustom_STTypes_TST3DPoint_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetModeVectorCustom\(TST3DPoint, ref TExecuteContext\)

```csharp
void SetModeVectorCustom(TST3DPoint CustomVec, ref TExecuteContext ExecuteContext)
```

#### Parameters

`CustomVec` [TST3DPoint](STTypes.TST3DPoint.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

