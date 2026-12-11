# <a id="CAMIPC_DotnetHelper_SpatialCurveBuilderHelper"></a> Class SpatialCurveBuilderHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcSpatialCurveBuilder](CAMIPC.GeomModel.ICamIpcSpatialCurveBuilder.md)

```csharp
public static class SpatialCurveBuilderHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SpatialCurveBuilderHelper](CAMIPC.DotnetHelper.SpatialCurveBuilderHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_SpatialCurveBuilderHelper_AddKnot_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcSpatialCurveBuilder__STTypes_TST3DPoint_"></a> AddKnot\(ComWrapper<ICamIpcSpatialCurveBuilder\>, TST3DPoint\)

Append a knot point to the in-progress curve

```csharp
public static void AddKnot(this ComWrapper<ICamIpcSpatialCurveBuilder> builderCom, TST3DPoint p)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSpatialCurveBuilder](CAMIPC.GeomModel.ICamIpcSpatialCurveBuilder.md)\>

`p` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_SpatialCurveBuilderHelper_Finish_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcSpatialCurveBuilder__"></a> Finish\(ComWrapper<ICamIpcSpatialCurveBuilder\>\)

Commit accumulated knots and insert the curve into the geometry tree.
After a successful call the builder is exhausted.

```csharp
public static ComWrapper<ICamIpcGeometryTreeNode> Finish(this ComWrapper<ICamIpcSpatialCurveBuilder> builderCom)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSpatialCurveBuilder](CAMIPC.GeomModel.ICamIpcSpatialCurveBuilder.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

