# <a id="CAMAPI_DotnetHelper_SpatialCurveBuilderHelper"></a> Class SpatialCurveBuilderHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiSpatialCurveBuilder](CAMAPI.GeomModel.ICamApiSpatialCurveBuilder.md)

```csharp
public static class SpatialCurveBuilderHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SpatialCurveBuilderHelper](CAMAPI.DotnetHelper.SpatialCurveBuilderHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_SpatialCurveBuilderHelper_AddKnot_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiSpatialCurveBuilder__STTypes_TST3DPoint_"></a> AddKnot\(ComWrapper<ICamApiSpatialCurveBuilder\>, TST3DPoint\)

Append a knot point to the in-progress curve

```csharp
public static void AddKnot(this ComWrapper<ICamApiSpatialCurveBuilder> builderCom, TST3DPoint p)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSpatialCurveBuilder](CAMAPI.GeomModel.ICamApiSpatialCurveBuilder.md)\>

`p` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_SpatialCurveBuilderHelper_Finish_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiSpatialCurveBuilder__"></a> Finish\(ComWrapper<ICamApiSpatialCurveBuilder\>\)

Commit accumulated knots and insert the curve into the geometry tree.
After a successful call the builder is exhausted.

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> Finish(this ComWrapper<ICamApiSpatialCurveBuilder> builderCom)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSpatialCurveBuilder](CAMAPI.GeomModel.ICamApiSpatialCurveBuilder.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_SpatialCurveBuilderHelper_TryAddKnot_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiSpatialCurveBuilder__STTypes_TST3DPoint_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddKnot\(ComWrapper<ICamApiSpatialCurveBuilder\>, TST3DPoint, out TResultStatus\)

Variant of [AddKnot(ComWrapper\<ICamApiSpatialCurveBuilder\>, TST3DPoint)](CAMAPI.DotnetHelper.SpatialCurveBuilderHelper.md#CAMAPI_DotnetHelper_SpatialCurveBuilderHelper_AddKnot_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiSpatialCurveBuilder__STTypes_TST3DPoint_) that returns the raw [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)
instead of throwing, for callers that want to inspect error codes directly.

```csharp
public static void TryAddKnot(this ComWrapper<ICamApiSpatialCurveBuilder> builderCom, TST3DPoint p, out TResultStatus status)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSpatialCurveBuilder](CAMAPI.GeomModel.ICamApiSpatialCurveBuilder.md)\>

`p` [TST3DPoint](STTypes.TST3DPoint.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_DotnetHelper_SpatialCurveBuilderHelper_TryFinish_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiSpatialCurveBuilder__CAMAPI_ResultStatus_TResultStatus__"></a> TryFinish\(ComWrapper<ICamApiSpatialCurveBuilder\>, out TResultStatus\)

Variant of [Finish(ComWrapper\<ICamApiSpatialCurveBuilder\>)](CAMAPI.DotnetHelper.SpatialCurveBuilderHelper.md#CAMAPI_DotnetHelper_SpatialCurveBuilderHelper_Finish_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiSpatialCurveBuilder__) that returns the raw [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)
instead of throwing, for callers that want to inspect error codes directly.

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> TryFinish(this ComWrapper<ICamApiSpatialCurveBuilder> builderCom, out TResultStatus status)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSpatialCurveBuilder](CAMAPI.GeomModel.ICamApiSpatialCurveBuilder.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

