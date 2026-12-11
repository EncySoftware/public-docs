# <a id="CAMAPI_DotnetHelper_ShapeFaceInfoHelper"></a> Class ShapeFaceInfoHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiShapeFaceInfo](CAMAPI.SurfaceTypes.ICamApiShapeFaceInfo.md) — the level-1 shape descriptor
of a single face

```csharp
public static class ShapeFaceInfoHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ShapeFaceInfoHelper](CAMAPI.DotnetHelper.ShapeFaceInfoHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ShapeFaceInfoHelper_Area_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeFaceInfo__"></a> Area\(ComWrapper<ICamApiShapeFaceInfo\>\)

Face area computed on the tessellation at the build tolerance

```csharp
public static double Area(this ComWrapper<ICamApiShapeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeFaceInfo](CAMAPI.SurfaceTypes.ICamApiShapeFaceInfo.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ShapeFaceInfoHelper_BoxMax_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeFaceInfo__"></a> BoxMax\(ComWrapper<ICamApiShapeFaceInfo\>\)

Maximum corner of the face bounding box in model space

```csharp
public static TST3DPoint BoxMax(this ComWrapper<ICamApiShapeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeFaceInfo](CAMAPI.SurfaceTypes.ICamApiShapeFaceInfo.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_ShapeFaceInfoHelper_BoxMin_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeFaceInfo__"></a> BoxMin\(ComWrapper<ICamApiShapeFaceInfo\>\)

Minimum corner of the face bounding box in model space

```csharp
public static TST3DPoint BoxMin(this ComWrapper<ICamApiShapeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeFaceInfo](CAMAPI.SurfaceTypes.ICamApiShapeFaceInfo.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_ShapeFaceInfoHelper_CurvatureRatio_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeFaceInfo__"></a> CurvatureRatio\(ComWrapper<ICamApiShapeFaceInfo\>\)

Level-2 (scale-invariant) descriptor: ratio of the smallest to the largest curvature
radius, 0..1

```csharp
public static double CurvatureRatio(this ComWrapper<ICamApiShapeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeFaceInfo](CAMAPI.SurfaceTypes.ICamApiShapeFaceInfo.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ShapeFaceInfoHelper_GetNormalizedInertia_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeFaceInfo__"></a> GetNormalizedInertia\(ComWrapper<ICamApiShapeFaceInfo\>\)

Level-2 (scale-invariant) descriptor: principal moments of the face area divided by
the largest of them, in ascending order

```csharp
public static TST3DPoint GetNormalizedInertia(this ComWrapper<ICamApiShapeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeFaceInfo](CAMAPI.SurfaceTypes.ICamApiShapeFaceInfo.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_ShapeFaceInfoHelper_GetVector_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeFaceInfo__"></a> GetVector\(ComWrapper<ICamApiShapeFaceInfo\>\)

The level-2 descriptor packed for shape recognition. Every value is dimensionless,
so the vector does not change with the size of the part

```csharp
public static double[] GetVector(this ComWrapper<ICamApiShapeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeFaceInfo](CAMAPI.SurfaceTypes.ICamApiShapeFaceInfo.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)\[\]

### <a id="CAMAPI_DotnetHelper_ShapeFaceInfoHelper_LoopCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeFaceInfo__"></a> LoopCount\(ComWrapper<ICamApiShapeFaceInfo\>\)

Number of boundary loops of the face (1 = simple face, 2 and more = face with holes)

```csharp
public static int LoopCount(this ComWrapper<ICamApiShapeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeFaceInfo](CAMAPI.SurfaceTypes.ICamApiShapeFaceInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ShapeFaceInfoHelper_MaxCurvatureRadius_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeFaceInfo__"></a> MaxCurvatureRadius\(ComWrapper<ICamApiShapeFaceInfo\>\)

Largest finite radius of curvature of the iso-parametric curves sampled over the face;
MaxFloat if no curved direction was found

```csharp
public static double MaxCurvatureRadius(this ComWrapper<ICamApiShapeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeFaceInfo](CAMAPI.SurfaceTypes.ICamApiShapeFaceInfo.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ShapeFaceInfoHelper_MinCurvatureRadius_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeFaceInfo__"></a> MinCurvatureRadius\(ComWrapper<ICamApiShapeFaceInfo\>\)

Smallest finite radius of curvature of the iso-parametric curves sampled over the face;
MaxFloat for a planar face

```csharp
public static double MinCurvatureRadius(this ComWrapper<ICamApiShapeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeFaceInfo](CAMAPI.SurfaceTypes.ICamApiShapeFaceInfo.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ShapeFaceInfoHelper_SurfaceKind_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeFaceInfo__"></a> SurfaceKind\(ComWrapper<ICamApiShapeFaceInfo\>\)

Classified analytic kind of the underlying surface

```csharp
public static TCamApiSurfaceKind SurfaceKind(this ComWrapper<ICamApiShapeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeFaceInfo](CAMAPI.SurfaceTypes.ICamApiShapeFaceInfo.md)\>

#### Returns

 [TCamApiSurfaceKind](CAMAPI.SurfaceTypes.TCamApiSurfaceKind.md)

### <a id="CAMAPI_DotnetHelper_ShapeFaceInfoHelper_VectorSchemaVersion_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiShapeFaceInfo__"></a> VectorSchemaVersion\(ComWrapper<ICamApiShapeFaceInfo\>\)

Schema version of the feature vector — a classifier trained on one version must not
consume another

```csharp
public static int VectorSchemaVersion(this ComWrapper<ICamApiShapeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeFaceInfo](CAMAPI.SurfaceTypes.ICamApiShapeFaceInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

