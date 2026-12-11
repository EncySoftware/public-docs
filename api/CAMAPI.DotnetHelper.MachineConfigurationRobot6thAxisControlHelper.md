# <a id="CAMAPI_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper"></a> Class MachineConfigurationRobot6thAxisControlHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMachineConfigurationRobot6thAxisControl](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobot6thAxisControl.md)

```csharp
public static class MachineConfigurationRobot6thAxisControlHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MachineConfigurationRobot6thAxisControlHelper](CAMAPI.DotnetHelper.MachineConfigurationRobot6thAxisControlHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_IsLeadDir_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl__System_Boolean__CAMAPI_MachineConfiguration_TRobot6thAxisLeadDirType__"></a> IsLeadDir\(ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl\>, out bool, out TRobot6thAxisLeadDirType\)

Returns true if lead direction uses a preset axis (not Custom). Fills enabled and dirType.

```csharp
public static bool IsLeadDir(this ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl> com, out bool enabled, out TRobot6thAxisLeadDirType dirType)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfigurationRobot6thAxisControl](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobot6thAxisControl.md)\>

`enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`dirType` [TRobot6thAxisLeadDirType](CAMAPI.MachineConfiguration.TRobot6thAxisLeadDirType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_IsLeadDirCustom_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl__System_Boolean__STTypes_TST3DPoint__STTypes_TST3DPoint__"></a> IsLeadDirCustom\(ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl\>, out bool, out TST3DPoint, out TST3DPoint\)

Returns true if lead direction uses a custom vector. Fills enabled, fromPoint, toPoint.

```csharp
public static bool IsLeadDirCustom(this ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl> com, out bool enabled, out TST3DPoint fromPoint, out TST3DPoint toPoint)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfigurationRobot6thAxisControl](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobot6thAxisControl.md)\>

`enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`fromPoint` [TST3DPoint](STTypes.TST3DPoint.md)

`toPoint` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_IsPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl__CAMAPI_MachineConfiguration_TRobot6thAxisPointType__"></a> IsPoint\(ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl\>, out TRobot6thAxisPointType\)

Returns true if mode is Point with a preset (not Custom). Fills pointType.

```csharp
public static bool IsPoint(this ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl> com, out TRobot6thAxisPointType pointType)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfigurationRobot6thAxisControl](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobot6thAxisControl.md)\>

`pointType` [TRobot6thAxisPointType](CAMAPI.MachineConfiguration.TRobot6thAxisPointType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_IsPointCustom_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl__STTypes_TST3DPoint__"></a> IsPointCustom\(ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl\>, out TST3DPoint\)

Returns true if mode is Point with a custom position. Fills customPoint.

```csharp
public static bool IsPointCustom(this ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl> com, out TST3DPoint customPoint)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfigurationRobot6thAxisControl](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobot6thAxisControl.md)\>

`customPoint` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_IsToolPath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl__System_Double__CAMAPI_MachineConfiguration_TRobot6thAxisTangentApproxType__System_Double__"></a> IsToolPath\(ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl\>, out double, out TRobot6thAxisTangentApproxType, out double\)

Returns true if mode is ToolPath. Fills angle, tangentApproxType, tangentApproxValue.

```csharp
public static bool IsToolPath(this ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl> com, out double angle, out TRobot6thAxisTangentApproxType tangentApproxType, out double tangentApproxValue)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfigurationRobot6thAxisControl](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobot6thAxisControl.md)\>

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`tangentApproxType` [TRobot6thAxisTangentApproxType](CAMAPI.MachineConfiguration.TRobot6thAxisTangentApproxType.md)

`tangentApproxValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_IsVector_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl__CAMAPI_MachineConfiguration_TRobot6thAxisVecType__"></a> IsVector\(ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl\>, out TRobot6thAxisVecType\)

Returns true if mode is Vector with a preset (not Custom). Fills vecType.

```csharp
public static bool IsVector(this ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl> com, out TRobot6thAxisVecType vecType)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfigurationRobot6thAxisControl](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobot6thAxisControl.md)\>

`vecType` [TRobot6thAxisVecType](CAMAPI.MachineConfiguration.TRobot6thAxisVecType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_IsVectorCustom_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl__STTypes_TST3DPoint__"></a> IsVectorCustom\(ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl\>, out TST3DPoint\)

Returns true if mode is Vector with a custom direction. Fills customVec.

```csharp
public static bool IsVectorCustom(this ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl> com, out TST3DPoint customVec)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfigurationRobot6thAxisControl](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobot6thAxisControl.md)\>

`customVec` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_Mode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl__"></a> Mode\(ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl\>\)

Current 6th axis control mode

```csharp
public static TRobot6thAxisMode Mode(this ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfigurationRobot6thAxisControl](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobot6thAxisControl.md)\>

#### Returns

 [TRobot6thAxisMode](CAMAPI.MachineConfiguration.TRobot6thAxisMode.md)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_SetLeadDir_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl__System_Boolean_CAMAPI_MachineConfiguration_TRobot6thAxisLeadDirType_"></a> SetLeadDir\(ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl\>, bool, TRobot6thAxisLeadDirType\)

Set fixed lead direction with a preset axis (X/Y/Z)

```csharp
public static void SetLeadDir(this ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl> com, bool enabled, TRobot6thAxisLeadDirType dirType)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfigurationRobot6thAxisControl](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobot6thAxisControl.md)\>

`enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`dirType` [TRobot6thAxisLeadDirType](CAMAPI.MachineConfiguration.TRobot6thAxisLeadDirType.md)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_SetLeadDirCustom_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl__System_Boolean_STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> SetLeadDirCustom\(ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl\>, bool, TST3DPoint, TST3DPoint\)

Set fixed lead direction with a custom vector (fromPoint to toPoint)

```csharp
public static void SetLeadDirCustom(this ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl> com, bool enabled, TST3DPoint fromPoint, TST3DPoint toPoint)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfigurationRobot6thAxisControl](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobot6thAxisControl.md)\>

`enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`fromPoint` [TST3DPoint](STTypes.TST3DPoint.md)

`toPoint` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_SetModePoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl__CAMAPI_MachineConfiguration_TRobot6thAxisPointType_"></a> SetModePoint\(ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl\>, TRobot6thAxisPointType\)

Set mode to Point with a preset

```csharp
public static void SetModePoint(this ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl> com, TRobot6thAxisPointType pointType)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfigurationRobot6thAxisControl](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobot6thAxisControl.md)\>

`pointType` [TRobot6thAxisPointType](CAMAPI.MachineConfiguration.TRobot6thAxisPointType.md)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_SetModePointCustom_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl__STTypes_TST3DPoint_"></a> SetModePointCustom\(ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl\>, TST3DPoint\)

Set mode to Point with a custom position

```csharp
public static void SetModePointCustom(this ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl> com, TST3DPoint customPoint)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfigurationRobot6thAxisControl](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobot6thAxisControl.md)\>

`customPoint` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_SetModeToolPath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl__System_Double_CAMAPI_MachineConfiguration_TRobot6thAxisTangentApproxType_System_Double_"></a> SetModeToolPath\(ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl\>, double, TRobot6thAxisTangentApproxType, double\)

Set mode to ToolPath. Angle is angular deviation in degrees.
TangentApproxValue is percent (r6tatPercent) or distance (r6tatDistance)

```csharp
public static void SetModeToolPath(this ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl> com, double angle, TRobot6thAxisTangentApproxType tangentApproxType, double tangentApproxValue)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfigurationRobot6thAxisControl](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobot6thAxisControl.md)\>

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`tangentApproxType` [TRobot6thAxisTangentApproxType](CAMAPI.MachineConfiguration.TRobot6thAxisTangentApproxType.md)

`tangentApproxValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_SetModeVector_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl__CAMAPI_MachineConfiguration_TRobot6thAxisVecType_"></a> SetModeVector\(ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl\>, TRobot6thAxisVecType\)

Set mode to Vector with a preset direction

```csharp
public static void SetModeVector(this ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl> com, TRobot6thAxisVecType vecType)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfigurationRobot6thAxisControl](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobot6thAxisControl.md)\>

`vecType` [TRobot6thAxisVecType](CAMAPI.MachineConfiguration.TRobot6thAxisVecType.md)

### <a id="CAMAPI_DotnetHelper_MachineConfigurationRobot6thAxisControlHelper_SetModeVectorCustom_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MachineConfiguration_ICamApiMachineConfigurationRobot6thAxisControl__STTypes_TST3DPoint_"></a> SetModeVectorCustom\(ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl\>, TST3DPoint\)

Set mode to Vector with a custom direction vector

```csharp
public static void SetModeVectorCustom(this ComWrapper<ICamApiMachineConfigurationRobot6thAxisControl> com, TST3DPoint customVec)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfigurationRobot6thAxisControl](CAMAPI.MachineConfiguration.ICamApiMachineConfigurationRobot6thAxisControl.md)\>

`customVec` [TST3DPoint](STTypes.TST3DPoint.md)

