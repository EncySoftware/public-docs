# <a id="CAMIPC_SurfaceTypes_ICamIpcCoEdge"></a> Interface ICamIpcCoEdge

Namespace: [CAMIPC.SurfaceTypes](CAMIPC.SurfaceTypes.md)  
Assembly: CAMIPC.SurfaceTypes.dll  

```csharp
[Guid("653BDF28-6C39-4637-B7A3-40250E53C653")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcCoEdge
```

## Properties

### <a id="CAMIPC_SurfaceTypes_ICamIpcCoEdge_Edge"></a> Edge

```csharp
ICamIpcEdge Edge { get; }
```

#### Property Value

 [ICamIpcEdge](CAMIPC.SurfaceTypes.ICamIpcEdge.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcCoEdge_Geometry"></a> Geometry

```csharp
ICamIpcSurfaceCurve Geometry { get; }
```

#### Property Value

 [ICamIpcSurfaceCurve](CAMIPC.CurveTypes.ICamIpcSurfaceCurve.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcCoEdge_Orientation"></a> Orientation

```csharp
bool Orientation { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMIPC_SurfaceTypes_ICamIpcCoEdge_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

