# <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper"></a> Class FeatureSubtypesHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for specialised feature interfaces:
[ICamApiHoleFeature](CAMAPI.FeatureFinder.ICamApiHoleFeature.md), [ICamApiComplexHoleFeature](CAMAPI.FeatureFinder.ICamApiComplexHoleFeature.md),
[ICamApiHoleGrooveFeature](CAMAPI.FeatureFinder.ICamApiHoleGrooveFeature.md), [ICamApiPocketFeature](CAMAPI.FeatureFinder.ICamApiPocketFeature.md),
[ICamApiFilletFeature](CAMAPI.FeatureFinder.ICamApiFilletFeature.md), [ICamApiChamferFeature](CAMAPI.FeatureFinder.ICamApiChamferFeature.md),
[ICamApiPlaneFeature](CAMAPI.FeatureFinder.ICamApiPlaneFeature.md), [ICamApiEdgeFeature](CAMAPI.FeatureFinder.ICamApiEdgeFeature.md),
[ICamApiTangentEdgeFeature](CAMAPI.FeatureFinder.ICamApiTangentEdgeFeature.md).

```csharp
public static class FeatureSubtypesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FeatureSubtypesHelper](CAMAPI.DotnetHelper.FeatureSubtypesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_BottomRadius_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiPocketFeature__"></a> BottomRadius\(ComWrapper<ICamApiPocketFeature\>\)

Bottom corner radius.

```csharp
public static double BottomRadius(this ComWrapper<ICamApiPocketFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPocketFeature](CAMAPI.FeatureFinder.ICamApiPocketFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_BtmRc_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiHoleFeature__"></a> BtmRc\(ComWrapper<ICamApiHoleFeature\>\)

Corner radius at the bottom of the hole.

```csharp
public static double BtmRc(this ComWrapper<ICamApiHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleFeature](CAMAPI.FeatureFinder.ICamApiHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_ChamferAngle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiHoleFeature__"></a> ChamferAngle\(ComWrapper<ICamApiHoleFeature\>\)

Chamfer angle at the hole entrance (degrees).

```csharp
public static double ChamferAngle(this ComWrapper<ICamApiHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleFeature](CAMAPI.FeatureFinder.ICamApiHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_ChamferSize_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiHoleFeature__"></a> ChamferSize\(ComWrapper<ICamApiHoleFeature\>\)

Chamfer size at the hole entrance.

```csharp
public static double ChamferSize(this ComWrapper<ICamApiHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleFeature](CAMAPI.FeatureFinder.ICamApiHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_ChildGrooveCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiHoleGrooveFeature__"></a> ChildGrooveCount\(ComWrapper<ICamApiHoleGrooveFeature\>\)

Number of child grooves nested inside this groove.

```csharp
public static int ChildGrooveCount(this ComWrapper<ICamApiHoleGrooveFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleGrooveFeature](CAMAPI.FeatureFinder.ICamApiHoleGrooveFeature.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_CircumAngle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiHoleFeature__"></a> CircumAngle\(ComWrapper<ICamApiHoleFeature\>\)

Arc coverage angle for partial holes (degrees, 360 for full).

```csharp
public static double CircumAngle(this ComWrapper<ICamApiHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleFeature](CAMAPI.FeatureFinder.ICamApiHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_CircumAngle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiComplexHoleFeature__"></a> CircumAngle\(ComWrapper<ICamApiComplexHoleFeature\>\)

Arc coverage angle for partial complex holes (degrees, 360 for full).

```csharp
public static double CircumAngle(this ComWrapper<ICamApiComplexHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiComplexHoleFeature](CAMAPI.FeatureFinder.ICamApiComplexHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_Convexity_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiPocketFeature__"></a> Convexity\(ComWrapper<ICamApiPocketFeature\>\)

Convexity of the pocket contour.

```csharp
public static int Convexity(this ComWrapper<ICamApiPocketFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPocketFeature](CAMAPI.FeatureFinder.ICamApiPocketFeature.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_Diameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiHoleFeature__"></a> Diameter\(ComWrapper<ICamApiHoleFeature\>\)

Diameter of the hole.

```csharp
public static double Diameter(this ComWrapper<ICamApiHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleFeature](CAMAPI.FeatureFinder.ICamApiHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_EdgeGeomType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiTangentEdgeFeature__"></a> EdgeGeomType\(ComWrapper<ICamApiTangentEdgeFeature\>\)

Geometry type of the edge (arc/line/circle/polygon).

```csharp
public static TCamApiEdgeGeomType EdgeGeomType(this ComWrapper<ICamApiTangentEdgeFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTangentEdgeFeature](CAMAPI.FeatureFinder.ICamApiTangentEdgeFeature.md)\>

#### Returns

 [TCamApiEdgeGeomType](CAMAPI.FeatureFinder.TCamApiEdgeGeomType.md)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_GetGroove_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiComplexHoleFeature__System_Int32_"></a> GetGroove\(ComWrapper<ICamApiComplexHoleFeature\>, int\)

Groove by index (0..GrooveCount-1). QI to [ICamApiHoleGrooveFeature](CAMAPI.FeatureFinder.ICamApiHoleGrooveFeature.md).

```csharp
public static ComWrapper<ICamApiFeature> GetGroove(this ComWrapper<ICamApiComplexHoleFeature> c, int index)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiComplexHoleFeature](CAMAPI.FeatureFinder.ICamApiComplexHoleFeature.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_GrooveCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiComplexHoleFeature__"></a> GrooveCount\(ComWrapper<ICamApiComplexHoleFeature\>\)

Number of grooves in the complex hole.

```csharp
public static int GrooveCount(this ComWrapper<ICamApiComplexHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiComplexHoleFeature](CAMAPI.FeatureFinder.ICamApiComplexHoleFeature.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_Height_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiHoleFeature__"></a> Height\(ComWrapper<ICamApiHoleFeature\>\)

Depth of the hole.

```csharp
public static double Height(this ComWrapper<ICamApiHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleFeature](CAMAPI.FeatureFinder.ICamApiHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_Height_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiPocketFeature__"></a> Height\(ComWrapper<ICamApiPocketFeature\>\)

Depth of the pocket.

```csharp
public static double Height(this ComWrapper<ICamApiPocketFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPocketFeature](CAMAPI.FeatureFinder.ICamApiPocketFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_Index_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiHoleGrooveFeature__"></a> Index\(ComWrapper<ICamApiHoleGrooveFeature\>\)

Sequential index of the groove inside the complex hole.

```csharp
public static int Index(this ComWrapper<ICamApiHoleGrooveFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleGrooveFeature](CAMAPI.FeatureFinder.ICamApiHoleGrooveFeature.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_IsBlind_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiHoleFeature__"></a> IsBlind\(ComWrapper<ICamApiHoleFeature\>\)

True if the hole does not go through the part.

```csharp
public static bool IsBlind(this ComWrapper<ICamApiHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleFeature](CAMAPI.FeatureFinder.ICamApiHoleFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_IsClosed_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiPocketFeature__"></a> IsClosed\(ComWrapper<ICamApiPocketFeature\>\)

True if the pocket contour is fully enclosed.

```csharp
public static bool IsClosed(this ComWrapper<ICamApiPocketFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPocketFeature](CAMAPI.FeatureFinder.ICamApiPocketFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_IsConicalHole_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiComplexHoleFeature__"></a> IsConicalHole\(ComWrapper<ICamApiComplexHoleFeature\>\)

True if the complex hole has a conical shape.

```csharp
public static bool IsConicalHole(this ComWrapper<ICamApiComplexHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiComplexHoleFeature](CAMAPI.FeatureFinder.ICamApiComplexHoleFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_IsConvex_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiTangentEdgeFeature__"></a> IsConvex\(ComWrapper<ICamApiTangentEdgeFeature\>\)

True if the tangent edge is convex.

```csharp
public static bool IsConvex(this ComWrapper<ICamApiTangentEdgeFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTangentEdgeFeature](CAMAPI.FeatureFinder.ICamApiTangentEdgeFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_IsCrossHole_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiHoleFeature__"></a> IsCrossHole\(ComWrapper<ICamApiHoleFeature\>\)

True if another hole intersects this one.

```csharp
public static bool IsCrossHole(this ComWrapper<ICamApiHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleFeature](CAMAPI.FeatureFinder.ICamApiHoleFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_IsSmooth_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiTangentEdgeFeature__"></a> IsSmooth\(ComWrapper<ICamApiTangentEdgeFeature\>\)

True if the tangent edge is smooth (G1 continuity).

```csharp
public static bool IsSmooth(this ComWrapper<ICamApiTangentEdgeFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTangentEdgeFeature](CAMAPI.FeatureFinder.ICamApiTangentEdgeFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_IsThroughFeature_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiPocketFeature__"></a> IsThroughFeature\(ComWrapper<ICamApiPocketFeature\>\)

True if the pocket goes through the part.

```csharp
public static bool IsThroughFeature(this ComWrapper<ICamApiPocketFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPocketFeature](CAMAPI.FeatureFinder.ICamApiPocketFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_MinCornerRadius_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiPocketFeature__"></a> MinCornerRadius\(ComWrapper<ICamApiPocketFeature\>\)

Minimum corner radius of the pocket contour.

```csharp
public static double MinCornerRadius(this ComWrapper<ICamApiPocketFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPocketFeature](CAMAPI.FeatureFinder.ICamApiPocketFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_PocketType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiPocketFeature__"></a> PocketType\(ComWrapper<ICamApiPocketFeature\>\)

Pocket classification (pocket/boss/side).

```csharp
public static TCamApiPocketType PocketType(this ComWrapper<ICamApiPocketFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPocketFeature](CAMAPI.FeatureFinder.ICamApiPocketFeature.md)\>

#### Returns

 [TCamApiPocketType](CAMAPI.FeatureFinder.TCamApiPocketType.md)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_ShapeBtmRc_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiHoleGrooveFeature__"></a> ShapeBtmRc\(ComWrapper<ICamApiHoleGrooveFeature\>\)

Bottom corner radius for square groove shape (0 for other shape types).

```csharp
public static double ShapeBtmRc(this ComWrapper<ICamApiHoleGrooveFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleGrooveFeature](CAMAPI.FeatureFinder.ICamApiHoleGrooveFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_ShapeDepth_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiHoleGrooveFeature__"></a> ShapeDepth\(ComWrapper<ICamApiHoleGrooveFeature\>\)

Radial depth of the groove shape.

```csharp
public static double ShapeDepth(this ComWrapper<ICamApiHoleGrooveFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleGrooveFeature](CAMAPI.FeatureFinder.ICamApiHoleGrooveFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_ShapeDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiHoleGrooveFeature__"></a> ShapeDiameter\(ComWrapper<ICamApiHoleGrooveFeature\>\)

Nominal diameter of the groove shape.

```csharp
public static double ShapeDiameter(this ComWrapper<ICamApiHoleGrooveFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleGrooveFeature](CAMAPI.FeatureFinder.ICamApiHoleGrooveFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_ShapeHeight_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiHoleGrooveFeature__"></a> ShapeHeight\(ComWrapper<ICamApiHoleGrooveFeature\>\)

Height of the groove shape.

```csharp
public static double ShapeHeight(this ComWrapper<ICamApiHoleGrooveFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleGrooveFeature](CAMAPI.FeatureFinder.ICamApiHoleGrooveFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_ShapeIsBlind_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiHoleGrooveFeature__"></a> ShapeIsBlind\(ComWrapper<ICamApiHoleGrooveFeature\>\)

True if the groove does not go through.

```csharp
public static bool ShapeIsBlind(this ComWrapper<ICamApiHoleGrooveFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleGrooveFeature](CAMAPI.FeatureFinder.ICamApiHoleGrooveFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_ShapeRadius_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiHoleGrooveFeature__"></a> ShapeRadius\(ComWrapper<ICamApiHoleGrooveFeature\>\)

Corner radius for round groove shape (0 for other shape types).

```csharp
public static double ShapeRadius(this ComWrapper<ICamApiHoleGrooveFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleGrooveFeature](CAMAPI.FeatureFinder.ICamApiHoleGrooveFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_ShapeTopRc_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiHoleGrooveFeature__"></a> ShapeTopRc\(ComWrapper<ICamApiHoleGrooveFeature\>\)

Top corner radius for square groove shape (0 for other shape types).

```csharp
public static double ShapeTopRc(this ComWrapper<ICamApiHoleGrooveFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleGrooveFeature](CAMAPI.FeatureFinder.ICamApiHoleGrooveFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_ShapeType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiHoleGrooveFeature__"></a> ShapeType\(ComWrapper<ICamApiHoleGrooveFeature\>\)

Shape type of the groove (general/square/trapezoid/round).

```csharp
public static TCamApiHoleGrooveShapeType ShapeType(this ComWrapper<ICamApiHoleGrooveFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleGrooveFeature](CAMAPI.FeatureFinder.ICamApiHoleGrooveFeature.md)\>

#### Returns

 [TCamApiHoleGrooveShapeType](CAMAPI.FeatureFinder.TCamApiHoleGrooveShapeType.md)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_SideLength_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiPocketFeature__"></a> SideLength\(ComWrapper<ICamApiPocketFeature\>\)

Characteristic side length (for rectangular pockets).

```csharp
public static double SideLength(this ComWrapper<ICamApiPocketFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPocketFeature](CAMAPI.FeatureFinder.ICamApiPocketFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_Size_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFilletFeature__"></a> Size\(ComWrapper<ICamApiFilletFeature\>\)

Fillet radius.

```csharp
public static double Size(this ComWrapper<ICamApiFilletFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFilletFeature](CAMAPI.FeatureFinder.ICamApiFilletFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_Size_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiChamferFeature__"></a> Size\(ComWrapper<ICamApiChamferFeature\>\)

Chamfer size.

```csharp
public static double Size(this ComWrapper<ICamApiChamferFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiChamferFeature](CAMAPI.FeatureFinder.ICamApiChamferFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_Size_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiPlaneFeature__"></a> Size\(ComWrapper<ICamApiPlaneFeature\>\)

Characteristic size of the planar face.

```csharp
public static double Size(this ComWrapper<ICamApiPlaneFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPlaneFeature](CAMAPI.FeatureFinder.ICamApiPlaneFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_Size_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiEdgeFeature__"></a> Size\(ComWrapper<ICamApiEdgeFeature\>\)

Characteristic size of the edge feature.

```csharp
public static double Size(this ComWrapper<ICamApiEdgeFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiEdgeFeature](CAMAPI.FeatureFinder.ICamApiEdgeFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_Size_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiTangentEdgeFeature__"></a> Size\(ComWrapper<ICamApiTangentEdgeFeature\>\)

Characteristic size of the tangent edge.

```csharp
public static double Size(this ComWrapper<ICamApiTangentEdgeFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTangentEdgeFeature](CAMAPI.FeatureFinder.ICamApiTangentEdgeFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_TaperAngle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiHoleFeature__"></a> TaperAngle\(ComWrapper<ICamApiHoleFeature\>\)

Taper angle of the hole wall (degrees).

```csharp
public static double TaperAngle(this ComWrapper<ICamApiHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleFeature](CAMAPI.FeatureFinder.ICamApiHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_ThreadHeight_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiHoleFeature__"></a> ThreadHeight\(ComWrapper<ICamApiHoleFeature\>\)

Thread depth.

```csharp
public static double ThreadHeight(this ComWrapper<ICamApiHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleFeature](CAMAPI.FeatureFinder.ICamApiHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_ThreadOD_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiHoleFeature__"></a> ThreadOD\(ComWrapper<ICamApiHoleFeature\>\)

Thread outer diameter (0 if no thread).

```csharp
public static double ThreadOD(this ComWrapper<ICamApiHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleFeature](CAMAPI.FeatureFinder.ICamApiHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_ThreadZMax_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiHoleFeature__"></a> ThreadZMax\(ComWrapper<ICamApiHoleFeature\>\)

Maximum Z of the thread in feature LCS.

```csharp
public static double ThreadZMax(this ComWrapper<ICamApiHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleFeature](CAMAPI.FeatureFinder.ICamApiHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_ThreadZMin_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiHoleFeature__"></a> ThreadZMin\(ComWrapper<ICamApiHoleFeature\>\)

Minimum Z of the thread in feature LCS.

```csharp
public static double ThreadZMin(this ComWrapper<ICamApiHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleFeature](CAMAPI.FeatureFinder.ICamApiHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_TipAngle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiHoleFeature__"></a> TipAngle\(ComWrapper<ICamApiHoleFeature\>\)

Tip angle of the drill point (degrees), 0 for flat bottom.

```csharp
public static double TipAngle(this ComWrapper<ICamApiHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleFeature](CAMAPI.FeatureFinder.ICamApiHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureSubtypesHelper_TopRc_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiHoleFeature__"></a> TopRc\(ComWrapper<ICamApiHoleFeature\>\)

Corner radius at the top of the hole.

```csharp
public static double TopRc(this ComWrapper<ICamApiHoleFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleFeature](CAMAPI.FeatureFinder.ICamApiHoleFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

