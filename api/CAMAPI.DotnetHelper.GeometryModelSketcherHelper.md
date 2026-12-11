# <a id="CAMAPI_DotnetHelper_GeometryModelSketcherHelper"></a> Class GeometryModelSketcherHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiGeometryModelSketcher](CAMAPI.GeomModel.ICamApiGeometryModelSketcher.md)

```csharp
public static class GeometryModelSketcherHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[GeometryModelSketcherHelper](CAMAPI.DotnetHelper.GeometryModelSketcherHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_GeometryModelSketcherHelper_AddLine_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiGeometryModelSketcher__STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> AddLine\(ComWrapper<ICamApiGeometryModelSketcher\>, TST3DPoint, TST3DPoint\)

Create a line segment in the Job geometry sub-tree

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> AddLine(this ComWrapper<ICamApiGeometryModelSketcher> sketcherCom, TST3DPoint p1, TST3DPoint p2)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryModelSketcher](CAMAPI.GeomModel.ICamApiGeometryModelSketcher.md)\>

`p1` [TST3DPoint](STTypes.TST3DPoint.md)

`p2` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelSketcherHelper_AddLine_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiGeometryModelSketcher__STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DMatrix_"></a> AddLine\(ComWrapper<ICamApiGeometryModelSketcher\>, TST3DPoint, TST3DPoint, TST3DMatrix\)

Create a line segment whose endpoints are given in <code class="paramref">lcs</code>.

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> AddLine(this ComWrapper<ICamApiGeometryModelSketcher> sketcherCom, TST3DPoint p1, TST3DPoint p2, TST3DMatrix lcs)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryModelSketcher](CAMAPI.GeomModel.ICamApiGeometryModelSketcher.md)\>

`p1` [TST3DPoint](STTypes.TST3DPoint.md)

`p2` [TST3DPoint](STTypes.TST3DPoint.md)

`lcs` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelSketcherHelper_AddLine_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiGeometryModelSketcher__STTypes_TST3DPoint_STTypes_TST3DPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CoordinateSystem_ICamApiCoordinateSystem__"></a> AddLine\(ComWrapper<ICamApiGeometryModelSketcher\>, TST3DPoint, TST3DPoint, ComWrapper<ICamApiCoordinateSystem\>\)

Create a line segment whose endpoints are given in the
<code class="paramref">csCom</code> coordinate system.

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> AddLine(this ComWrapper<ICamApiGeometryModelSketcher> sketcherCom, TST3DPoint p1, TST3DPoint p2, ComWrapper<ICamApiCoordinateSystem> csCom)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryModelSketcher](CAMAPI.GeomModel.ICamApiGeometryModelSketcher.md)\>

`p1` [TST3DPoint](STTypes.TST3DPoint.md)

`p2` [TST3DPoint](STTypes.TST3DPoint.md)

`csCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiCoordinateSystem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelSketcherHelper_AddNormalLine_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiGeometryModelSketcher__STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> AddNormalLine\(ComWrapper<ICamApiGeometryModelSketcher\>, TST3DPoint, TST3DPoint\)

Create a "normal line" (anchored at <code class="paramref">origin</code>, ending at
<code class="paramref">endPoint</code>) in the Job geometry sub-tree

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> AddNormalLine(this ComWrapper<ICamApiGeometryModelSketcher> sketcherCom, TST3DPoint origin, TST3DPoint endPoint)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryModelSketcher](CAMAPI.GeomModel.ICamApiGeometryModelSketcher.md)\>

`origin` [TST3DPoint](STTypes.TST3DPoint.md)

`endPoint` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelSketcherHelper_AddNormalLine_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiGeometryModelSketcher__STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DMatrix_"></a> AddNormalLine\(ComWrapper<ICamApiGeometryModelSketcher\>, TST3DPoint, TST3DPoint, TST3DMatrix\)

Create a "normal line" whose points are given in <code class="paramref">lcs</code>.

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> AddNormalLine(this ComWrapper<ICamApiGeometryModelSketcher> sketcherCom, TST3DPoint origin, TST3DPoint endPoint, TST3DMatrix lcs)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryModelSketcher](CAMAPI.GeomModel.ICamApiGeometryModelSketcher.md)\>

`origin` [TST3DPoint](STTypes.TST3DPoint.md)

`endPoint` [TST3DPoint](STTypes.TST3DPoint.md)

`lcs` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelSketcherHelper_AddNormalLine_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiGeometryModelSketcher__STTypes_TST3DPoint_STTypes_TST3DPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CoordinateSystem_ICamApiCoordinateSystem__"></a> AddNormalLine\(ComWrapper<ICamApiGeometryModelSketcher\>, TST3DPoint, TST3DPoint, ComWrapper<ICamApiCoordinateSystem\>\)

Create a "normal line" whose points are given in the
<code class="paramref">csCom</code> coordinate system.

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> AddNormalLine(this ComWrapper<ICamApiGeometryModelSketcher> sketcherCom, TST3DPoint origin, TST3DPoint endPoint, ComWrapper<ICamApiCoordinateSystem> csCom)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryModelSketcher](CAMAPI.GeomModel.ICamApiGeometryModelSketcher.md)\>

`origin` [TST3DPoint](STTypes.TST3DPoint.md)

`endPoint` [TST3DPoint](STTypes.TST3DPoint.md)

`csCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiCoordinateSystem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelSketcherHelper_AddPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiGeometryModelSketcher__System_Double_System_Double_System_Double_"></a> AddPoint\(ComWrapper<ICamApiGeometryModelSketcher\>, double, double, double\)

Create a point in the Job geometry sub-tree

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> AddPoint(this ComWrapper<ICamApiGeometryModelSketcher> sketcherCom, double x, double y, double z)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryModelSketcher](CAMAPI.GeomModel.ICamApiGeometryModelSketcher.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`z` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelSketcherHelper_AddPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiGeometryModelSketcher__System_Double_System_Double_System_Double_STTypes_TST3DMatrix_"></a> AddPoint\(ComWrapper<ICamApiGeometryModelSketcher\>, double, double, double, TST3DMatrix\)

Create a point whose coordinates are given in <code class="paramref">lcs</code>.

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> AddPoint(this ComWrapper<ICamApiGeometryModelSketcher> sketcherCom, double x, double y, double z, TST3DMatrix lcs)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryModelSketcher](CAMAPI.GeomModel.ICamApiGeometryModelSketcher.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`z` [double](https://learn.microsoft.com/dotnet/api/system.double)

`lcs` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelSketcherHelper_AddPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiGeometryModelSketcher__System_Double_System_Double_System_Double_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CoordinateSystem_ICamApiCoordinateSystem__"></a> AddPoint\(ComWrapper<ICamApiGeometryModelSketcher\>, double, double, double, ComWrapper<ICamApiCoordinateSystem\>\)

Create a point whose coordinates are given in the <code class="paramref">csCom</code>
coordinate system.

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> AddPoint(this ComWrapper<ICamApiGeometryModelSketcher> sketcherCom, double x, double y, double z, ComWrapper<ICamApiCoordinateSystem> csCom)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryModelSketcher](CAMAPI.GeomModel.ICamApiGeometryModelSketcher.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`z` [double](https://learn.microsoft.com/dotnet/api/system.double)

`csCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiCoordinateSystem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelSketcherHelper_GetTargetCS_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiGeometryModelSketcher__"></a> GetTargetCS\(ComWrapper<ICamApiGeometryModelSketcher\>\)

Coordinate system that plain AddPoint / AddLine / AddNormalLine /
StartPolyline / StartSpline interpret their coordinates in. Identity by
default (coordinates are Global).

```csharp
public static TST3DMatrix GetTargetCS(this ComWrapper<ICamApiGeometryModelSketcher> sketcherCom)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryModelSketcher](CAMAPI.GeomModel.ICamApiGeometryModelSketcher.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_GeometryModelSketcherHelper_SetTargetCS_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiGeometryModelSketcher__STTypes_TST3DMatrix_"></a> SetTargetCS\(ComWrapper<ICamApiGeometryModelSketcher\>, TST3DMatrix\)

Set the coordinate system that plain AddPoint / AddLine / ... interpret
their coordinates in, as a raw world matrix.

```csharp
public static void SetTargetCS(this ComWrapper<ICamApiGeometryModelSketcher> sketcherCom, TST3DMatrix targetCs)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryModelSketcher](CAMAPI.GeomModel.ICamApiGeometryModelSketcher.md)\>

`targetCs` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_GeometryModelSketcherHelper_SetTargetCS_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiGeometryModelSketcher__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CoordinateSystem_ICamApiCoordinateSystem__"></a> SetTargetCS\(ComWrapper<ICamApiGeometryModelSketcher\>, ComWrapper<ICamApiCoordinateSystem\>\)

Set the target coordinate system from a coordinate-system object; all
subsequent plain AddPoint / AddLine / ... place geometry in it.

```csharp
public static void SetTargetCS(this ComWrapper<ICamApiGeometryModelSketcher> sketcherCom, ComWrapper<ICamApiCoordinateSystem> csCom)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryModelSketcher](CAMAPI.GeomModel.ICamApiGeometryModelSketcher.md)\>

`csCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiCoordinateSystem.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelSketcherHelper_StartPlanarCurve_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiGeometryModelSketcher__STTypes_TST3DPoint_STTypes_TST3DMatrix_"></a> StartPlanarCurve\(ComWrapper<ICamApiGeometryModelSketcher\>, TST3DPoint, TST3DMatrix\)

Begin building a planar curve of line segments and arcs at
<code class="paramref">startPoint</code>, given in <code class="paramref">lcs</code>
([Identity()](CAMAPI.DotnetHelper.MatrixHelper.md#CAMAPI_DotnetHelper_MatrixHelper_Identity) for Global). Append segments on the
returned builder then call [Finish(ComWrapper\<ICamApiPlanarCurveBuilder\>)](CAMAPI.DotnetHelper.PlanarCurveBuilderHelper.md#CAMAPI_DotnetHelper_PlanarCurveBuilderHelper_Finish_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPlanarCurveBuilder__) to commit.

```csharp
public static ComWrapper<ICamApiPlanarCurveBuilder> StartPlanarCurve(this ComWrapper<ICamApiGeometryModelSketcher> sketcherCom, TST3DPoint startPoint, TST3DMatrix lcs)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryModelSketcher](CAMAPI.GeomModel.ICamApiGeometryModelSketcher.md)\>

`startPoint` [TST3DPoint](STTypes.TST3DPoint.md)

`lcs` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPlanarCurveBuilder](CAMAPI.GeomModel.ICamApiPlanarCurveBuilder.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelSketcherHelper_StartPlanarCurve_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiGeometryModelSketcher__STTypes_TST3DPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CoordinateSystem_ICamApiCoordinateSystem__"></a> StartPlanarCurve\(ComWrapper<ICamApiGeometryModelSketcher\>, TST3DPoint, ComWrapper<ICamApiCoordinateSystem\>\)

Begin building a planar curve whose points are given in the
<code class="paramref">csCom</code> coordinate system.

```csharp
public static ComWrapper<ICamApiPlanarCurveBuilder> StartPlanarCurve(this ComWrapper<ICamApiGeometryModelSketcher> sketcherCom, TST3DPoint startPoint, ComWrapper<ICamApiCoordinateSystem> csCom)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryModelSketcher](CAMAPI.GeomModel.ICamApiGeometryModelSketcher.md)\>

`startPoint` [TST3DPoint](STTypes.TST3DPoint.md)

`csCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiCoordinateSystem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPlanarCurveBuilder](CAMAPI.GeomModel.ICamApiPlanarCurveBuilder.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelSketcherHelper_StartPolyline_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiGeometryModelSketcher__"></a> StartPolyline\(ComWrapper<ICamApiGeometryModelSketcher\>\)

Begin building a polyline. Append knots on the returned builder then
call [Finish(ComWrapper\<ICamApiSpatialCurveBuilder\>)](CAMAPI.DotnetHelper.SpatialCurveBuilderHelper.md#CAMAPI_DotnetHelper_SpatialCurveBuilderHelper_Finish_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiSpatialCurveBuilder__) to commit.

```csharp
public static ComWrapper<ICamApiSpatialCurveBuilder> StartPolyline(this ComWrapper<ICamApiGeometryModelSketcher> sketcherCom)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryModelSketcher](CAMAPI.GeomModel.ICamApiGeometryModelSketcher.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSpatialCurveBuilder](CAMAPI.GeomModel.ICamApiSpatialCurveBuilder.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelSketcherHelper_StartPolyline_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiGeometryModelSketcher__STTypes_TST3DMatrix_"></a> StartPolyline\(ComWrapper<ICamApiGeometryModelSketcher\>, TST3DMatrix\)

Begin building a polyline whose knots are given in <code class="paramref">lcs</code>.

```csharp
public static ComWrapper<ICamApiSpatialCurveBuilder> StartPolyline(this ComWrapper<ICamApiGeometryModelSketcher> sketcherCom, TST3DMatrix lcs)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryModelSketcher](CAMAPI.GeomModel.ICamApiGeometryModelSketcher.md)\>

`lcs` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSpatialCurveBuilder](CAMAPI.GeomModel.ICamApiSpatialCurveBuilder.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelSketcherHelper_StartPolyline_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiGeometryModelSketcher__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CoordinateSystem_ICamApiCoordinateSystem__"></a> StartPolyline\(ComWrapper<ICamApiGeometryModelSketcher\>, ComWrapper<ICamApiCoordinateSystem\>\)

Begin building a polyline whose knots are given in the
<code class="paramref">csCom</code> coordinate system.

```csharp
public static ComWrapper<ICamApiSpatialCurveBuilder> StartPolyline(this ComWrapper<ICamApiGeometryModelSketcher> sketcherCom, ComWrapper<ICamApiCoordinateSystem> csCom)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryModelSketcher](CAMAPI.GeomModel.ICamApiGeometryModelSketcher.md)\>

`csCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiCoordinateSystem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSpatialCurveBuilder](CAMAPI.GeomModel.ICamApiSpatialCurveBuilder.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelSketcherHelper_StartSpline_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiGeometryModelSketcher__"></a> StartSpline\(ComWrapper<ICamApiGeometryModelSketcher\>\)

Begin building a smooth spline. Append knots on the returned builder
then call [Finish(ComWrapper\<ICamApiSpatialCurveBuilder\>)](CAMAPI.DotnetHelper.SpatialCurveBuilderHelper.md#CAMAPI_DotnetHelper_SpatialCurveBuilderHelper_Finish_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiSpatialCurveBuilder__) to commit.

```csharp
public static ComWrapper<ICamApiSpatialCurveBuilder> StartSpline(this ComWrapper<ICamApiGeometryModelSketcher> sketcherCom)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryModelSketcher](CAMAPI.GeomModel.ICamApiGeometryModelSketcher.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSpatialCurveBuilder](CAMAPI.GeomModel.ICamApiSpatialCurveBuilder.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelSketcherHelper_StartSpline_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiGeometryModelSketcher__STTypes_TST3DMatrix_"></a> StartSpline\(ComWrapper<ICamApiGeometryModelSketcher\>, TST3DMatrix\)

Begin building a smooth spline whose knots are given in <code class="paramref">lcs</code>.

```csharp
public static ComWrapper<ICamApiSpatialCurveBuilder> StartSpline(this ComWrapper<ICamApiGeometryModelSketcher> sketcherCom, TST3DMatrix lcs)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryModelSketcher](CAMAPI.GeomModel.ICamApiGeometryModelSketcher.md)\>

`lcs` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSpatialCurveBuilder](CAMAPI.GeomModel.ICamApiSpatialCurveBuilder.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryModelSketcherHelper_StartSpline_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiGeometryModelSketcher__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CoordinateSystem_ICamApiCoordinateSystem__"></a> StartSpline\(ComWrapper<ICamApiGeometryModelSketcher\>, ComWrapper<ICamApiCoordinateSystem\>\)

Begin building a smooth spline whose knots are given in the
<code class="paramref">csCom</code> coordinate system.

```csharp
public static ComWrapper<ICamApiSpatialCurveBuilder> StartSpline(this ComWrapper<ICamApiGeometryModelSketcher> sketcherCom, ComWrapper<ICamApiCoordinateSystem> csCom)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryModelSketcher](CAMAPI.GeomModel.ICamApiGeometryModelSketcher.md)\>

`csCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiCoordinateSystem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSpatialCurveBuilder](CAMAPI.GeomModel.ICamApiSpatialCurveBuilder.md)\>

