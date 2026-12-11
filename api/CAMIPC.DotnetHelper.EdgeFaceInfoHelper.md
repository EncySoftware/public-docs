# <a id="CAMIPC_DotnetHelper_EdgeFaceInfoHelper"></a> Class EdgeFaceInfoHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcEdgeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcEdgeFaceInfo.md)

```csharp
public static class EdgeFaceInfoHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[EdgeFaceInfoHelper](CAMIPC.DotnetHelper.EdgeFaceInfoHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_EdgeFaceInfoHelper_FaceA_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcEdgeFaceInfo__"></a> FaceA\(ComWrapper<ICamIpcEdgeFaceInfo\>\)

First face adjacent to the edge

```csharp
public static ComWrapper<ICamIpcFace> FaceA(this ComWrapper<ICamIpcEdgeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEdgeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcEdgeFaceInfo.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFace](CAMIPC.SurfaceTypes.ICamIpcFace.md)\>

### <a id="CAMIPC_DotnetHelper_EdgeFaceInfoHelper_FaceB_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcEdgeFaceInfo__"></a> FaceB\(ComWrapper<ICamIpcEdgeFaceInfo\>\)

Second face adjacent to the edge, or null for a boundary edge

```csharp
public static ComWrapper<ICamIpcFace> FaceB(this ComWrapper<ICamIpcEdgeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEdgeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcEdgeFaceInfo.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFace](CAMIPC.SurfaceTypes.ICamIpcFace.md)\>

### <a id="CAMIPC_DotnetHelper_EdgeFaceInfoHelper_IsBoundary_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcEdgeFaceInfo__"></a> IsBoundary\(ComWrapper<ICamIpcEdgeFaceInfo\>\)

True if the edge borders only one face (free/boundary edge)

```csharp
public static bool IsBoundary(this ComWrapper<ICamIpcEdgeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEdgeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcEdgeFaceInfo.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_EdgeFaceInfoHelper_IsConcave_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcEdgeFaceInfo__"></a> IsConcave\(ComWrapper<ICamIpcEdgeFaceInfo\>\)

True if the dihedral across the edge is concave

```csharp
public static bool IsConcave(this ComWrapper<ICamIpcEdgeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEdgeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcEdgeFaceInfo.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_EdgeFaceInfoHelper_IsConvex_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcEdgeFaceInfo__"></a> IsConvex\(ComWrapper<ICamIpcEdgeFaceInfo\>\)

True if the dihedral across the edge is convex

```csharp
public static bool IsConvex(this ComWrapper<ICamIpcEdgeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEdgeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcEdgeFaceInfo.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_EdgeFaceInfoHelper_IsSmooth_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcEdgeFaceInfo__"></a> IsSmooth\(ComWrapper<ICamIpcEdgeFaceInfo\>\)

True if the two faces meet tangentially (smooth blend)

```csharp
public static bool IsSmooth(this ComWrapper<ICamIpcEdgeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEdgeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcEdgeFaceInfo.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

