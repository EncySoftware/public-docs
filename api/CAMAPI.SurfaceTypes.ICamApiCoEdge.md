# <a id="CAMAPI_SurfaceTypes_ICamApiCoEdge"></a> Interface ICamApiCoEdge

Namespace: [CAMAPI.SurfaceTypes](CAMAPI.SurfaceTypes.md)  
Assembly: CAMAPI.SurfaceTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("A5712001-309A-4A6F-B6DF-BD788679AD66")]
public interface ICamApiCoEdge
```

## Properties

### <a id="CAMAPI_SurfaceTypes_ICamApiCoEdge_Edge"></a> Edge

```csharp
ICamApiEdge Edge { get; }
```

#### Property Value

 [ICamApiEdge](CAMAPI.SurfaceTypes.ICamApiEdge.md)

### <a id="CAMAPI_SurfaceTypes_ICamApiCoEdge_Geometry"></a> Geometry

```csharp
ICamApiSurfaceCurve Geometry { get; }
```

#### Property Value

 [ICamApiSurfaceCurve](CAMAPI.CurveTypes.ICamApiSurfaceCurve.md)

### <a id="CAMAPI_SurfaceTypes_ICamApiCoEdge_Orientation"></a> Orientation

```csharp
bool Orientation { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

