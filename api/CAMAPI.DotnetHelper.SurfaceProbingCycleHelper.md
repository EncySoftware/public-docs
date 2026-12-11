# <a id="CAMAPI_DotnetHelper_SurfaceProbingCycleHelper"></a> Class SurfaceProbingCycleHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiSurfaceProbingCycle](CAMAPI.ModelFormerTypes.ICamApiSurfaceProbingCycle.md)

```csharp
public static class SurfaceProbingCycleHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SurfaceProbingCycleHelper](CAMAPI.DotnetHelper.SurfaceProbingCycleHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_SurfaceProbingCycleHelper_GetClearance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSurfaceProbingCycle__"></a> GetClearance\(ComWrapper<ICamApiSurfaceProbingCycle\>\)

Gets the clearance distance.

```csharp
public static double GetClearance(this ComWrapper<ICamApiSurfaceProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSurfaceProbingCycle](CAMAPI.ModelFormerTypes.ICamApiSurfaceProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_SurfaceProbingCycleHelper_GetStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSurfaceProbingCycle__"></a> GetStock\(ComWrapper<ICamApiSurfaceProbingCycle\>\)

Gets the stock (material allowance).

```csharp
public static double GetStock(this ComWrapper<ICamApiSurfaceProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSurfaceProbingCycle](CAMAPI.ModelFormerTypes.ICamApiSurfaceProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_SurfaceProbingCycleHelper_GetTargetPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSurfaceProbingCycle__"></a> GetTargetPoint\(ComWrapper<ICamApiSurfaceProbingCycle\>\)

Gets the target point in world coordinates.

```csharp
public static TST3DPoint GetTargetPoint(this ComWrapper<ICamApiSurfaceProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSurfaceProbingCycle](CAMAPI.ModelFormerTypes.ICamApiSurfaceProbingCycle.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_SurfaceProbingCycleHelper_GetTargetVector_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSurfaceProbingCycle__"></a> GetTargetVector\(ComWrapper<ICamApiSurfaceProbingCycle\>\)

Gets the target vector (probe approach direction).

```csharp
public static TST3DPoint GetTargetVector(this ComWrapper<ICamApiSurfaceProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSurfaceProbingCycle](CAMAPI.ModelFormerTypes.ICamApiSurfaceProbingCycle.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_SurfaceProbingCycleHelper_SetClearance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSurfaceProbingCycle__System_Double_"></a> SetClearance\(ComWrapper<ICamApiSurfaceProbingCycle\>, double\)

Sets the clearance distance.

```csharp
public static void SetClearance(this ComWrapper<ICamApiSurfaceProbingCycle> cycleCom, double value)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSurfaceProbingCycle](CAMAPI.ModelFormerTypes.ICamApiSurfaceProbingCycle.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_SurfaceProbingCycleHelper_SetFirstSideGeometryItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSurfaceProbingCycle__System_String_"></a> SetFirstSideGeometryItem\(ComWrapper<ICamApiSurfaceProbingCycle\>, string\)

Sets the geometry item (model face) for the probing side.

```csharp
public static void SetFirstSideGeometryItem(this ComWrapper<ICamApiSurfaceProbingCycle> cycleCom, string fullName)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSurfaceProbingCycle](CAMAPI.ModelFormerTypes.ICamApiSurfaceProbingCycle.md)\>

`fullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_SurfaceProbingCycleHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSurfaceProbingCycle__System_Double_"></a> SetStock\(ComWrapper<ICamApiSurfaceProbingCycle\>, double\)

Sets the stock (material allowance).

```csharp
public static void SetStock(this ComWrapper<ICamApiSurfaceProbingCycle> cycleCom, double value)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSurfaceProbingCycle](CAMAPI.ModelFormerTypes.ICamApiSurfaceProbingCycle.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_SurfaceProbingCycleHelper_SetTargetPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSurfaceProbingCycle__STTypes_TST3DPoint_"></a> SetTargetPoint\(ComWrapper<ICamApiSurfaceProbingCycle\>, TST3DPoint\)

Sets the target point in world coordinates.

```csharp
public static void SetTargetPoint(this ComWrapper<ICamApiSurfaceProbingCycle> cycleCom, TST3DPoint value)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSurfaceProbingCycle](CAMAPI.ModelFormerTypes.ICamApiSurfaceProbingCycle.md)\>

`value` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_SurfaceProbingCycleHelper_SetTargetVector_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSurfaceProbingCycle__STTypes_TST3DPoint_"></a> SetTargetVector\(ComWrapper<ICamApiSurfaceProbingCycle\>, TST3DPoint\)

Sets the target vector (probe approach direction).

```csharp
public static void SetTargetVector(this ComWrapper<ICamApiSurfaceProbingCycle> cycleCom, TST3DPoint value)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSurfaceProbingCycle](CAMAPI.ModelFormerTypes.ICamApiSurfaceProbingCycle.md)\>

`value` [TST3DPoint](STTypes.TST3DPoint.md)

