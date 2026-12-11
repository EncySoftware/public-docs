# <a id="CAMAPI_DotnetHelper_EdgeFaceInfoHelper"></a> Class EdgeFaceInfoHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiEdgeFaceInfo](CAMAPI.SurfaceTypes.ICamApiEdgeFaceInfo.md)

```csharp
public static class EdgeFaceInfoHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[EdgeFaceInfoHelper](CAMAPI.DotnetHelper.EdgeFaceInfoHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_EdgeFaceInfoHelper_FaceA_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiEdgeFaceInfo__"></a> FaceA\(ComWrapper<ICamApiEdgeFaceInfo\>\)

First face adjacent to the edge

```csharp
public static ComWrapper<ICamApiFace> FaceA(this ComWrapper<ICamApiEdgeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiEdgeFaceInfo](CAMAPI.SurfaceTypes.ICamApiEdgeFaceInfo.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)\>

### <a id="CAMAPI_DotnetHelper_EdgeFaceInfoHelper_FaceB_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiEdgeFaceInfo__"></a> FaceB\(ComWrapper<ICamApiEdgeFaceInfo\>\)

Second face adjacent to the edge, or null for a boundary edge

```csharp
public static ComWrapper<ICamApiFace> FaceB(this ComWrapper<ICamApiEdgeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiEdgeFaceInfo](CAMAPI.SurfaceTypes.ICamApiEdgeFaceInfo.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)\>

### <a id="CAMAPI_DotnetHelper_EdgeFaceInfoHelper_IsBoundary_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiEdgeFaceInfo__"></a> IsBoundary\(ComWrapper<ICamApiEdgeFaceInfo\>\)

True if the edge borders only one face (free/boundary edge)

```csharp
public static bool IsBoundary(this ComWrapper<ICamApiEdgeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiEdgeFaceInfo](CAMAPI.SurfaceTypes.ICamApiEdgeFaceInfo.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_EdgeFaceInfoHelper_IsConcave_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiEdgeFaceInfo__"></a> IsConcave\(ComWrapper<ICamApiEdgeFaceInfo\>\)

True if the dihedral across the edge is concave

```csharp
public static bool IsConcave(this ComWrapper<ICamApiEdgeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiEdgeFaceInfo](CAMAPI.SurfaceTypes.ICamApiEdgeFaceInfo.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_EdgeFaceInfoHelper_IsConvex_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiEdgeFaceInfo__"></a> IsConvex\(ComWrapper<ICamApiEdgeFaceInfo\>\)

True if the dihedral across the edge is convex

```csharp
public static bool IsConvex(this ComWrapper<ICamApiEdgeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiEdgeFaceInfo](CAMAPI.SurfaceTypes.ICamApiEdgeFaceInfo.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_EdgeFaceInfoHelper_IsSmooth_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiEdgeFaceInfo__"></a> IsSmooth\(ComWrapper<ICamApiEdgeFaceInfo\>\)

True if the two faces meet tangentially (smooth blend)

```csharp
public static bool IsSmooth(this ComWrapper<ICamApiEdgeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiEdgeFaceInfo](CAMAPI.SurfaceTypes.ICamApiEdgeFaceInfo.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

