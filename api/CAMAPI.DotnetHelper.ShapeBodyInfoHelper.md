# <a id="CAMAPI_DotnetHelper_ShapeBodyInfoHelper"></a> Class ShapeBodyInfoHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiShapeBodyInfo](CAMAPI.SurfaceTypes.ICamApiShapeBodyInfo.md) — the level-1 shape descriptor
of a face set

```csharp
public static class ShapeBodyInfoHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ShapeBodyInfoHelper](CAMAPI.DotnetHelper.ShapeBodyInfoHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ShapeBodyInfoHelper_BoundaryEdgeCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo__"></a> BoundaryEdgeCount\(ComWrapper<ICamApiShapeBodyInfo\>\)

Number of boundary (free) edges; 0 for a closed shell

```csharp
public static int BoundaryEdgeCount(this ComWrapper<ICamApiShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeBodyInfo](CAMAPI.SurfaceTypes.ICamApiShapeBodyInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ShapeBodyInfoHelper_BoxMax_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo__"></a> BoxMax\(ComWrapper<ICamApiShapeBodyInfo\>\)

Maximum corner of the body bounding box in model space

```csharp
public static TST3DPoint BoxMax(this ComWrapper<ICamApiShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeBodyInfo](CAMAPI.SurfaceTypes.ICamApiShapeBodyInfo.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_ShapeBodyInfoHelper_BoxMin_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo__"></a> BoxMin\(ComWrapper<ICamApiShapeBodyInfo\>\)

Minimum corner of the body bounding box in model space

```csharp
public static TST3DPoint BoxMin(this ComWrapper<ICamApiShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeBodyInfo](CAMAPI.SurfaceTypes.ICamApiShapeBodyInfo.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_ShapeBodyInfoHelper_Centroid_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo__"></a> Centroid\(ComWrapper<ICamApiShapeBodyInfo\>\)

Center of mass at unit density

```csharp
public static TST3DPoint Centroid(this ComWrapper<ICamApiShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeBodyInfo](CAMAPI.SurfaceTypes.ICamApiShapeBodyInfo.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_ShapeBodyInfoHelper_ConcaveEdgeCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo__"></a> ConcaveEdgeCount\(ComWrapper<ICamApiShapeBodyInfo\>\)

Number of concave edges

```csharp
public static int ConcaveEdgeCount(this ComWrapper<ICamApiShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeBodyInfo](CAMAPI.SurfaceTypes.ICamApiShapeBodyInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ShapeBodyInfoHelper_ConvexEdgeCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo__"></a> ConvexEdgeCount\(ComWrapper<ICamApiShapeBodyInfo\>\)

Number of convex edges

```csharp
public static int ConvexEdgeCount(this ComWrapper<ICamApiShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeBodyInfo](CAMAPI.SurfaceTypes.ICamApiShapeBodyInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ShapeBodyInfoHelper_FaceCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo__"></a> FaceCount\(ComWrapper<ICamApiShapeBodyInfo\>\)

Number of faces the descriptor was built from

```csharp
public static int FaceCount(this ComWrapper<ICamApiShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeBodyInfo](CAMAPI.SurfaceTypes.ICamApiShapeBodyInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ShapeBodyInfoHelper_GetDistanceHistogram_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo__"></a> GetDistanceHistogram\(ComWrapper<ICamApiShapeBodyInfo\>\)

Level-2 (scale-invariant) descriptor: shares of surface point pairs by distance,
measured relative to the bounding box diagonal. The bins sum to 1

```csharp
public static double[] GetDistanceHistogram(this ComWrapper<ICamApiShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeBodyInfo](CAMAPI.SurfaceTypes.ICamApiShapeBodyInfo.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)\[\]

### <a id="CAMAPI_DotnetHelper_ShapeBodyInfoHelper_GetFaceCountByKind_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo__CAMAPI_SurfaceTypes_TCamApiSurfaceKind_"></a> GetFaceCountByKind\(ComWrapper<ICamApiShapeBodyInfo\>, TCamApiSurfaceKind\)

Number of faces of the given analytic surface kind

```csharp
public static int GetFaceCountByKind(this ComWrapper<ICamApiShapeBodyInfo> infoCom, TCamApiSurfaceKind kind)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeBodyInfo](CAMAPI.SurfaceTypes.ICamApiShapeBodyInfo.md)\>

`kind` [TCamApiSurfaceKind](CAMAPI.SurfaceTypes.TCamApiSurfaceKind.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ShapeBodyInfoHelper_GetNormalizedInertia_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo__"></a> GetNormalizedInertia\(ComWrapper<ICamApiShapeBodyInfo\>\)

Level-2 (scale-invariant) descriptor: principal moments divided by the largest of them,
in ascending order

```csharp
public static TST3DPoint GetNormalizedInertia(this ComWrapper<ICamApiShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeBodyInfo](CAMAPI.SurfaceTypes.ICamApiShapeBodyInfo.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_ShapeBodyInfoHelper_GetPrincipalInertia_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo__STTypes_TST3DPoint__STTypes_TST3DPoint__STTypes_TST3DPoint__STTypes_TST3DPoint__"></a> GetPrincipalInertia\(ComWrapper<ICamApiShapeBodyInfo\>, out TST3DPoint, out TST3DPoint, out TST3DPoint, out TST3DPoint\)

Principal inertia at unit density about the centroid: moments in ascending order
with their matching unit eigen-directions

```csharp
public static void GetPrincipalInertia(this ComWrapper<ICamApiShapeBodyInfo> infoCom, out TST3DPoint moments, out TST3DPoint axis1, out TST3DPoint axis2, out TST3DPoint axis3)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeBodyInfo](CAMAPI.SurfaceTypes.ICamApiShapeBodyInfo.md)\>

`moments` [TST3DPoint](STTypes.TST3DPoint.md)

`axis1` [TST3DPoint](STTypes.TST3DPoint.md)

`axis2` [TST3DPoint](STTypes.TST3DPoint.md)

`axis3` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_ShapeBodyInfoHelper_GetVector_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo__"></a> GetVector\(ComWrapper<ICamApiShapeBodyInfo\>\)

The level-2 descriptor packed for shape recognition. Every value is dimensionless,
so the vector does not change with the size of the part

```csharp
public static double[] GetVector(this ComWrapper<ICamApiShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeBodyInfo](CAMAPI.SurfaceTypes.ICamApiShapeBodyInfo.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)\[\]

### <a id="CAMAPI_DotnetHelper_ShapeBodyInfoHelper_IsClosed_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo__"></a> IsClosed\(ComWrapper<ICamApiShapeBodyInfo\>\)

True if the face set forms a closed shell (no boundary edges)

```csharp
public static bool IsClosed(this ComWrapper<ICamApiShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeBodyInfo](CAMAPI.SurfaceTypes.ICamApiShapeBodyInfo.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ShapeBodyInfoHelper_SmoothEdgeCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo__"></a> SmoothEdgeCount\(ComWrapper<ICamApiShapeBodyInfo\>\)

Number of smooth (tangent) edges

```csharp
public static int SmoothEdgeCount(this ComWrapper<ICamApiShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeBodyInfo](CAMAPI.SurfaceTypes.ICamApiShapeBodyInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ShapeBodyInfoHelper_Sphericity_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo__"></a> Sphericity\(ComWrapper<ICamApiShapeBodyInfo\>\)

Level-2 (scale-invariant) descriptor: how close the body is to a ball, 0..1

```csharp
public static double Sphericity(this ComWrapper<ICamApiShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeBodyInfo](CAMAPI.SurfaceTypes.ICamApiShapeBodyInfo.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ShapeBodyInfoHelper_TotalArea_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo__"></a> TotalArea\(ComWrapper<ICamApiShapeBodyInfo\>\)

Sum of face areas

```csharp
public static double TotalArea(this ComWrapper<ICamApiShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeBodyInfo](CAMAPI.SurfaceTypes.ICamApiShapeBodyInfo.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ShapeBodyInfoHelper_VectorSchemaVersion_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo__"></a> VectorSchemaVersion\(ComWrapper<ICamApiShapeBodyInfo\>\)

Schema version of the feature vector — a classifier trained on one version must not
consume another

```csharp
public static int VectorSchemaVersion(this ComWrapper<ICamApiShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeBodyInfo](CAMAPI.SurfaceTypes.ICamApiShapeBodyInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ShapeBodyInfoHelper_Volume_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo__"></a> Volume\(ComWrapper<ICamApiShapeBodyInfo\>\)

Enclosed volume of the shell; 0 for an open face set

```csharp
public static double Volume(this ComWrapper<ICamApiShapeBodyInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeBodyInfo](CAMAPI.SurfaceTypes.ICamApiShapeBodyInfo.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

