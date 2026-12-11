# <a id="CAMIPC_DotnetHelper_ShapeFaceInfoHelper"></a> Class ShapeFaceInfoHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcShapeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcShapeFaceInfo.md) — the level-1 shape descriptor
of a single face

```csharp
public static class ShapeFaceInfoHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ShapeFaceInfoHelper](CAMIPC.DotnetHelper.ShapeFaceInfoHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ShapeFaceInfoHelper_Area_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeFaceInfo__"></a> Area\(ComWrapper<ICamIpcShapeFaceInfo\>\)

Face area computed on the tessellation at the build tolerance

```csharp
public static double Area(this ComWrapper<ICamIpcShapeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcShapeFaceInfo.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ShapeFaceInfoHelper_BoxMax_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeFaceInfo__"></a> BoxMax\(ComWrapper<ICamIpcShapeFaceInfo\>\)

Maximum corner of the face bounding box in model space

```csharp
public static TST3DPoint BoxMax(this ComWrapper<ICamIpcShapeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcShapeFaceInfo.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_ShapeFaceInfoHelper_BoxMin_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeFaceInfo__"></a> BoxMin\(ComWrapper<ICamIpcShapeFaceInfo\>\)

Minimum corner of the face bounding box in model space

```csharp
public static TST3DPoint BoxMin(this ComWrapper<ICamIpcShapeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcShapeFaceInfo.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_ShapeFaceInfoHelper_CurvatureRatio_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeFaceInfo__"></a> CurvatureRatio\(ComWrapper<ICamIpcShapeFaceInfo\>\)

Level-2 (scale-invariant) descriptor: ratio of the smallest to the largest curvature
radius, 0..1

```csharp
public static double CurvatureRatio(this ComWrapper<ICamIpcShapeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcShapeFaceInfo.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ShapeFaceInfoHelper_GetNormalizedInertia_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeFaceInfo__"></a> GetNormalizedInertia\(ComWrapper<ICamIpcShapeFaceInfo\>\)

Level-2 (scale-invariant) descriptor: principal moments of the face area divided by
the largest of them, in ascending order

```csharp
public static TST3DPoint GetNormalizedInertia(this ComWrapper<ICamIpcShapeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcShapeFaceInfo.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_ShapeFaceInfoHelper_GetVector_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeFaceInfo__"></a> GetVector\(ComWrapper<ICamIpcShapeFaceInfo\>\)

The level-2 descriptor packed for shape recognition. Every value is dimensionless,
so the vector does not change with the size of the part

```csharp
public static double[] GetVector(this ComWrapper<ICamIpcShapeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcShapeFaceInfo.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)\[\]

### <a id="CAMIPC_DotnetHelper_ShapeFaceInfoHelper_LoopCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeFaceInfo__"></a> LoopCount\(ComWrapper<ICamIpcShapeFaceInfo\>\)

Number of boundary loops of the face (1 = simple face, 2 and more = face with holes)

```csharp
public static int LoopCount(this ComWrapper<ICamIpcShapeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcShapeFaceInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ShapeFaceInfoHelper_MaxCurvatureRadius_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeFaceInfo__"></a> MaxCurvatureRadius\(ComWrapper<ICamIpcShapeFaceInfo\>\)

Largest finite radius of curvature of the iso-parametric curves sampled over the face;
MaxFloat if no curved direction was found

```csharp
public static double MaxCurvatureRadius(this ComWrapper<ICamIpcShapeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcShapeFaceInfo.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ShapeFaceInfoHelper_MinCurvatureRadius_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeFaceInfo__"></a> MinCurvatureRadius\(ComWrapper<ICamIpcShapeFaceInfo\>\)

Smallest finite radius of curvature of the iso-parametric curves sampled over the face;
MaxFloat for a planar face

```csharp
public static double MinCurvatureRadius(this ComWrapper<ICamIpcShapeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcShapeFaceInfo.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ShapeFaceInfoHelper_SurfaceKind_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeFaceInfo__"></a> SurfaceKind\(ComWrapper<ICamIpcShapeFaceInfo\>\)

Classified analytic kind of the underlying surface

```csharp
public static TCamIpcSurfaceKind SurfaceKind(this ComWrapper<ICamIpcShapeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcShapeFaceInfo.md)\>

#### Returns

 [TCamIpcSurfaceKind](CAMIPC.SurfaceTypes.TCamIpcSurfaceKind.md)

### <a id="CAMIPC_DotnetHelper_ShapeFaceInfoHelper_VectorSchemaVersion_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeFaceInfo__"></a> VectorSchemaVersion\(ComWrapper<ICamIpcShapeFaceInfo\>\)

Schema version of the feature vector — a classifier trained on one version must not
consume another

```csharp
public static int VectorSchemaVersion(this ComWrapper<ICamIpcShapeFaceInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcShapeFaceInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

