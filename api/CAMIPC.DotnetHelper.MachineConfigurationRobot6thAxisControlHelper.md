# <a id="CAMIPC_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper"></a> Class MachineConfigurationRobot6thAxisControlHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcMachineConfigurationRobot6thAxisControl](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobot6thAxisControl.md).
Obtained from <code>MachineConfigurationHelper.Robot6thAxisControl</code>.

```csharp
public static class MachineConfigurationRobot6thAxisControlHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MachineConfigurationRobot6thAxisControlHelper](CAMIPC.DotnetHelper.MachineConfigurationRobot6thAxisControlHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_IsLeadDir_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl__System_Boolean__CAMAPI_MachineConfiguration_TRobot6thAxisLeadDirType__"></a> IsLeadDir\(ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl\>, out bool, out TRobot6thAxisLeadDirType\)

Returns true if lead direction uses a preset axis (not Custom). Fills enabled and dirType.

```csharp
public static bool IsLeadDir(this ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl> com, out bool enabled, out TRobot6thAxisLeadDirType dirType)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfigurationRobot6thAxisControl](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobot6thAxisControl.md)\>

`enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`dirType` [TRobot6thAxisLeadDirType](CAMAPI.MachineConfiguration.TRobot6thAxisLeadDirType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_IsLeadDirCustom_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl__System_Boolean__STTypes_TST3DPoint__STTypes_TST3DPoint__"></a> IsLeadDirCustom\(ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl\>, out bool, out TST3DPoint, out TST3DPoint\)

Returns true if lead direction uses a custom vector. Fills enabled, fromPoint, toPoint.

```csharp
public static bool IsLeadDirCustom(this ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl> com, out bool enabled, out TST3DPoint fromPoint, out TST3DPoint toPoint)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfigurationRobot6thAxisControl](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobot6thAxisControl.md)\>

`enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`fromPoint` [TST3DPoint](STTypes.TST3DPoint.md)

`toPoint` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_IsPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl__CAMAPI_MachineConfiguration_TRobot6thAxisPointType__"></a> IsPoint\(ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl\>, out TRobot6thAxisPointType\)

Returns true if mode is Point with a preset (not Custom). Fills pointType.

```csharp
public static bool IsPoint(this ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl> com, out TRobot6thAxisPointType pointType)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfigurationRobot6thAxisControl](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobot6thAxisControl.md)\>

`pointType` [TRobot6thAxisPointType](CAMAPI.MachineConfiguration.TRobot6thAxisPointType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_IsPointCustom_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl__STTypes_TST3DPoint__"></a> IsPointCustom\(ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl\>, out TST3DPoint\)

Returns true if mode is Point with a custom position. Fills customPoint.

```csharp
public static bool IsPointCustom(this ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl> com, out TST3DPoint customPoint)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfigurationRobot6thAxisControl](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobot6thAxisControl.md)\>

`customPoint` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_IsToolPath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl__System_Double__CAMAPI_MachineConfiguration_TRobot6thAxisTangentApproxType__System_Double__"></a> IsToolPath\(ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl\>, out double, out TRobot6thAxisTangentApproxType, out double\)

Returns true if mode is ToolPath. Fills angle, tangentApproxType, tangentApproxValue.

```csharp
public static bool IsToolPath(this ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl> com, out double angle, out TRobot6thAxisTangentApproxType tangentApproxType, out double tangentApproxValue)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfigurationRobot6thAxisControl](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobot6thAxisControl.md)\>

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`tangentApproxType` [TRobot6thAxisTangentApproxType](CAMAPI.MachineConfiguration.TRobot6thAxisTangentApproxType.md)

`tangentApproxValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_IsVector_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl__CAMAPI_MachineConfiguration_TRobot6thAxisVecType__"></a> IsVector\(ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl\>, out TRobot6thAxisVecType\)

Returns true if mode is Vector with a preset (not Custom). Fills vecType.

```csharp
public static bool IsVector(this ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl> com, out TRobot6thAxisVecType vecType)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfigurationRobot6thAxisControl](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobot6thAxisControl.md)\>

`vecType` [TRobot6thAxisVecType](CAMAPI.MachineConfiguration.TRobot6thAxisVecType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_IsVectorCustom_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl__STTypes_TST3DPoint__"></a> IsVectorCustom\(ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl\>, out TST3DPoint\)

Returns true if mode is Vector with a custom direction. Fills customVec.

```csharp
public static bool IsVectorCustom(this ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl> com, out TST3DPoint customVec)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfigurationRobot6thAxisControl](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobot6thAxisControl.md)\>

`customVec` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_Mode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl__"></a> Mode\(ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl\>\)

Current 6th axis control mode

```csharp
public static TRobot6thAxisMode Mode(this ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfigurationRobot6thAxisControl](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobot6thAxisControl.md)\>

#### Returns

 [TRobot6thAxisMode](CAMAPI.MachineConfiguration.TRobot6thAxisMode.md)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_SetLeadDir_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl__System_Boolean_CAMAPI_MachineConfiguration_TRobot6thAxisLeadDirType_"></a> SetLeadDir\(ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl\>, bool, TRobot6thAxisLeadDirType\)

Set fixed lead direction with a preset axis (X/Y/Z)

```csharp
public static void SetLeadDir(this ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl> com, bool enabled, TRobot6thAxisLeadDirType dirType)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfigurationRobot6thAxisControl](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobot6thAxisControl.md)\>

`enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`dirType` [TRobot6thAxisLeadDirType](CAMAPI.MachineConfiguration.TRobot6thAxisLeadDirType.md)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_SetLeadDirCustom_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl__System_Boolean_STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> SetLeadDirCustom\(ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl\>, bool, TST3DPoint, TST3DPoint\)

Set fixed lead direction with a custom vector (fromPoint to toPoint)

```csharp
public static void SetLeadDirCustom(this ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl> com, bool enabled, TST3DPoint fromPoint, TST3DPoint toPoint)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfigurationRobot6thAxisControl](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobot6thAxisControl.md)\>

`enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`fromPoint` [TST3DPoint](STTypes.TST3DPoint.md)

`toPoint` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_SetModePoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl__CAMAPI_MachineConfiguration_TRobot6thAxisPointType_"></a> SetModePoint\(ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl\>, TRobot6thAxisPointType\)

Set mode to Point with a preset

```csharp
public static void SetModePoint(this ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl> com, TRobot6thAxisPointType pointType)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfigurationRobot6thAxisControl](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobot6thAxisControl.md)\>

`pointType` [TRobot6thAxisPointType](CAMAPI.MachineConfiguration.TRobot6thAxisPointType.md)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_SetModePointCustom_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl__STTypes_TST3DPoint_"></a> SetModePointCustom\(ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl\>, TST3DPoint\)

Set mode to Point with a custom position

```csharp
public static void SetModePointCustom(this ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl> com, TST3DPoint customPoint)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfigurationRobot6thAxisControl](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobot6thAxisControl.md)\>

`customPoint` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_SetModeToolPath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl__System_Double_CAMAPI_MachineConfiguration_TRobot6thAxisTangentApproxType_System_Double_"></a> SetModeToolPath\(ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl\>, double, TRobot6thAxisTangentApproxType, double\)

Set mode to ToolPath. Angle is angular deviation in degrees.
TangentApproxValue is percent (r6tatPercent) or distance (r6tatDistance)

```csharp
public static void SetModeToolPath(this ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl> com, double angle, TRobot6thAxisTangentApproxType tangentApproxType, double tangentApproxValue)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfigurationRobot6thAxisControl](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobot6thAxisControl.md)\>

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`tangentApproxType` [TRobot6thAxisTangentApproxType](CAMAPI.MachineConfiguration.TRobot6thAxisTangentApproxType.md)

`tangentApproxValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_SetModeVector_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl__CAMAPI_MachineConfiguration_TRobot6thAxisVecType_"></a> SetModeVector\(ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl\>, TRobot6thAxisVecType\)

Set mode to Vector with a preset direction

```csharp
public static void SetModeVector(this ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl> com, TRobot6thAxisVecType vecType)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfigurationRobot6thAxisControl](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobot6thAxisControl.md)\>

`vecType` [TRobot6thAxisVecType](CAMAPI.MachineConfiguration.TRobot6thAxisVecType.md)

### <a id="CAMIPC_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_SetModeVectorCustom_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_MachineConfiguration_ICamIpcMachineConfigurationRobot6thAxisControl__STTypes_TST3DPoint_"></a> SetModeVectorCustom\(ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl\>, TST3DPoint\)

Set mode to Vector with a custom direction vector

```csharp
public static void SetModeVectorCustom(this ComWrapper<ICamIpcMachineConfigurationRobot6thAxisControl> com, TST3DPoint customVec)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfigurationRobot6thAxisControl](CAMIPC.MachineConfiguration.ICamIpcMachineConfigurationRobot6thAxisControl.md)\>

`customVec` [TST3DPoint](STTypes.TST3DPoint.md)

