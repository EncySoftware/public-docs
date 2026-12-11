# <a id="CAMIPC_DotnetHelper_ShapeBodyInfoHelper"></a> Class ShapeBodyInfoHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcShapeBodyInfo](CAMIPC.SurfaceTypes.ICamIpcShapeBodyInfo.md) — the level-1 shape descriptor
of a face set

```csharp
public static class ShapeBodyInfoHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ShapeBodyInfoHelper](CAMIPC.DotnetHelper.ShapeBodyInfoHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ShapeBodyInfoHelper_BoundaryEdgeCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo__"></a> BoundaryEdgeCount\(ComWrapper<ICamIpcShapeBodyInfo\>\)

Number of boundary (free) edges; 0 for a closed shell

```csharp
public static int BoundaryEdgeCount(this ComWrapper<ICamIpcShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeBodyInfo](CAMIPC.SurfaceTypes.ICamIpcShapeBodyInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ShapeBodyInfoHelper_BoxMax_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo__"></a> BoxMax\(ComWrapper<ICamIpcShapeBodyInfo\>\)

Maximum corner of the body bounding box in model space

```csharp
public static TST3DPoint BoxMax(this ComWrapper<ICamIpcShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeBodyInfo](CAMIPC.SurfaceTypes.ICamIpcShapeBodyInfo.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_ShapeBodyInfoHelper_BoxMin_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo__"></a> BoxMin\(ComWrapper<ICamIpcShapeBodyInfo\>\)

Minimum corner of the body bounding box in model space

```csharp
public static TST3DPoint BoxMin(this ComWrapper<ICamIpcShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeBodyInfo](CAMIPC.SurfaceTypes.ICamIpcShapeBodyInfo.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_ShapeBodyInfoHelper_Centroid_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo__"></a> Centroid\(ComWrapper<ICamIpcShapeBodyInfo\>\)

Center of mass at unit density

```csharp
public static TST3DPoint Centroid(this ComWrapper<ICamIpcShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeBodyInfo](CAMIPC.SurfaceTypes.ICamIpcShapeBodyInfo.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_ShapeBodyInfoHelper_ConcaveEdgeCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo__"></a> ConcaveEdgeCount\(ComWrapper<ICamIpcShapeBodyInfo\>\)

Number of concave edges

```csharp
public static int ConcaveEdgeCount(this ComWrapper<ICamIpcShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeBodyInfo](CAMIPC.SurfaceTypes.ICamIpcShapeBodyInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ShapeBodyInfoHelper_ConvexEdgeCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo__"></a> ConvexEdgeCount\(ComWrapper<ICamIpcShapeBodyInfo\>\)

Number of convex edges

```csharp
public static int ConvexEdgeCount(this ComWrapper<ICamIpcShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeBodyInfo](CAMIPC.SurfaceTypes.ICamIpcShapeBodyInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ShapeBodyInfoHelper_FaceCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo__"></a> FaceCount\(ComWrapper<ICamIpcShapeBodyInfo\>\)

Number of faces the descriptor was built from

```csharp
public static int FaceCount(this ComWrapper<ICamIpcShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeBodyInfo](CAMIPC.SurfaceTypes.ICamIpcShapeBodyInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ShapeBodyInfoHelper_GetDistanceHistogram_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo__"></a> GetDistanceHistogram\(ComWrapper<ICamIpcShapeBodyInfo\>\)

Level-2 (scale-invariant) descriptor: shares of surface point pairs by distance,
measured relative to the bounding box diagonal. The bins sum to 1

```csharp
public static double[] GetDistanceHistogram(this ComWrapper<ICamIpcShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeBodyInfo](CAMIPC.SurfaceTypes.ICamIpcShapeBodyInfo.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)\[\]

### <a id="CAMIPC_DotnetHelper_ShapeBodyInfoHelper_GetFaceCountByKind_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo__CAMIPC_SurfaceTypes_TCamIpcSurfaceKind_"></a> GetFaceCountByKind\(ComWrapper<ICamIpcShapeBodyInfo\>, TCamIpcSurfaceKind\)

Number of faces of the given analytic surface kind

```csharp
public static int GetFaceCountByKind(this ComWrapper<ICamIpcShapeBodyInfo> infoCom, TCamIpcSurfaceKind kind)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeBodyInfo](CAMIPC.SurfaceTypes.ICamIpcShapeBodyInfo.md)\>

`kind` [TCamIpcSurfaceKind](CAMIPC.SurfaceTypes.TCamIpcSurfaceKind.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ShapeBodyInfoHelper_GetNormalizedInertia_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo__"></a> GetNormalizedInertia\(ComWrapper<ICamIpcShapeBodyInfo\>\)

Level-2 (scale-invariant) descriptor: principal moments divided by the largest of them,
in ascending order

```csharp
public static TST3DPoint GetNormalizedInertia(this ComWrapper<ICamIpcShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeBodyInfo](CAMIPC.SurfaceTypes.ICamIpcShapeBodyInfo.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_ShapeBodyInfoHelper_GetPrincipalInertia_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo__STTypes_TST3DPoint__STTypes_TST3DPoint__STTypes_TST3DPoint__STTypes_TST3DPoint__"></a> GetPrincipalInertia\(ComWrapper<ICamIpcShapeBodyInfo\>, out TST3DPoint, out TST3DPoint, out TST3DPoint, out TST3DPoint\)

Principal inertia at unit density about the centroid: moments in ascending order
with their matching unit eigen-directions

```csharp
public static void GetPrincipalInertia(this ComWrapper<ICamIpcShapeBodyInfo> infoCom, out TST3DPoint moments, out TST3DPoint axis1, out TST3DPoint axis2, out TST3DPoint axis3)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeBodyInfo](CAMIPC.SurfaceTypes.ICamIpcShapeBodyInfo.md)\>

`moments` [TST3DPoint](STTypes.TST3DPoint.md)

`axis1` [TST3DPoint](STTypes.TST3DPoint.md)

`axis2` [TST3DPoint](STTypes.TST3DPoint.md)

`axis3` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_ShapeBodyInfoHelper_GetVector_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo__"></a> GetVector\(ComWrapper<ICamIpcShapeBodyInfo\>\)

The level-2 descriptor packed for shape recognition. Every value is dimensionless,
so the vector does not change with the size of the part

```csharp
public static double[] GetVector(this ComWrapper<ICamIpcShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeBodyInfo](CAMIPC.SurfaceTypes.ICamIpcShapeBodyInfo.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)\[\]

### <a id="CAMIPC_DotnetHelper_ShapeBodyInfoHelper_IsClosed_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo__"></a> IsClosed\(ComWrapper<ICamIpcShapeBodyInfo\>\)

True if the face set forms a closed shell (no boundary edges)

```csharp
public static bool IsClosed(this ComWrapper<ICamIpcShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeBodyInfo](CAMIPC.SurfaceTypes.ICamIpcShapeBodyInfo.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ShapeBodyInfoHelper_SmoothEdgeCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo__"></a> SmoothEdgeCount\(ComWrapper<ICamIpcShapeBodyInfo\>\)

Number of smooth (tangent) edges

```csharp
public static int SmoothEdgeCount(this ComWrapper<ICamIpcShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeBodyInfo](CAMIPC.SurfaceTypes.ICamIpcShapeBodyInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ShapeBodyInfoHelper_Sphericity_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo__"></a> Sphericity\(ComWrapper<ICamIpcShapeBodyInfo\>\)

Level-2 (scale-invariant) descriptor: how close the body is to a ball, 0..1

```csharp
public static double Sphericity(this ComWrapper<ICamIpcShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeBodyInfo](CAMIPC.SurfaceTypes.ICamIpcShapeBodyInfo.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ShapeBodyInfoHelper_TotalArea_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo__"></a> TotalArea\(ComWrapper<ICamIpcShapeBodyInfo\>\)

Sum of face areas

```csharp
public static double TotalArea(this ComWrapper<ICamIpcShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeBodyInfo](CAMIPC.SurfaceTypes.ICamIpcShapeBodyInfo.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ShapeBodyInfoHelper_VectorSchemaVersion_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo__"></a> VectorSchemaVersion\(ComWrapper<ICamIpcShapeBodyInfo\>\)

Schema version of the feature vector — a classifier trained on one version must not
consume another

```csharp
public static int VectorSchemaVersion(this ComWrapper<ICamIpcShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeBodyInfo](CAMIPC.SurfaceTypes.ICamIpcShapeBodyInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ShapeBodyInfoHelper_Volume_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo__"></a> Volume\(ComWrapper<ICamIpcShapeBodyInfo\>\)

Enclosed volume of the shell; 0 for an open face set

```csharp
public static double Volume(this ComWrapper<ICamIpcShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeBodyInfo](CAMIPC.SurfaceTypes.ICamIpcShapeBodyInfo.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

