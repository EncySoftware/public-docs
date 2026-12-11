# <a id="CAMIPC_DotnetHelper_GeometryModelSketcherHelper"></a> Class GeometryModelSketcherHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcGeometryModelSketcher](CAMIPC.GeomModel.ICamIpcGeometryModelSketcher.md)

```csharp
public static class GeometryModelSketcherHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[GeometryModelSketcherHelper](CAMIPC.DotnetHelper.GeometryModelSketcherHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_GeometryModelSketcherHelper_AddLine_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryModelSketcher__STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> AddLine\(ComWrapper<ICamIpcGeometryModelSketcher\>, TST3DPoint, TST3DPoint\)

Create a line segment in the Job geometry sub-tree

```csharp
public static ComWrapper<ICamIpcGeometryTreeNode> AddLine(this ComWrapper<ICamIpcGeometryModelSketcher> sketcherCom, TST3DPoint p1, TST3DPoint p2)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryModelSketcher](CAMIPC.GeomModel.ICamIpcGeometryModelSketcher.md)\>

`p1` [TST3DPoint](STTypes.TST3DPoint.md)

`p2` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

### <a id="CAMIPC_DotnetHelper_GeometryModelSketcherHelper_AddNormalLine_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryModelSketcher__STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> AddNormalLine\(ComWrapper<ICamIpcGeometryModelSketcher\>, TST3DPoint, TST3DPoint\)

Create a "normal line" (anchored at <code class="paramref">origin</code>, ending at
<code class="paramref">endPoint</code>) in the Job geometry sub-tree

```csharp
public static ComWrapper<ICamIpcGeometryTreeNode> AddNormalLine(this ComWrapper<ICamIpcGeometryModelSketcher> sketcherCom, TST3DPoint origin, TST3DPoint endPoint)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryModelSketcher](CAMIPC.GeomModel.ICamIpcGeometryModelSketcher.md)\>

`origin` [TST3DPoint](STTypes.TST3DPoint.md)

`endPoint` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

### <a id="CAMIPC_DotnetHelper_GeometryModelSketcherHelper_AddPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryModelSketcher__System_Double_System_Double_System_Double_"></a> AddPoint\(ComWrapper<ICamIpcGeometryModelSketcher\>, double, double, double\)

Create a point in the Job geometry sub-tree

```csharp
public static ComWrapper<ICamIpcGeometryTreeNode> AddPoint(this ComWrapper<ICamIpcGeometryModelSketcher> sketcherCom, double x, double y, double z)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryModelSketcher](CAMIPC.GeomModel.ICamIpcGeometryModelSketcher.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`z` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

### <a id="CAMIPC_DotnetHelper_GeometryModelSketcherHelper_StartPlanarCurve_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryModelSketcher__STTypes_TST3DPoint_STTypes_TST3DMatrix_"></a> StartPlanarCurve\(ComWrapper<ICamIpcGeometryModelSketcher\>, TST3DPoint, TST3DMatrix\)

Begin building a planar curve of line segments and arcs at
<code class="paramref">startPoint</code>, given in <code class="paramref">lcs</code> (the identity
matrix for Global). Append segments on the returned builder then call
[Finish(ComWrapper\<ICamIpcPlanarCurveBuilder\>)](CAMIPC.DotnetHelper.PlanarCurveBuilderHelper.md#CAMIPC_DotnetHelper_PlanarCurveBuilderHelper_Finish_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcPlanarCurveBuilder__) to commit.

```csharp
public static ComWrapper<ICamIpcPlanarCurveBuilder> StartPlanarCurve(this ComWrapper<ICamIpcGeometryModelSketcher> sketcherCom, TST3DPoint startPoint, TST3DMatrix lcs)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryModelSketcher](CAMIPC.GeomModel.ICamIpcGeometryModelSketcher.md)\>

`startPoint` [TST3DPoint](STTypes.TST3DPoint.md)

`lcs` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPlanarCurveBuilder](CAMIPC.GeomModel.ICamIpcPlanarCurveBuilder.md)\>

### <a id="CAMIPC_DotnetHelper_GeometryModelSketcherHelper_StartPolyline_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryModelSketcher__"></a> StartPolyline\(ComWrapper<ICamIpcGeometryModelSketcher\>\)

Begin building a polyline. Append knots on the returned builder then
call [Finish(ComWrapper\<ICamIpcSpatialCurveBuilder\>)](CAMIPC.DotnetHelper.SpatialCurveBuilderHelper.md#CAMIPC_DotnetHelper_SpatialCurveBuilderHelper_Finish_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcSpatialCurveBuilder__) to commit.

```csharp
public static ComWrapper<ICamIpcSpatialCurveBuilder> StartPolyline(this ComWrapper<ICamIpcGeometryModelSketcher> sketcherCom)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryModelSketcher](CAMIPC.GeomModel.ICamIpcGeometryModelSketcher.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSpatialCurveBuilder](CAMIPC.GeomModel.ICamIpcSpatialCurveBuilder.md)\>

### <a id="CAMIPC_DotnetHelper_GeometryModelSketcherHelper_StartSpline_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryModelSketcher__"></a> StartSpline\(ComWrapper<ICamIpcGeometryModelSketcher\>\)

Begin building a smooth spline. Append knots on the returned builder
then call [Finish(ComWrapper\<ICamIpcSpatialCurveBuilder\>)](CAMIPC.DotnetHelper.SpatialCurveBuilderHelper.md#CAMIPC_DotnetHelper_SpatialCurveBuilderHelper_Finish_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcSpatialCurveBuilder__) to commit.

```csharp
public static ComWrapper<ICamIpcSpatialCurveBuilder> StartSpline(this ComWrapper<ICamIpcGeometryModelSketcher> sketcherCom)
```

#### Parameters

`sketcherCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryModelSketcher](CAMIPC.GeomModel.ICamIpcGeometryModelSketcher.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSpatialCurveBuilder](CAMIPC.GeomModel.ICamIpcSpatialCurveBuilder.md)\>

