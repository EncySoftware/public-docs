# <a id="CAMAPI_TechSolvers_ICamApiRouteVoyager"></a> Interface ICamApiRouteVoyager

Namespace: [CAMAPI.TechSolvers](CAMAPI.TechSolvers.md)  
Assembly: CAMAPI.TechSolvers.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("1AE92102-E361-4B80-A32F-99D6D7F8FB71")]
public interface ICamApiRouteVoyager
```

## Properties

### <a id="CAMAPI_TechSolvers_ICamApiRouteVoyager_GroupByPlanes"></a> GroupByPlanes

```csharp
bool GroupByPlanes { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMAPI_TechSolvers_ICamApiRouteVoyager_AddPoint5D_STTypes_TST5DPoint_"></a> AddPoint5D\(TST5DPoint\)

```csharp
int AddPoint5D(TST5DPoint Point)
```

#### Parameters

`Point` [TST5DPoint](STTypes.TST5DPoint.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_TechSolvers_ICamApiRouteVoyager_GetOptimalRoute_CAMAPI_TechSolvers_ICamApiRouteVoyagerGetOptimalRouteCallback_CAMAPI_ResultStatus_TResultStatus__"></a> GetOptimalRoute\(ICamApiRouteVoyagerGetOptimalRouteCallback, out TResultStatus\)

```csharp
void GetOptimalRoute(ICamApiRouteVoyagerGetOptimalRouteCallback callback_, out TResultStatus ResultStatus)
```

#### Parameters

`callback_` [ICamApiRouteVoyagerGetOptimalRouteCallback](CAMAPI.TechSolvers.ICamApiRouteVoyagerGetOptimalRouteCallback.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

