# <a id="CAMIPC_DotnetHelper_CoEdgeHelper"></a> Class CoEdgeHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcCoEdge](CAMIPC.SurfaceTypes.ICamIpcCoEdge.md)

```csharp
public static class CoEdgeHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CoEdgeHelper](CAMIPC.DotnetHelper.CoEdgeHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_CoEdgeHelper_Edge_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcCoEdge__"></a> Edge\(ComWrapper<ICamIpcCoEdge\>\)

Underlying edge (3D curve) this co-edge runs along

```csharp
public static ComWrapper<ICamIpcEdge> Edge(this ComWrapper<ICamIpcCoEdge> coEdgeCom)
```

#### Parameters

`coEdgeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCoEdge](CAMIPC.SurfaceTypes.ICamIpcCoEdge.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEdge](CAMIPC.SurfaceTypes.ICamIpcEdge.md)\>

### <a id="CAMIPC_DotnetHelper_CoEdgeHelper_Orientation_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcCoEdge__"></a> Orientation\(ComWrapper<ICamIpcCoEdge\>\)

Orientation of the co-edge

```csharp
public static bool Orientation(this ComWrapper<ICamIpcCoEdge> coEdgeCom)
```

#### Parameters

`coEdgeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCoEdge](CAMIPC.SurfaceTypes.ICamIpcCoEdge.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

