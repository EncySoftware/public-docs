# <a id="CAMAPI_DotnetHelper_RouteVoyagerHelper"></a> Class RouteVoyagerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiRouteVoyager](CAMAPI.TechSolvers.ICamApiRouteVoyager.md)

```csharp
public static class RouteVoyagerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[RouteVoyagerHelper](CAMAPI.DotnetHelper.RouteVoyagerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_RouteVoyagerHelper_AddPoint5D_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiRouteVoyager__STTypes_TST5DPoint_"></a> AddPoint5D\(ComWrapper<ICamApiRouteVoyager\>, TST5DPoint\)

Add a 5D point to the route. Returns the zero-based index assigned to the point.

```csharp
public static int AddPoint5D(this ComWrapper<ICamApiRouteVoyager> voyagerCom, TST5DPoint point)
```

#### Parameters

`voyagerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRouteVoyager](CAMAPI.TechSolvers.ICamApiRouteVoyager.md)\>

`point` [TST5DPoint](STTypes.TST5DPoint.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_RouteVoyagerHelper_Create"></a> Create\(\)

Create a fresh [ICamApiRouteVoyager](CAMAPI.TechSolvers.ICamApiRouteVoyager.md) instance.
The voyager carries state (added points, GroupByPlanes flag) and has no Reset method,
so prefer creating a new instance per logical route rather than reusing a singleton.

```csharp
public static ComWrapper<ICamApiRouteVoyager> Create()
```

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRouteVoyager](CAMAPI.TechSolvers.ICamApiRouteVoyager.md)\>

### <a id="CAMAPI_DotnetHelper_RouteVoyagerHelper_GetOptimalRoute_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiRouteVoyager__CAMAPI_TechSolvers_ICamApiRouteVoyagerGetOptimalRouteCallback_"></a> GetOptimalRoute\(ComWrapper<ICamApiRouteVoyager\>, ICamApiRouteVoyagerGetOptimalRouteCallback\)

Compute the optimal route through all added points and invoke
<code class="paramref">callback</code>.ExecuteAction(idx) for each point in the optimal order.
Throws on rsError.

```csharp
public static void GetOptimalRoute(this ComWrapper<ICamApiRouteVoyager> voyagerCom, ICamApiRouteVoyagerGetOptimalRouteCallback callback)
```

#### Parameters

`voyagerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRouteVoyager](CAMAPI.TechSolvers.ICamApiRouteVoyager.md)\>

`callback` [ICamApiRouteVoyagerGetOptimalRouteCallback](CAMAPI.TechSolvers.ICamApiRouteVoyagerGetOptimalRouteCallback.md)

### <a id="CAMAPI_DotnetHelper_RouteVoyagerHelper_GroupByPlanes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiRouteVoyager__"></a> GroupByPlanes\(ComWrapper<ICamApiRouteVoyager\>\)

Group points by planes before optimisation. Affects the grouping strategy of the optimiser.

```csharp
public static bool GroupByPlanes(this ComWrapper<ICamApiRouteVoyager> voyagerCom)
```

#### Parameters

`voyagerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRouteVoyager](CAMAPI.TechSolvers.ICamApiRouteVoyager.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_RouteVoyagerHelper_SetGroupByPlanes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiRouteVoyager__System_Boolean_"></a> SetGroupByPlanes\(ComWrapper<ICamApiRouteVoyager\>, bool\)

Group points by planes before optimisation. Affects the grouping strategy of the optimiser.

```csharp
public static void SetGroupByPlanes(this ComWrapper<ICamApiRouteVoyager> voyagerCom, bool value)
```

#### Parameters

`voyagerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRouteVoyager](CAMAPI.TechSolvers.ICamApiRouteVoyager.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

