# <a id="CAMAPI_DotnetHelper_PlanarCurveBuilderHelper"></a> Class PlanarCurveBuilderHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiPlanarCurveBuilder](CAMAPI.GeomModel.ICamApiPlanarCurveBuilder.md)

```csharp
public static class PlanarCurveBuilderHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PlanarCurveBuilderHelper](CAMAPI.DotnetHelper.PlanarCurveBuilderHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_PlanarCurveBuilderHelper_AddCircle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPlanarCurveBuilder__STTypes_TST2DPoint_System_Boolean_"></a> AddCircle\(ComWrapper<ICamApiPlanarCurveBuilder\>, TST2DPoint, bool\)

Append a full circle around <code class="paramref">center</code> from the current point back to it,
counterclockwise around Z of the builder coordinate system when <code class="paramref">counterClockwise</code> is true

```csharp
public static void AddCircle(this ComWrapper<ICamApiPlanarCurveBuilder> builderCom, TST2DPoint center, bool counterClockwise)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPlanarCurveBuilder](CAMAPI.GeomModel.ICamApiPlanarCurveBuilder.md)\>

`center` [TST2DPoint](STTypes.TST2DPoint.md)

`counterClockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PlanarCurveBuilderHelper_ArcTo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPlanarCurveBuilder__STTypes_TST2DPoint_STTypes_TST2DPoint_System_Boolean_"></a> ArcTo\(ComWrapper<ICamApiPlanarCurveBuilder\>, TST2DPoint, TST2DPoint, bool\)

Append a circular arc from the current point to <code class="paramref">endPoint</code> around
<code class="paramref">center</code>, counterclockwise around Z of the builder coordinate system
when <code class="paramref">counterClockwise</code> is true

```csharp
public static void ArcTo(this ComWrapper<ICamApiPlanarCurveBuilder> builderCom, TST2DPoint endPoint, TST2DPoint center, bool counterClockwise)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPlanarCurveBuilder](CAMAPI.GeomModel.ICamApiPlanarCurveBuilder.md)\>

`endPoint` [TST2DPoint](STTypes.TST2DPoint.md)

`center` [TST2DPoint](STTypes.TST2DPoint.md)

`counterClockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PlanarCurveBuilderHelper_Finish_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPlanarCurveBuilder__"></a> Finish\(ComWrapper<ICamApiPlanarCurveBuilder\>\)

Commit the segments and insert the curve into the geometry tree.
After a successful call the builder is exhausted.

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> Finish(this ComWrapper<ICamApiPlanarCurveBuilder> builderCom)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPlanarCurveBuilder](CAMAPI.GeomModel.ICamApiPlanarCurveBuilder.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_PlanarCurveBuilderHelper_LineTo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPlanarCurveBuilder__STTypes_TST2DPoint_"></a> LineTo\(ComWrapper<ICamApiPlanarCurveBuilder\>, TST2DPoint\)

Append a line segment from the current point to <code class="paramref">endPoint</code>

```csharp
public static void LineTo(this ComWrapper<ICamApiPlanarCurveBuilder> builderCom, TST2DPoint endPoint)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPlanarCurveBuilder](CAMAPI.GeomModel.ICamApiPlanarCurveBuilder.md)\>

`endPoint` [TST2DPoint](STTypes.TST2DPoint.md)

### <a id="CAMAPI_DotnetHelper_PlanarCurveBuilderHelper_TryAddCircle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPlanarCurveBuilder__STTypes_TST2DPoint_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TryAddCircle\(ComWrapper<ICamApiPlanarCurveBuilder\>, TST2DPoint, bool, out TResultStatus\)

Variant of [AddCircle(ComWrapper\<ICamApiPlanarCurveBuilder\>, TST2DPoint, bool)](CAMAPI.DotnetHelper.PlanarCurveBuilderHelper.md#CAMAPI_DotnetHelper_PlanarCurveBuilderHelper_AddCircle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPlanarCurveBuilder__STTypes_TST2DPoint_System_Boolean_) that returns the raw [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)
instead of throwing

```csharp
public static void TryAddCircle(this ComWrapper<ICamApiPlanarCurveBuilder> builderCom, TST2DPoint center, bool counterClockwise, out TResultStatus status)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPlanarCurveBuilder](CAMAPI.GeomModel.ICamApiPlanarCurveBuilder.md)\>

`center` [TST2DPoint](STTypes.TST2DPoint.md)

`counterClockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_DotnetHelper_PlanarCurveBuilderHelper_TryArcTo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPlanarCurveBuilder__STTypes_TST2DPoint_STTypes_TST2DPoint_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TryArcTo\(ComWrapper<ICamApiPlanarCurveBuilder\>, TST2DPoint, TST2DPoint, bool, out TResultStatus\)

Variant of [ArcTo(ComWrapper\<ICamApiPlanarCurveBuilder\>, TST2DPoint, TST2DPoint, bool)](CAMAPI.DotnetHelper.PlanarCurveBuilderHelper.md#CAMAPI_DotnetHelper_PlanarCurveBuilderHelper_ArcTo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPlanarCurveBuilder__STTypes_TST2DPoint_STTypes_TST2DPoint_System_Boolean_) that returns the raw [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)
instead of throwing

```csharp
public static void TryArcTo(this ComWrapper<ICamApiPlanarCurveBuilder> builderCom, TST2DPoint endPoint, TST2DPoint center, bool counterClockwise, out TResultStatus status)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPlanarCurveBuilder](CAMAPI.GeomModel.ICamApiPlanarCurveBuilder.md)\>

`endPoint` [TST2DPoint](STTypes.TST2DPoint.md)

`center` [TST2DPoint](STTypes.TST2DPoint.md)

`counterClockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_DotnetHelper_PlanarCurveBuilderHelper_TryFinish_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPlanarCurveBuilder__CAMAPI_ResultStatus_TResultStatus__"></a> TryFinish\(ComWrapper<ICamApiPlanarCurveBuilder\>, out TResultStatus\)

Variant of [Finish(ComWrapper\<ICamApiPlanarCurveBuilder\>)](CAMAPI.DotnetHelper.PlanarCurveBuilderHelper.md#CAMAPI_DotnetHelper_PlanarCurveBuilderHelper_Finish_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPlanarCurveBuilder__) that returns the raw [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)
instead of throwing

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> TryFinish(this ComWrapper<ICamApiPlanarCurveBuilder> builderCom, out TResultStatus status)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPlanarCurveBuilder](CAMAPI.GeomModel.ICamApiPlanarCurveBuilder.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_PlanarCurveBuilderHelper_TryLineTo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPlanarCurveBuilder__STTypes_TST2DPoint_CAMAPI_ResultStatus_TResultStatus__"></a> TryLineTo\(ComWrapper<ICamApiPlanarCurveBuilder\>, TST2DPoint, out TResultStatus\)

Variant of [LineTo(ComWrapper\<ICamApiPlanarCurveBuilder\>, TST2DPoint)](CAMAPI.DotnetHelper.PlanarCurveBuilderHelper.md#CAMAPI_DotnetHelper_PlanarCurveBuilderHelper_LineTo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPlanarCurveBuilder__STTypes_TST2DPoint_) that returns the raw [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)
instead of throwing

```csharp
public static void TryLineTo(this ComWrapper<ICamApiPlanarCurveBuilder> builderCom, TST2DPoint endPoint, out TResultStatus status)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPlanarCurveBuilder](CAMAPI.GeomModel.ICamApiPlanarCurveBuilder.md)\>

`endPoint` [TST2DPoint](STTypes.TST2DPoint.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

