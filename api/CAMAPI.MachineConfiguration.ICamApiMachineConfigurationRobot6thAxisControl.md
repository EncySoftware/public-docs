# <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl"></a> Interface ICamApiMachineConfigurationRobot6thAxisControl

Namespace: [CAMAPI.MachineConfiguration](CAMAPI.MachineConfiguration.md)  
Assembly: CAMAPI.MachineConfiguration.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("C3B02298-1A9F-48F2-ACD1-05A643775533")]
public interface ICamApiMachineConfigurationRobot6thAxisControl
```

## Properties

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl_Mode"></a> Mode

```csharp
TRobot6thAxisMode Mode { get; }
```

#### Property Value

 [TRobot6thAxisMode](CAMAPI.MachineConfiguration.TRobot6thAxisMode.md)

## Methods

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl_IsLeadDir_System_Boolean__CAMAPI_MachineConfiguration_TRobot6thAxisLeadDirType__"></a> IsLeadDir\(out bool, out TRobot6thAxisLeadDirType\)

```csharp
bool IsLeadDir(out bool Enabled, out TRobot6thAxisLeadDirType DirType)
```

#### Parameters

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`DirType` [TRobot6thAxisLeadDirType](CAMAPI.MachineConfiguration.TRobot6thAxisLeadDirType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl_IsLeadDirCustom_System_Boolean__STTypes_TST3DPoint__STTypes_TST3DPoint__"></a> IsLeadDirCustom\(out bool, out TST3DPoint, out TST3DPoint\)

```csharp
bool IsLeadDirCustom(out bool Enabled, out TST3DPoint FromPoint, out TST3DPoint ToPoint)
```

#### Parameters

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`FromPoint` [TST3DPoint](STTypes.TST3DPoint.md)

`ToPoint` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl_IsPoint_CAMAPI_MachineConfiguration_TRobot6thAxisPointType__"></a> IsPoint\(out TRobot6thAxisPointType\)

```csharp
bool IsPoint(out TRobot6thAxisPointType PointType)
```

#### Parameters

`PointType` [TRobot6thAxisPointType](CAMAPI.MachineConfiguration.TRobot6thAxisPointType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl_IsPointCustom_STTypes_TST3DPoint__"></a> IsPointCustom\(out TST3DPoint\)

```csharp
bool IsPointCustom(out TST3DPoint CustomPoint)
```

#### Parameters

`CustomPoint` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl_IsToolPath_System_Double__CAMAPI_MachineConfiguration_TRobot6thAxisTangentApproxType__System_Double__"></a> IsToolPath\(out double, out TRobot6thAxisTangentApproxType, out double\)

```csharp
bool IsToolPath(out double Angle, out TRobot6thAxisTangentApproxType TangentApproxType, out double TangentApproxValue)
```

#### Parameters

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`TangentApproxType` [TRobot6thAxisTangentApproxType](CAMAPI.MachineConfiguration.TRobot6thAxisTangentApproxType.md)

`TangentApproxValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl_IsVector_CAMAPI_MachineConfiguration_TRobot6thAxisVecType__"></a> IsVector\(out TRobot6thAxisVecType\)

```csharp
bool IsVector(out TRobot6thAxisVecType VecType)
```

#### Parameters

`VecType` [TRobot6thAxisVecType](CAMAPI.MachineConfiguration.TRobot6thAxisVecType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl_IsVectorCustom_STTypes_TST3DPoint__"></a> IsVectorCustom\(out TST3DPoint\)

```csharp
bool IsVectorCustom(out TST3DPoint CustomVec)
```

#### Parameters

`CustomVec` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl_SetLeadDir_System_Boolean_CAMAPI_MachineConfiguration_TRobot6thAxisLeadDirType_CAMAPI_ResultStatus_TResultStatus__"></a> SetLeadDir\(bool, TRobot6thAxisLeadDirType, out TResultStatus\)

```csharp
void SetLeadDir(bool Enabled, TRobot6thAxisLeadDirType DirType, out TResultStatus ResultStatus)
```

#### Parameters

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`DirType` [TRobot6thAxisLeadDirType](CAMAPI.MachineConfiguration.TRobot6thAxisLeadDirType.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl_SetLeadDirCustom_System_Boolean_STTypes_TST3DPoint_STTypes_TST3DPoint_CAMAPI_ResultStatus_TResultStatus__"></a> SetLeadDirCustom\(bool, TST3DPoint, TST3DPoint, out TResultStatus\)

```csharp
void SetLeadDirCustom(bool Enabled, TST3DPoint FromPoint, TST3DPoint ToPoint, out TResultStatus ResultStatus)
```

#### Parameters

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`FromPoint` [TST3DPoint](STTypes.TST3DPoint.md)

`ToPoint` [TST3DPoint](STTypes.TST3DPoint.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl_SetModePoint_CAMAPI_MachineConfiguration_TRobot6thAxisPointType_CAMAPI_ResultStatus_TResultStatus__"></a> SetModePoint\(TRobot6thAxisPointType, out TResultStatus\)

```csharp
void SetModePoint(TRobot6thAxisPointType PointType, out TResultStatus ResultStatus)
```

#### Parameters

`PointType` [TRobot6thAxisPointType](CAMAPI.MachineConfiguration.TRobot6thAxisPointType.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl_SetModePointCustom_STTypes_TST3DPoint_CAMAPI_ResultStatus_TResultStatus__"></a> SetModePointCustom\(TST3DPoint, out TResultStatus\)

```csharp
void SetModePointCustom(TST3DPoint CustomPoint, out TResultStatus ResultStatus)
```

#### Parameters

`CustomPoint` [TST3DPoint](STTypes.TST3DPoint.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl_SetModeToolPath_System_Double_CAMAPI_MachineConfiguration_TRobot6thAxisTangentApproxType_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetModeToolPath\(double, TRobot6thAxisTangentApproxType, double, out TResultStatus\)

```csharp
void SetModeToolPath(double Angle, TRobot6thAxisTangentApproxType TangentApproxType, double TangentApproxValue, out TResultStatus ResultStatus)
```

#### Parameters

`Angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`TangentApproxType` [TRobot6thAxisTangentApproxType](CAMAPI.MachineConfiguration.TRobot6thAxisTangentApproxType.md)

`TangentApproxValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl_SetModeVector_CAMAPI_MachineConfiguration_TRobot6thAxisVecType_CAMAPI_ResultStatus_TResultStatus__"></a> SetModeVector\(TRobot6thAxisVecType, out TResultStatus\)

```csharp
void SetModeVector(TRobot6thAxisVecType VecType, out TResultStatus ResultStatus)
```

#### Parameters

`VecType` [TRobot6thAxisVecType](CAMAPI.MachineConfiguration.TRobot6thAxisVecType.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl_SetModeVectorCustom_STTypes_TST3DPoint_CAMAPI_ResultStatus_TResultStatus__"></a> SetModeVectorCustom\(TST3DPoint, out TResultStatus\)

```csharp
void SetModeVectorCustom(TST3DPoint CustomVec, out TResultStatus ResultStatus)
```

#### Parameters

`CustomVec` [TST3DPoint](STTypes.TST3DPoint.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

