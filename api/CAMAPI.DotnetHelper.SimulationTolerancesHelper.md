# <a id="CAMAPI_DotnetHelper_SimulationTolerancesHelper"></a> Class SimulationTolerancesHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiSimulationTolerances](CAMAPI.Simulator.ICamApiSimulationTolerances.md) and
[ICamApiSimulationObjectTolerance](CAMAPI.Simulator.ICamApiSimulationObjectTolerance.md).

```csharp
public static class SimulationTolerancesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SimulationTolerancesHelper](CAMAPI.DotnetHelper.SimulationTolerancesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_SimulationTolerancesHelper_Absolute_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulationObjectTolerance__"></a> Absolute\(ComWrapper<ICamApiSimulationObjectTolerance\>\)

Absolute tolerance value in current linear units

```csharp
public static double Absolute(this ComWrapper<ICamApiSimulationObjectTolerance> tolCom)
```

#### Parameters

`tolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationObjectTolerance](CAMAPI.Simulator.ICamApiSimulationObjectTolerance.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_SimulationTolerancesHelper_Equivalent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulationObjectTolerance__"></a> Equivalent\(ComWrapper<ICamApiSimulationObjectTolerance\>\)

Equivalent (relative) tolerance value

```csharp
public static int Equivalent(this ComWrapper<ICamApiSimulationObjectTolerance> tolCom)
```

#### Parameters

`tolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationObjectTolerance](CAMAPI.Simulator.ICamApiSimulationObjectTolerance.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_SimulationTolerancesHelper_ModelTolerance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulationTolerances__"></a> ModelTolerance\(ComWrapper<ICamApiSimulationTolerances\>\)

Tolerance settings for the workpiece model

```csharp
public static ComWrapper<ICamApiSimulationObjectTolerance> ModelTolerance(this ComWrapper<ICamApiSimulationTolerances> tolCom)
```

#### Parameters

`tolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationTolerances](CAMAPI.Simulator.ICamApiSimulationTolerances.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationObjectTolerance](CAMAPI.Simulator.ICamApiSimulationObjectTolerance.md)\>

### <a id="CAMAPI_DotnetHelper_SimulationTolerancesHelper_SetAbsolute_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulationObjectTolerance__System_Double_"></a> SetAbsolute\(ComWrapper<ICamApiSimulationObjectTolerance\>, double\)

Absolute tolerance value in current linear units

```csharp
public static void SetAbsolute(this ComWrapper<ICamApiSimulationObjectTolerance> tolCom, double value)
```

#### Parameters

`tolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationObjectTolerance](CAMAPI.Simulator.ICamApiSimulationObjectTolerance.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_SimulationTolerancesHelper_SetEquivalent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulationObjectTolerance__System_Int32_"></a> SetEquivalent\(ComWrapper<ICamApiSimulationObjectTolerance\>, int\)

Equivalent (relative) tolerance value

```csharp
public static void SetEquivalent(this ComWrapper<ICamApiSimulationObjectTolerance> tolCom, int value)
```

#### Parameters

`tolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationObjectTolerance](CAMAPI.Simulator.ICamApiSimulationObjectTolerance.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_SimulationTolerancesHelper_SetUseAbsolute_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulationObjectTolerance__System_Boolean_"></a> SetUseAbsolute\(ComWrapper<ICamApiSimulationObjectTolerance\>, bool\)

When true the absolute tolerance value is used; when false the equivalent value is used

```csharp
public static void SetUseAbsolute(this ComWrapper<ICamApiSimulationObjectTolerance> tolCom, bool value)
```

#### Parameters

`tolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationObjectTolerance](CAMAPI.Simulator.ICamApiSimulationObjectTolerance.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulationTolerancesHelper_SetUseApproxToolpath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulationTolerances__System_Boolean_"></a> SetUseApproxToolpath\(ComWrapper<ICamApiSimulationTolerances\>, bool\)

Whether toolpath approximation is enabled

```csharp
public static void SetUseApproxToolpath(this ComWrapper<ICamApiSimulationTolerances> tolCom, bool value)
```

#### Parameters

`tolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationTolerances](CAMAPI.Simulator.ICamApiSimulationTolerances.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulationTolerancesHelper_SetUseOneWorkpieceForAllCopies_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulationTolerances__System_Boolean_"></a> SetUseOneWorkpieceForAllCopies\(ComWrapper<ICamApiSimulationTolerances\>, bool\)

Whether a single workpiece model is shared across all part copies

```csharp
public static void SetUseOneWorkpieceForAllCopies(this ComWrapper<ICamApiSimulationTolerances> tolCom, bool value)
```

#### Parameters

`tolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationTolerances](CAMAPI.Simulator.ICamApiSimulationTolerances.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulationTolerancesHelper_ToolTolerance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulationTolerances__"></a> ToolTolerance\(ComWrapper<ICamApiSimulationTolerances\>\)

Tolerance settings for the cutting tool

```csharp
public static ComWrapper<ICamApiSimulationObjectTolerance> ToolTolerance(this ComWrapper<ICamApiSimulationTolerances> tolCom)
```

#### Parameters

`tolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationTolerances](CAMAPI.Simulator.ICamApiSimulationTolerances.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationObjectTolerance](CAMAPI.Simulator.ICamApiSimulationObjectTolerance.md)\>

### <a id="CAMAPI_DotnetHelper_SimulationTolerancesHelper_UseAbsolute_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulationObjectTolerance__"></a> UseAbsolute\(ComWrapper<ICamApiSimulationObjectTolerance\>\)

When true the absolute tolerance value is used; when false the equivalent value is used

```csharp
public static bool UseAbsolute(this ComWrapper<ICamApiSimulationObjectTolerance> tolCom)
```

#### Parameters

`tolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationObjectTolerance](CAMAPI.Simulator.ICamApiSimulationObjectTolerance.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulationTolerancesHelper_UseApproxToolpath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulationTolerances__"></a> UseApproxToolpath\(ComWrapper<ICamApiSimulationTolerances\>\)

Whether toolpath approximation is enabled

```csharp
public static bool UseApproxToolpath(this ComWrapper<ICamApiSimulationTolerances> tolCom)
```

#### Parameters

`tolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationTolerances](CAMAPI.Simulator.ICamApiSimulationTolerances.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulationTolerancesHelper_UseOneWorkpieceForAllCopies_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulationTolerances__"></a> UseOneWorkpieceForAllCopies\(ComWrapper<ICamApiSimulationTolerances\>\)

Whether a single workpiece model is shared across all part copies

```csharp
public static bool UseOneWorkpieceForAllCopies(this ComWrapper<ICamApiSimulationTolerances> tolCom)
```

#### Parameters

`tolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationTolerances](CAMAPI.Simulator.ICamApiSimulationTolerances.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

