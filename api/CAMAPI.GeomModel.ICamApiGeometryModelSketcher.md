# <a id="CAMAPI_GeomModel_ICamApiGeometryModelSketcher"></a> Interface ICamApiGeometryModelSketcher

Namespace: [CAMAPI.GeomModel](CAMAPI.GeomModel.md)  
Assembly: CAMAPI.GeomModel.dll  

```csharp
[Guid("E8376447-361B-4E6B-9B8C-0AD846A7EAF7")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiGeometryModelSketcher
```

## Properties

### <a id="CAMAPI_GeomModel_ICamApiGeometryModelSketcher_TargetCS"></a> TargetCS

```csharp
TST3DMatrix TargetCS { get; set; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

## Methods

### <a id="CAMAPI_GeomModel_ICamApiGeometryModelSketcher_AddLine_STTypes_TST3DPoint_STTypes_TST3DPoint_CAMAPI_ResultStatus_TResultStatus__"></a> AddLine\(TST3DPoint, TST3DPoint, out TResultStatus\)

```csharp
ICAMAPIGeometryTreeNode AddLine(TST3DPoint P1, TST3DPoint P2, out TResultStatus ret)
```

#### Parameters

`P1` [TST3DPoint](STTypes.TST3DPoint.md)

`P2` [TST3DPoint](STTypes.TST3DPoint.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

### <a id="CAMAPI_GeomModel_ICamApiGeometryModelSketcher_AddLineInCS_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DMatrix_CAMAPI_ResultStatus_TResultStatus__"></a> AddLineInCS\(TST3DPoint, TST3DPoint, TST3DMatrix, out TResultStatus\)

```csharp
ICAMAPIGeometryTreeNode AddLineInCS(TST3DPoint P1, TST3DPoint P2, TST3DMatrix LCS, out TResultStatus ret)
```

#### Parameters

`P1` [TST3DPoint](STTypes.TST3DPoint.md)

`P2` [TST3DPoint](STTypes.TST3DPoint.md)

`LCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

### <a id="CAMAPI_GeomModel_ICamApiGeometryModelSketcher_AddNormalLine_STTypes_TST3DPoint_STTypes_TST3DPoint_CAMAPI_ResultStatus_TResultStatus__"></a> AddNormalLine\(TST3DPoint, TST3DPoint, out TResultStatus\)

```csharp
ICAMAPIGeometryTreeNode AddNormalLine(TST3DPoint Origin, TST3DPoint EndPoint, out TResultStatus ret)
```

#### Parameters

`Origin` [TST3DPoint](STTypes.TST3DPoint.md)

`EndPoint` [TST3DPoint](STTypes.TST3DPoint.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

### <a id="CAMAPI_GeomModel_ICamApiGeometryModelSketcher_AddNormalLineInCS_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DMatrix_CAMAPI_ResultStatus_TResultStatus__"></a> AddNormalLineInCS\(TST3DPoint, TST3DPoint, TST3DMatrix, out TResultStatus\)

```csharp
ICAMAPIGeometryTreeNode AddNormalLineInCS(TST3DPoint Origin, TST3DPoint EndPoint, TST3DMatrix LCS, out TResultStatus ret)
```

#### Parameters

`Origin` [TST3DPoint](STTypes.TST3DPoint.md)

`EndPoint` [TST3DPoint](STTypes.TST3DPoint.md)

`LCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

### <a id="CAMAPI_GeomModel_ICamApiGeometryModelSketcher_AddPoint_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddPoint\(double, double, double, out TResultStatus\)

```csharp
ICAMAPIGeometryTreeNode AddPoint(double X, double Y, double Z, out TResultStatus ret)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Z` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

### <a id="CAMAPI_GeomModel_ICamApiGeometryModelSketcher_AddPointInCS_System_Double_System_Double_System_Double_STTypes_TST3DMatrix_CAMAPI_ResultStatus_TResultStatus__"></a> AddPointInCS\(double, double, double, TST3DMatrix, out TResultStatus\)

```csharp
ICAMAPIGeometryTreeNode AddPointInCS(double X, double Y, double Z, TST3DMatrix LCS, out TResultStatus ret)
```

#### Parameters

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Z` [double](https://learn.microsoft.com/dotnet/api/system.double)

`LCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

### <a id="CAMAPI_GeomModel_ICamApiGeometryModelSketcher_StartPlanarCurve_STTypes_TST3DPoint_STTypes_TST3DMatrix_CAMAPI_ResultStatus_TResultStatus__"></a> StartPlanarCurve\(TST3DPoint, TST3DMatrix, out TResultStatus\)

```csharp
ICamApiPlanarCurveBuilder StartPlanarCurve(TST3DPoint StartPoint, TST3DMatrix LCS, out TResultStatus ret)
```

#### Parameters

`StartPoint` [TST3DPoint](STTypes.TST3DPoint.md)

`LCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiPlanarCurveBuilder](CAMAPI.GeomModel.ICamApiPlanarCurveBuilder.md)

### <a id="CAMAPI_GeomModel_ICamApiGeometryModelSketcher_StartPolyline_CAMAPI_ResultStatus_TResultStatus__"></a> StartPolyline\(out TResultStatus\)

```csharp
ICamApiSpatialCurveBuilder StartPolyline(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiSpatialCurveBuilder](CAMAPI.GeomModel.ICamApiSpatialCurveBuilder.md)

### <a id="CAMAPI_GeomModel_ICamApiGeometryModelSketcher_StartPolylineInCS_STTypes_TST3DMatrix_CAMAPI_ResultStatus_TResultStatus__"></a> StartPolylineInCS\(TST3DMatrix, out TResultStatus\)

```csharp
ICamApiSpatialCurveBuilder StartPolylineInCS(TST3DMatrix LCS, out TResultStatus ret)
```

#### Parameters

`LCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiSpatialCurveBuilder](CAMAPI.GeomModel.ICamApiSpatialCurveBuilder.md)

### <a id="CAMAPI_GeomModel_ICamApiGeometryModelSketcher_StartSpline_CAMAPI_ResultStatus_TResultStatus__"></a> StartSpline\(out TResultStatus\)

```csharp
ICamApiSpatialCurveBuilder StartSpline(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiSpatialCurveBuilder](CAMAPI.GeomModel.ICamApiSpatialCurveBuilder.md)

### <a id="CAMAPI_GeomModel_ICamApiGeometryModelSketcher_StartSplineInCS_STTypes_TST3DMatrix_CAMAPI_ResultStatus_TResultStatus__"></a> StartSplineInCS\(TST3DMatrix, out TResultStatus\)

```csharp
ICamApiSpatialCurveBuilder StartSplineInCS(TST3DMatrix LCS, out TResultStatus ret)
```

#### Parameters

`LCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiSpatialCurveBuilder](CAMAPI.GeomModel.ICamApiSpatialCurveBuilder.md)

