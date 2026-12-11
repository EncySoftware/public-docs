# <a id="CAMIPC_GeomModel_ICamIpcGeometryModelSketcher"></a> Interface ICamIpcGeometryModelSketcher

Namespace: [CAMIPC.GeomModel](CAMIPC.GeomModel.md)  
Assembly: CAMIPC.GeomModel.dll  

```csharp
[Guid("158D220E-A6CE-4099-839F-246D2846C768")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcGeometryModelSketcher
```

## Methods

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModelSketcher_AddLine_STTypes_TST3DPoint_STTypes_TST3DPoint_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddLine\(TST3DPoint, TST3DPoint, ref TExecuteContext\)

```csharp
ICamIpcGeometryTreeNode AddLine(TST3DPoint P1, TST3DPoint P2, ref TExecuteContext ExecuteContext)
```

#### Parameters

`P1` [TST3DPoint](STTypes.TST3DPoint.md)

`P2` [TST3DPoint](STTypes.TST3DPoint.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModelSketcher_AddLineInCS_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DMatrix_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddLineInCS\(TST3DPoint, TST3DPoint, TST3DMatrix, ref TExecuteContext\)

```csharp
ICamIpcGeometryTreeNode AddLineInCS(TST3DPoint P1, TST3DPoint P2, TST3DMatrix LCS, ref TExecuteContext ExecuteContext)
```

#### Parameters

`P1` [TST3DPoint](STTypes.TST3DPoint.md)

`P2` [TST3DPoint](STTypes.TST3DPoint.md)

`LCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModelSketcher_AddNormalLine_STTypes_TST3DPoint_STTypes_TST3DPoint_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddNormalLine\(TST3DPoint, TST3DPoint, ref TExecuteContext\)

```csharp
ICamIpcGeometryTreeNode AddNormalLine(TST3DPoint Origin, TST3DPoint EndPoint, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Origin` [TST3DPoint](STTypes.TST3DPoint.md)

`EndPoint` [TST3DPoint](STTypes.TST3DPoint.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModelSketcher_AddNormalLineInCS_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DMatrix_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddNormalLineInCS\(TST3DPoint, TST3DPoint, TST3DMatrix, ref TExecuteContext\)

```csharp
ICamIpcGeometryTreeNode AddNormalLineInCS(TST3DPoint Origin, TST3DPoint EndPoint, TST3DMatrix LCS, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Origin` [TST3DPoint](STTypes.TST3DPoint.md)

`EndPoint` [TST3DPoint](STTypes.TST3DPoint.md)

`LCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModelSketcher_AddPoint_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddPoint\(double, double, double, ref TExecuteContext\)

```csharp
ICamIpcGeometryTreeNode AddPoint(double X, double Y, double Z, ref TExecuteContext ExecuteContext)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Z` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModelSketcher_AddPointInCS_System_Double_System_Double_System_Double_STTypes_TST3DMatrix_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddPointInCS\(double, double, double, TST3DMatrix, ref TExecuteContext\)

```csharp
ICamIpcGeometryTreeNode AddPointInCS(double X, double Y, double Z, TST3DMatrix LCS, ref TExecuteContext ExecuteContext)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Z` [double](https://learn.microsoft.com/dotnet/api/system.double)

`LCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModelSketcher_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModelSketcher_GetTargetCS_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetTargetCS\(ref TExecuteContext\)

```csharp
TST3DMatrix GetTargetCS(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModelSketcher_SetTargetCS_STTypes_TST3DMatrix_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetTargetCS\(TST3DMatrix, ref TExecuteContext\)

```csharp
void SetTargetCS(TST3DMatrix Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModelSketcher_StartPlanarCurve_STTypes_TST3DPoint_STTypes_TST3DMatrix_CAMIPC_ExecuteContext_TExecuteContext__"></a> StartPlanarCurve\(TST3DPoint, TST3DMatrix, ref TExecuteContext\)

```csharp
ICamIpcPlanarCurveBuilder StartPlanarCurve(TST3DPoint StartPoint, TST3DMatrix LCS, ref TExecuteContext ExecuteContext)
```

#### Parameters

`StartPoint` [TST3DPoint](STTypes.TST3DPoint.md)

`LCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcPlanarCurveBuilder](CAMIPC.GeomModel.ICamIpcPlanarCurveBuilder.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModelSketcher_StartPolyline_CAMIPC_ExecuteContext_TExecuteContext__"></a> StartPolyline\(ref TExecuteContext\)

```csharp
ICamIpcSpatialCurveBuilder StartPolyline(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcSpatialCurveBuilder](CAMIPC.GeomModel.ICamIpcSpatialCurveBuilder.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModelSketcher_StartPolylineInCS_STTypes_TST3DMatrix_CAMIPC_ExecuteContext_TExecuteContext__"></a> StartPolylineInCS\(TST3DMatrix, ref TExecuteContext\)

```csharp
ICamIpcSpatialCurveBuilder StartPolylineInCS(TST3DMatrix LCS, ref TExecuteContext ExecuteContext)
```

#### Parameters

`LCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcSpatialCurveBuilder](CAMIPC.GeomModel.ICamIpcSpatialCurveBuilder.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModelSketcher_StartSpline_CAMIPC_ExecuteContext_TExecuteContext__"></a> StartSpline\(ref TExecuteContext\)

```csharp
ICamIpcSpatialCurveBuilder StartSpline(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcSpatialCurveBuilder](CAMIPC.GeomModel.ICamIpcSpatialCurveBuilder.md)

### <a id="CAMIPC_GeomModel_ICamIpcGeometryModelSketcher_StartSplineInCS_STTypes_TST3DMatrix_CAMIPC_ExecuteContext_TExecuteContext__"></a> StartSplineInCS\(TST3DMatrix, ref TExecuteContext\)

```csharp
ICamIpcSpatialCurveBuilder StartSplineInCS(TST3DMatrix LCS, ref TExecuteContext ExecuteContext)
```

#### Parameters

`LCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcSpatialCurveBuilder](CAMIPC.GeomModel.ICamIpcSpatialCurveBuilder.md)

