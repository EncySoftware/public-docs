# <a id="CAMIPC_DotnetHelper_PlanarCurveBuilderHelper"></a> Class PlanarCurveBuilderHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcPlanarCurveBuilder](CAMIPC.GeomModel.ICamIpcPlanarCurveBuilder.md)

```csharp
public static class PlanarCurveBuilderHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PlanarCurveBuilderHelper](CAMIPC.DotnetHelper.PlanarCurveBuilderHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_PlanarCurveBuilderHelper_AddCircle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcPlanarCurveBuilder__STTypes_TST2DPoint_System_Boolean_"></a> AddCircle\(ComWrapper<ICamIpcPlanarCurveBuilder\>, TST2DPoint, bool\)

Append a full circle around <code class="paramref">center</code> from the current point back to it,
counterclockwise around Z of the builder coordinate system when <code class="paramref">counterClockwise</code> is true

```csharp
public static void AddCircle(this ComWrapper<ICamIpcPlanarCurveBuilder> builderCom, TST2DPoint center, bool counterClockwise)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPlanarCurveBuilder](CAMIPC.GeomModel.ICamIpcPlanarCurveBuilder.md)\>

`center` [TST2DPoint](STTypes.TST2DPoint.md)

`counterClockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PlanarCurveBuilderHelper_ArcTo_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcPlanarCurveBuilder__STTypes_TST2DPoint_STTypes_TST2DPoint_System_Boolean_"></a> ArcTo\(ComWrapper<ICamIpcPlanarCurveBuilder\>, TST2DPoint, TST2DPoint, bool\)

Append a circular arc from the current point to <code class="paramref">endPoint</code> around
<code class="paramref">center</code>, counterclockwise around Z of the builder coordinate system
when <code class="paramref">counterClockwise</code> is true

```csharp
public static void ArcTo(this ComWrapper<ICamIpcPlanarCurveBuilder> builderCom, TST2DPoint endPoint, TST2DPoint center, bool counterClockwise)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPlanarCurveBuilder](CAMIPC.GeomModel.ICamIpcPlanarCurveBuilder.md)\>

`endPoint` [TST2DPoint](STTypes.TST2DPoint.md)

`center` [TST2DPoint](STTypes.TST2DPoint.md)

`counterClockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PlanarCurveBuilderHelper_Finish_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcPlanarCurveBuilder__"></a> Finish\(ComWrapper<ICamIpcPlanarCurveBuilder\>\)

Commit the segments and insert the curve into the geometry tree.
After a successful call the builder is exhausted.

```csharp
public static ComWrapper<ICamIpcGeometryTreeNode> Finish(this ComWrapper<ICamIpcPlanarCurveBuilder> builderCom)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPlanarCurveBuilder](CAMIPC.GeomModel.ICamIpcPlanarCurveBuilder.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

### <a id="CAMIPC_DotnetHelper_PlanarCurveBuilderHelper_LineTo_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcPlanarCurveBuilder__STTypes_TST2DPoint_"></a> LineTo\(ComWrapper<ICamIpcPlanarCurveBuilder\>, TST2DPoint\)

Append a line segment from the current point to <code class="paramref">endPoint</code>

```csharp
public static void LineTo(this ComWrapper<ICamIpcPlanarCurveBuilder> builderCom, TST2DPoint endPoint)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPlanarCurveBuilder](CAMIPC.GeomModel.ICamIpcPlanarCurveBuilder.md)\>

`endPoint` [TST2DPoint](STTypes.TST2DPoint.md)

