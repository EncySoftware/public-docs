# <a id="CAMAPI_DotnetHelper_CoEdgeHelper"></a> Class CoEdgeHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCoEdge](CAMAPI.SurfaceTypes.ICamApiCoEdge.md)

```csharp
public static class CoEdgeHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CoEdgeHelper](CAMAPI.DotnetHelper.CoEdgeHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CoEdgeHelper_Edge_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiCoEdge__"></a> Edge\(ComWrapper<ICamApiCoEdge\>\)

Underlying edge (3D curve) this co-edge runs along

```csharp
public static ComWrapper<ICamApiEdge> Edge(this ComWrapper<ICamApiCoEdge> coEdgeCom)
```

#### Parameters

`coEdgeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoEdge](CAMAPI.SurfaceTypes.ICamApiCoEdge.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiEdge](CAMAPI.SurfaceTypes.ICamApiEdge.md)\>

### <a id="CAMAPI_DotnetHelper_CoEdgeHelper_Geometry_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiCoEdge__"></a> Geometry\(ComWrapper<ICamApiCoEdge\>\)

Curve, making up this co-edge

```csharp
public static ComWrapper<ICamApiSurfaceCurve> Geometry(this ComWrapper<ICamApiCoEdge> coEdgeCom)
```

#### Parameters

`coEdgeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoEdge](CAMAPI.SurfaceTypes.ICamApiCoEdge.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSurfaceCurve](CAMAPI.CurveTypes.ICamApiSurfaceCurve.md)\>

### <a id="CAMAPI_DotnetHelper_CoEdgeHelper_Orientation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiCoEdge__"></a> Orientation\(ComWrapper<ICamApiCoEdge\>\)

Orientation of the co-edge

```csharp
public static bool Orientation(this ComWrapper<ICamApiCoEdge> coEdgeCom)
```

#### Parameters

`coEdgeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoEdge](CAMAPI.SurfaceTypes.ICamApiCoEdge.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

