# <a id="CAMIPC_DotnetHelper_SurfaceProbingCycleHelper"></a> Class SurfaceProbingCycleHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcSurfaceProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcSurfaceProbingCycle.md)

```csharp
public static class SurfaceProbingCycleHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SurfaceProbingCycleHelper](CAMIPC.DotnetHelper.SurfaceProbingCycleHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_SurfaceProbingCycleHelper_GetClearance_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSurfaceProbingCycle__"></a> GetClearance\(ComWrapper<ICamIpcSurfaceProbingCycle\>\)

Gets the clearance distance.

```csharp
public static double GetClearance(this ComWrapper<ICamIpcSurfaceProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSurfaceProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcSurfaceProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_SurfaceProbingCycleHelper_GetStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSurfaceProbingCycle__"></a> GetStock\(ComWrapper<ICamIpcSurfaceProbingCycle\>\)

Gets the stock (material allowance).

```csharp
public static double GetStock(this ComWrapper<ICamIpcSurfaceProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSurfaceProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcSurfaceProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_SurfaceProbingCycleHelper_GetTargetPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSurfaceProbingCycle__"></a> GetTargetPoint\(ComWrapper<ICamIpcSurfaceProbingCycle\>\)

Gets the target point in world coordinates.

```csharp
public static TST3DPoint GetTargetPoint(this ComWrapper<ICamIpcSurfaceProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSurfaceProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcSurfaceProbingCycle.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_SurfaceProbingCycleHelper_GetTargetVector_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSurfaceProbingCycle__"></a> GetTargetVector\(ComWrapper<ICamIpcSurfaceProbingCycle\>\)

Gets the target vector (probe approach direction).

```csharp
public static TST3DPoint GetTargetVector(this ComWrapper<ICamIpcSurfaceProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSurfaceProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcSurfaceProbingCycle.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_SurfaceProbingCycleHelper_SetClearance_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSurfaceProbingCycle__System_Double_"></a> SetClearance\(ComWrapper<ICamIpcSurfaceProbingCycle\>, double\)

Sets the clearance distance.

```csharp
public static void SetClearance(this ComWrapper<ICamIpcSurfaceProbingCycle> cycleCom, double value)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSurfaceProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcSurfaceProbingCycle.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_SurfaceProbingCycleHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSurfaceProbingCycle__System_Double_"></a> SetStock\(ComWrapper<ICamIpcSurfaceProbingCycle\>, double\)

Sets the stock (material allowance).

```csharp
public static void SetStock(this ComWrapper<ICamIpcSurfaceProbingCycle> cycleCom, double value)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSurfaceProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcSurfaceProbingCycle.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_SurfaceProbingCycleHelper_SetTargetPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSurfaceProbingCycle__STTypes_TST3DPoint_"></a> SetTargetPoint\(ComWrapper<ICamIpcSurfaceProbingCycle\>, TST3DPoint\)

Sets the target point in world coordinates.

```csharp
public static void SetTargetPoint(this ComWrapper<ICamIpcSurfaceProbingCycle> cycleCom, TST3DPoint value)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSurfaceProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcSurfaceProbingCycle.md)\>

`value` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_SurfaceProbingCycleHelper_SetTargetVector_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSurfaceProbingCycle__STTypes_TST3DPoint_"></a> SetTargetVector\(ComWrapper<ICamIpcSurfaceProbingCycle\>, TST3DPoint\)

Sets the target vector (probe approach direction).

```csharp
public static void SetTargetVector(this ComWrapper<ICamIpcSurfaceProbingCycle> cycleCom, TST3DPoint value)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSurfaceProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcSurfaceProbingCycle.md)\>

`value` [TST3DPoint](STTypes.TST3DPoint.md)

