# <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper"></a> Class Feature25DHelper

Namespace: [CAMAPI.DotnetHelper.Feature25D](CAMAPI.DotnetHelper.Feature25D.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for features of SCAD drawings (CAMAPI.Feature25D): [ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md) (FeatureType
caft25DOutline..caft25DTurned; its shape and turned surfaces — GetRectangle, GetSlot, GetTurned),
[ICamApi25DPart](CAMAPI.Feature25D.ICamApi25DPart.md) (caft25DPart) and their parts — levels,
loops, surfaces of a turned feature, annotations with their binding (the annotation itself — PmiHelper and the other
[Pmi](CAMAPI.Pmi.md) helpers). Geometry is in the feature LCS ([Lcs(ComWrapper\<ICamApiFeature\>)](CAMAPI.DotnetHelper.FeatureHelper.md#CAMAPI_DotnetHelper_FeatureHelper_Lcs_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__)), project units, angles in degrees;
conventions — see [ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md). Strings are never null (empty when absent);
an absent object is a wrapper with <code>.IsNull</code>. Generated from CAMAPI.Feature25D.idl.

```csharp
public static class Feature25DHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Feature25DHelper](CAMAPI.DotnetHelper.Feature25D.Feature25DHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_As25DFeature_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> As25DFeature\(ComWrapper<ICamApiFeature\>\)

Returns the feature as [ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md). Check <code>.IsNull</code> if not a feature of a SCAD drawing.

```csharp
public static ComWrapper<ICamApi25DFeature> As25DFeature(this ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md)\>

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_As25DPart_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> As25DPart\(ComWrapper<ICamApiFeature\>\)

Returns the feature as [ICamApi25DPart](CAMAPI.Feature25D.ICamApi25DPart.md). Check <code>.IsNull</code> if not the part of a SCAD drawing.

```csharp
public static ComWrapper<ICamApi25DPart> As25DPart(this ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DPart](CAMAPI.Feature25D.ICamApi25DPart.md)\>

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_Assumption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DFeature__System_Int32_"></a> Assumption\(ComWrapper<ICamApi25DFeature\>, int\)

Assumption Index, for the log

```csharp
public static string Assumption(this ComWrapper<ICamApi25DFeature> c, int index)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_AssumptionCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DFeature__"></a> AssumptionCount\(ComWrapper<ICamApi25DFeature\>\)

Assumptions made by the analysis

```csharp
public static int AssumptionCount(this ComWrapper<ICamApi25DFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_BindMethod_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DPmiBinding__"></a> BindMethod\(ComWrapper<ICamApi25DPmiBinding\>\)

How the annotation was bound

```csharp
public static TCamApi25DBindMethod BindMethod(this ComWrapper<ICamApi25DPmiBinding> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DPmiBinding](CAMAPI.Feature25D.ICamApi25DPmiBinding.md)\>

#### Returns

 [TCamApi25DBindMethod](CAMAPI.Feature25D.TCamApi25DBindMethod.md)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_CircleDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DLoop__"></a> CircleDiameter\(ComWrapper<ICamApi25DLoop\>\)

The loop, outer or an island, is one full circle: its diameter (a step of a hole, a round island); otherwise 0

```csharp
public static double CircleDiameter(this ComWrapper<ICamApi25DLoop> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DLoop](CAMAPI.Feature25D.ICamApi25DLoop.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_Confidence_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DPmiBinding__"></a> Confidence\(ComWrapper<ICamApi25DPmiBinding\>\)

Confidence of the binding, 0..1

```csharp
public static double Confidence(this ComWrapper<ICamApi25DPmiBinding> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DPmiBinding](CAMAPI.Feature25D.ICamApi25DPmiBinding.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_CornerRadius_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DRectangle__"></a> CornerRadius\(ComWrapper<ICamApi25DRectangle\>\)

Corner radius; 0 for ca25shRectangle

```csharp
public static double CornerRadius(this ComWrapper<ICamApi25DRectangle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DRectangle](CAMAPI.Feature25D.ICamApi25DRectangle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_Direction_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DRectangle__"></a> Direction\(ComWrapper<ICamApi25DRectangle\>\)

Direction of the length from LCS X, counterclockwise looking from +Z, 0..180

```csharp
public static double Direction(this ComWrapper<ICamApi25DRectangle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DRectangle](CAMAPI.Feature25D.ICamApi25DRectangle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_Direction_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DSlot__"></a> Direction\(ComWrapper<ICamApi25DSlot\>\)

Direction of the length from LCS X, counterclockwise looking from +Z, 0..180

```csharp
public static double Direction(this ComWrapper<ICamApi25DSlot> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DSlot](CAMAPI.Feature25D.ICamApi25DSlot.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_DrawingFeatureId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DFeature__"></a> DrawingFeatureId\(ComWrapper<ICamApi25DFeature\>\)

Number of the feature in the drawing model; kept on repeated analysis, as ICamApiFeature.Id

```csharp
public static int DrawingFeatureId(this ComWrapper<ICamApi25DFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_DrawingNode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DFeature__"></a> DrawingNode\(ComWrapper<ICamApi25DFeature\>\)

Full name of the drawing node in the geometry tree; the same at the part of the drawing ([ICamApi25DPart](CAMAPI.Feature25D.ICamApi25DPart.md))

```csharp
public static string DrawingNode(this ComWrapper<ICamApi25DFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_DrawingNode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DPart__"></a> DrawingNode\(ComWrapper<ICamApi25DPart\>\)

Full name of the drawing node in the geometry tree; the same at the features of the drawing

```csharp
public static string DrawingNode(this ComWrapper<ICamApi25DPart> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DPart](CAMAPI.Feature25D.ICamApi25DPart.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_EndRadius_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DSpan__"></a> EndRadius\(ComWrapper<ICamApi25DSpan\>\)

Radius at EndZ

```csharp
public static double EndRadius(this ComWrapper<ICamApi25DSpan> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DSpan](CAMAPI.Feature25D.ICamApi25DSpan.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_EndZ_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DSpan__"></a> EndZ\(ComWrapper<ICamApi25DSpan\>\)

End along the axis

```csharp
public static double EndZ(this ComWrapper<ICamApi25DSpan> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DSpan](CAMAPI.Feature25D.ICamApi25DSpan.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_GetCallout_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DFeature__"></a> GetCallout\(ComWrapper<ICamApi25DFeature\>\)

Summary of the callouts of the feature as the drawing analysis resolved them: the thread (an assumed one too, without a designation on the drawing - see Assumption), the screw, the depth, through, counterbore, countersink, chamfer, the diameter with its fit; values as written. The thread is ICamApiPmiThreadDesignation on the same object. The annotations it is made from - [Pmi](CAMAPI.Pmi.md). nil - the drawing gives nothing (the outer contour of the part gives only its chamfer)

```csharp
public static ComWrapper<ICamApiPmiCallout> GetCallout(this ComWrapper<ICamApi25DFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiCallout](CAMAPI.Pmi.ICamApiPmiCallout.md)\>

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_GetCurve_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DLoop__"></a> GetCurve\(ComWrapper<ICamApi25DLoop\>\)

The loop in the feature LCS, at Z = Height of its level: lines and arcs. A new copy on every call (the caller may change it, e.g. Inverse); nil - the loop could not be built, SegmentCount is 0 then

```csharp
public static ComWrapper<ICamApiCurve> GetCurve(this ComWrapper<ICamApi25DLoop> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DLoop](CAMAPI.Feature25D.ICamApi25DLoop.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve](CAMAPI.CurveTypes.ICamApiCurve.md)\>

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_GetIsland_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DLevel__System_Int32_"></a> GetIsland\(ComWrapper<ICamApi25DLevel\>, int\)

Island Index of the section

```csharp
public static ComWrapper<ICamApi25DLoop> GetIsland(this ComWrapper<ICamApi25DLevel> c, int index)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DLevel](CAMAPI.Feature25D.ICamApi25DLevel.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DLoop](CAMAPI.Feature25D.ICamApi25DLoop.md)\>

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_GetLevel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DFeature__System_Int32_"></a> GetLevel\(ComWrapper<ICamApi25DFeature\>, int\)

Level Index

```csharp
public static ComWrapper<ICamApi25DLevel> GetLevel(this ComWrapper<ICamApi25DFeature> c, int index)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DLevel](CAMAPI.Feature25D.ICamApi25DLevel.md)\>

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_GetOuter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DLevel__"></a> GetOuter\(ComWrapper<ICamApi25DLevel\>\)

Outer loop of the section down to the next level (the same as above, if the walls go on); nil - no section (the last level)

```csharp
public static ComWrapper<ICamApi25DLoop> GetOuter(this ComWrapper<ICamApi25DLevel> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DLevel](CAMAPI.Feature25D.ICamApi25DLevel.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DLoop](CAMAPI.Feature25D.ICamApi25DLoop.md)\>

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_GetPmi_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DPmiBinding__"></a> GetPmi\(ComWrapper<ICamApi25DPmiBinding\>\)

The annotation as it was when the drawing was exported (CAMAPI.Pmi; the interface of its Kind and [ICamApiPmiCallout](CAMAPI.Pmi.ICamApiPmiCallout.md), ICamApiPmiThreadDesignation, when the drawing gives them, on the same object); not nil

```csharp
public static ComWrapper<ICamApiPmi> GetPmi(this ComWrapper<ICamApi25DPmiBinding> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DPmiBinding](CAMAPI.Feature25D.ICamApi25DPmiBinding.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmi](CAMAPI.Pmi.ICamApiPmi.md)\>

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_GetPmi_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DFeature__System_Int32_"></a> GetPmi\(ComWrapper<ICamApi25DFeature\>, int\)

Annotation Index

```csharp
public static ComWrapper<ICamApi25DPmiBinding> GetPmi(this ComWrapper<ICamApi25DFeature> c, int index)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DPmiBinding](CAMAPI.Feature25D.ICamApi25DPmiBinding.md)\>

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_GetPmi_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DPart__System_Int32_"></a> GetPmi\(ComWrapper<ICamApi25DPart\>, int\)

Annotation Index

```csharp
public static ComWrapper<ICamApi25DPmiBinding> GetPmi(this ComWrapper<ICamApi25DPart> c, int index)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DPart](CAMAPI.Feature25D.ICamApi25DPart.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DPmiBinding](CAMAPI.Feature25D.ICamApi25DPmiBinding.md)\>

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_GetRectangle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DFeature__"></a> GetRectangle\(ComWrapper<ICamApi25DFeature\>\)

Shape ca25shRectangle, ca25shRoundedRectangle: its sizes; nil otherwise

```csharp
public static ComWrapper<ICamApi25DRectangle> GetRectangle(this ComWrapper<ICamApi25DFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DRectangle](CAMAPI.Feature25D.ICamApi25DRectangle.md)\>

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_GetSlot_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DFeature__"></a> GetSlot\(ComWrapper<ICamApi25DFeature\>\)

Shape ca25shSlot: its sizes; nil otherwise

```csharp
public static ComWrapper<ICamApi25DSlot> GetSlot(this ComWrapper<ICamApi25DFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DSlot](CAMAPI.Feature25D.ICamApi25DSlot.md)\>

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_GetSpan_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DTurned__System_Int32_"></a> GetSpan\(ComWrapper<ICamApi25DTurned\>, int\)

Surface Index

```csharp
public static ComWrapper<ICamApi25DSpan> GetSpan(this ComWrapper<ICamApi25DTurned> c, int index)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DTurned](CAMAPI.Feature25D.ICamApi25DTurned.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DSpan](CAMAPI.Feature25D.ICamApi25DSpan.md)\>

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_GetTurned_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DFeature__"></a> GetTurned\(ComWrapper<ICamApi25DFeature\>\)

Turned feature (caft25DTurned): title and surfaces; nil otherwise

```csharp
public static ComWrapper<ICamApi25DTurned> GetTurned(this ComWrapper<ICamApi25DFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DTurned](CAMAPI.Feature25D.ICamApi25DTurned.md)\>

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_Height_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DLevel__"></a> Height\(ComWrapper<ICamApi25DLevel\>\)

Height along the LCS Z axis, resolved: stock levels - by the stock of the drawing (ICamApi25DPart.Thickness). The client may recompute it by its own stock using Reference and Offset (see [TCamApi25DLevelReference](CAMAPI.Feature25D.TCamApi25DLevelReference.md): the reference is taken along this feature's Z axis)

```csharp
public static double Height(this ComWrapper<ICamApi25DLevel> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DLevel](CAMAPI.Feature25D.ICamApi25DLevel.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_IsAmbiguous_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DLevel__"></a> IsAmbiguous\(ComWrapper<ICamApi25DLevel\>\)

The views of the drawing disagree about the level

```csharp
public static bool IsAmbiguous(this ComWrapper<ICamApi25DLevel> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DLevel](CAMAPI.Feature25D.ICamApi25DLevel.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_IsAmbiguous_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DFeature__"></a> IsAmbiguous\(ComWrapper<ICamApi25DFeature\>\)

The views of the drawing disagree about some level

```csharp
public static bool IsAmbiguous(this ComWrapper<ICamApi25DFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_IsAnalyzed_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DPart__"></a> IsAnalyzed\(ComWrapper<ICamApi25DPart\>\)

The drawing was analyzed

```csharp
public static bool IsAnalyzed(this ComWrapper<ICamApi25DPart> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DPart](CAMAPI.Feature25D.ICamApi25DPart.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_IsIncomplete_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DFeature__"></a> IsIncomplete\(ComWrapper<ICamApi25DFeature\>\)

Some level is an assumption (see Assumption)

```csharp
public static bool IsIncomplete(this ComWrapper<ICamApi25DFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_IsInner_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DSpan__"></a> IsInner\(ComWrapper<ICamApi25DSpan\>\)

Inner surface (a bore)

```csharp
public static bool IsInner(this ComWrapper<ICamApi25DSpan> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DSpan](CAMAPI.Feature25D.ICamApi25DSpan.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_IsKnown_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DLevel__"></a> IsKnown\(ComWrapper<ICamApi25DLevel\>\)

False - the drawing does not define the level, the height is an assumption

```csharp
public static bool IsKnown(this ComWrapper<ICamApi25DLevel> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DLevel](CAMAPI.Feature25D.ICamApi25DLevel.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_IslandCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DLevel__"></a> IslandCount\(ComWrapper<ICamApi25DLevel\>\)

Islands of the section; none without Outer

```csharp
public static int IslandCount(this ComWrapper<ICamApi25DLevel> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DLevel](CAMAPI.Feature25D.ICamApi25DLevel.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_Length_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DRectangle__"></a> Length\(ComWrapper<ICamApi25DRectangle\>\)

Length: the longer side

```csharp
public static double Length(this ComWrapper<ICamApi25DRectangle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DRectangle](CAMAPI.Feature25D.ICamApi25DRectangle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_Length_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DSlot__"></a> Length\(ComWrapper<ICamApi25DSlot\>\)

Length from end to end

```csharp
public static double Length(this ComWrapper<ICamApi25DSlot> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DSlot](CAMAPI.Feature25D.ICamApi25DSlot.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_LevelCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DFeature__"></a> LevelCount\(ComWrapper<ICamApi25DFeature\>\)

Levels from the top, heights decrease; the section of level i lies between levels i and i+1

```csharp
public static int LevelCount(this ComWrapper<ICamApi25DFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_Note_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DPmiBinding__"></a> Note\(ComWrapper<ICamApi25DPmiBinding\>\)

Mismatch with the geometry or with the count, for the log (see [ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md)); empty - none

```csharp
public static string Note(this ComWrapper<ICamApi25DPmiBinding> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DPmiBinding](CAMAPI.Feature25D.ICamApi25DPmiBinding.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_Offset_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DLevel__"></a> Offset\(ComWrapper<ICamApi25DLevel\>\)

Offset from the reference (ca25lrValue - the same as Height)

```csharp
public static double Offset(this ComWrapper<ICamApi25DLevel> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DLevel](CAMAPI.Feature25D.ICamApi25DLevel.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_Parameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DPmiBinding__"></a> Parameter\(ComWrapper<ICamApi25DPmiBinding\>\)

What the annotation defines

```csharp
public static TCamApi25DPmiParameter Parameter(this ComWrapper<ICamApi25DPmiBinding> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DPmiBinding](CAMAPI.Feature25D.ICamApi25DPmiBinding.md)\>

#### Returns

 [TCamApi25DPmiParameter](CAMAPI.Feature25D.TCamApi25DPmiParameter.md)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_ParameterIndex_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DPmiBinding__"></a> ParameterIndex\(ComWrapper<ICamApi25DPmiBinding\>\)

For ca25ppDiameter - the level whose loop is the circle of that diameter, for ca25ppDepth, ca25ppHeight - the level (ICamApi25DFeature.Level), for ca25ppDimensionSurface - the dimension in the [Pmi](CAMAPI.Pmi.md) of the feature; -1 otherwise or not known

```csharp
public static int ParameterIndex(this ComWrapper<ICamApi25DPmiBinding> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DPmiBinding](CAMAPI.Feature25D.ICamApi25DPmiBinding.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_PlaceCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DFeature__"></a> PlaceCount\(ComWrapper<ICamApi25DFeature\>\)

Members of the feature (an array 4X...; one member - a single feature): a point p of the loops goes to R(PlaceRotation[i]) p + (PlaceOffsetX[i], PlaceOffsetY[i]) in the LCS XY plane - the rotation about the LCS origin, counterclockwise looking from +Z, then the offset. Member 0 - zero rotation and offset

```csharp
public static int PlaceCount(this ComWrapper<ICamApi25DFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_PlaceOffsetX_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DFeature__System_Int32_"></a> PlaceOffsetX\(ComWrapper<ICamApi25DFeature\>, int\)

Offset of member Index along LCS X

```csharp
public static double PlaceOffsetX(this ComWrapper<ICamApi25DFeature> c, int index)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_PlaceOffsetY_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DFeature__System_Int32_"></a> PlaceOffsetY\(ComWrapper<ICamApi25DFeature\>, int\)

Offset of member Index along LCS Y

```csharp
public static double PlaceOffsetY(this ComWrapper<ICamApi25DFeature> c, int index)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_PlaceRotation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DFeature__System_Int32_"></a> PlaceRotation\(ComWrapper<ICamApi25DFeature\>, int\)

Rotation of member Index

```csharp
public static double PlaceRotation(this ComWrapper<ICamApi25DFeature> c, int index)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_PlaneId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DFeature__"></a> PlaneId\(ComWrapper<ICamApi25DFeature\>\)

Drawing plane in SCAD

```csharp
public static long PlaneId(this ComWrapper<ICamApi25DFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_PlaneId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DPart__"></a> PlaneId\(ComWrapper<ICamApi25DPart\>\)

Drawing plane in SCAD

```csharp
public static long PlaneId(this ComWrapper<ICamApi25DPart> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DPart](CAMAPI.Feature25D.ICamApi25DPart.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_PmiCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DFeature__"></a> PmiCount\(ComWrapper<ICamApi25DFeature\>\)

Annotations of the feature with their roles

```csharp
public static int PmiCount(this ComWrapper<ICamApi25DFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_PmiCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DPart__"></a> PmiCount\(ComWrapper<ICamApi25DPart\>\)

General annotations of the part: general roughness, technical requirements (BindMethod ca25bmGeneral)

```csharp
public static int PmiCount(this ComWrapper<ICamApi25DPart> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DPart](CAMAPI.Feature25D.ICamApi25DPart.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_Reference_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DLevel__"></a> Reference\(ComWrapper<ICamApi25DLevel\>\)

What the height is measured from

```csharp
public static TCamApi25DLevelReference Reference(this ComWrapper<ICamApi25DLevel> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DLevel](CAMAPI.Feature25D.ICamApi25DLevel.md)\>

#### Returns

 [TCamApi25DLevelReference](CAMAPI.Feature25D.TCamApi25DLevelReference.md)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_ReferenceFeatureId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DLevel__"></a> ReferenceFeatureId\(ComWrapper<ICamApi25DLevel\>\)

ca25lrFeature: Id of that feature (ICamApiFeature.Id); empty otherwise, and while the SCAD project of a feature read from an old file is not known

```csharp
public static string ReferenceFeatureId(this ComWrapper<ICamApi25DLevel> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DLevel](CAMAPI.Feature25D.ICamApi25DLevel.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_ReferenceLevel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DLevel__"></a> ReferenceLevel\(ComWrapper<ICamApi25DLevel\>\)

ca25lrFeature: index of its level; -1 otherwise

```csharp
public static int ReferenceLevel(this ComWrapper<ICamApi25DLevel> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DLevel](CAMAPI.Feature25D.ICamApi25DLevel.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_Role_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DPmiBinding__"></a> Role\(ComWrapper<ICamApi25DPmiBinding\>\)

What the annotation gives to the feature

```csharp
public static TCamApi25DPmiRole Role(this ComWrapper<ICamApi25DPmiBinding> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DPmiBinding](CAMAPI.Feature25D.ICamApi25DPmiBinding.md)\>

#### Returns

 [TCamApi25DPmiRole](CAMAPI.Feature25D.TCamApi25DPmiRole.md)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_SegmentBottomEdgeSize_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DLoop__System_Int32_"></a> SegmentBottomEdgeSize\(ComWrapper<ICamApi25DLoop\>, int\)

Size of the treatment of the lower edge; 0 - none

```csharp
public static double SegmentBottomEdgeSize(this ComWrapper<ICamApi25DLoop> c, int index)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DLoop](CAMAPI.Feature25D.ICamApi25DLoop.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_SegmentBottomEdgeTreatment_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DLoop__System_Int32_"></a> SegmentBottomEdgeTreatment\(ComWrapper<ICamApi25DLoop\>, int\)

Treatment of the lower edge of the wall

```csharp
public static TCamApi25DEdgeTreatment SegmentBottomEdgeTreatment(this ComWrapper<ICamApi25DLoop> c, int index)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DLoop](CAMAPI.Feature25D.ICamApi25DLoop.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TCamApi25DEdgeTreatment](CAMAPI.Feature25D.TCamApi25DEdgeTreatment.md)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_SegmentCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DLoop__"></a> SegmentCount\(ComWrapper<ICamApi25DLoop\>\)

Segments of the loop as in the drawing (a full circle is one segment)

```csharp
public static int SegmentCount(this ComWrapper<ICamApi25DLoop> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DLoop](CAMAPI.Feature25D.ICamApi25DLoop.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_SegmentDraftAngle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DLoop__System_Int32_"></a> SegmentDraftAngle\(ComWrapper<ICamApi25DLoop\>, int\)

Wall draft from the Z axis: 0 - vertical, &gt; 0 - the section narrows with depth

```csharp
public static double SegmentDraftAngle(this ComWrapper<ICamApi25DLoop> c, int index)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DLoop](CAMAPI.Feature25D.ICamApi25DLoop.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_SegmentEndParameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DLoop__System_Int32_"></a> SegmentEndParameter\(ComWrapper<ICamApi25DLoop\>, int\)

Curve parameter where segment Index ends (see SegmentStartParameter)

```csharp
public static double SegmentEndParameter(this ComWrapper<ICamApi25DLoop> c, int index)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DLoop](CAMAPI.Feature25D.ICamApi25DLoop.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_SegmentIsOpen_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DLoop__System_Int32_"></a> SegmentIsOpen\(ComWrapper<ICamApi25DLoop\>, int\)

Open side: no wall, the tool enters from outside

```csharp
public static bool SegmentIsOpen(this ComWrapper<ICamApi25DLoop> c, int index)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DLoop](CAMAPI.Feature25D.ICamApi25DLoop.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_SegmentStartParameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DLoop__System_Int32_"></a> SegmentStartParameter\(ComWrapper<ICamApi25DLoop\>, int\)

Curve parameter where segment Index starts. Segment i is the part of the curve (GetCurve, as it is given, before any change by the caller) from SegmentStartParameter[i] to SegmentEndParameter[i] along the curve. One segment may cross the seam of the curve (it is not always at a segment end): End &lt; Start means Start..TMax, then TMin..End. A one-segment loop (a circle) is TMin..TMax or, when End = Start, the whole curve from Start

```csharp
public static double SegmentStartParameter(this ComWrapper<ICamApi25DLoop> c, int index)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DLoop](CAMAPI.Feature25D.ICamApi25DLoop.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_SegmentTopEdgeSize_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DLoop__System_Int32_"></a> SegmentTopEdgeSize\(ComWrapper<ICamApi25DLoop\>, int\)

Size of the treatment of the upper edge: chamfer leg or fillet radius; 0 - none

```csharp
public static double SegmentTopEdgeSize(this ComWrapper<ICamApi25DLoop> c, int index)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DLoop](CAMAPI.Feature25D.ICamApi25DLoop.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_SegmentTopEdgeTreatment_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DLoop__System_Int32_"></a> SegmentTopEdgeTreatment\(ComWrapper<ICamApi25DLoop\>, int\)

Treatment of the upper edge of the wall

```csharp
public static TCamApi25DEdgeTreatment SegmentTopEdgeTreatment(this ComWrapper<ICamApi25DLoop> c, int index)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DLoop](CAMAPI.Feature25D.ICamApi25DLoop.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TCamApi25DEdgeTreatment](CAMAPI.Feature25D.TCamApi25DEdgeTreatment.md)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_Shape_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DFeature__"></a> Shape\(ComWrapper<ICamApi25DFeature\>\)

Shape of the section

```csharp
public static TCamApi25DShape Shape(this ComWrapper<ICamApi25DFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md)\>

#### Returns

 [TCamApi25DShape](CAMAPI.Feature25D.TCamApi25DShape.md)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_Size_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DPart__"></a> Size\(ComWrapper<ICamApi25DPart\>\)

Part extents: X, Y - of the main view, Z - the same as Thickness

```csharp
public static TST3DPoint Size(this ComWrapper<ICamApi25DPart> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DPart](CAMAPI.Feature25D.ICamApi25DPart.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_SourceObjectCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DFeature__"></a> SourceObjectCount\(ComWrapper<ICamApi25DFeature\>\)

Drawing objects the feature was found from: edges and annotations

```csharp
public static int SourceObjectCount(this ComWrapper<ICamApi25DFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_SourceObjectId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DPmiBinding__"></a> SourceObjectId\(ComWrapper<ICamApi25DPmiBinding\>\)

Drawing object of the annotation; -1 - none (a hole table row without a tag)

```csharp
public static long SourceObjectId(this ComWrapper<ICamApi25DPmiBinding> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DPmiBinding](CAMAPI.Feature25D.ICamApi25DPmiBinding.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_SourceObjectId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DFeature__System_Int32_"></a> SourceObjectId\(ComWrapper<ICamApi25DFeature\>, int\)

Drawing object Index

```csharp
public static long SourceObjectId(this ComWrapper<ICamApi25DFeature> c, int index)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_SpanCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DTurned__"></a> SpanCount\(ComWrapper<ICamApi25DTurned\>\)

Surfaces along the axis

```csharp
public static int SpanCount(this ComWrapper<ICamApi25DTurned> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DTurned](CAMAPI.Feature25D.ICamApi25DTurned.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_StartRadius_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DSpan__"></a> StartRadius\(ComWrapper<ICamApi25DSpan\>\)

Radius at StartZ

```csharp
public static double StartRadius(this ComWrapper<ICamApi25DSpan> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DSpan](CAMAPI.Feature25D.ICamApi25DSpan.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_StartZ_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DSpan__"></a> StartZ\(ComWrapper<ICamApi25DSpan\>\)

Start along the axis

```csharp
public static double StartZ(this ComWrapper<ICamApi25DSpan> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DSpan](CAMAPI.Feature25D.ICamApi25DSpan.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_TextUnits_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DPart__"></a> TextUnits\(ComWrapper<ICamApi25DPart\>\)

Units of the drawing text: what a number written without a unit is in - the units of the file the drawing was imported from; pwuNone - not known (a drawing made in SCAD: project units) or neither mm nor inches. Values in project units - ICamApiPmiValue.NominalInProjectUnits

```csharp
public static TCamApiPmiWrittenUnits TextUnits(this ComWrapper<ICamApi25DPart> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DPart](CAMAPI.Feature25D.ICamApi25DPart.md)\>

#### Returns

 [TCamApiPmiWrittenUnits](CAMAPI.Pmi.TCamApiPmiWrittenUnits.md)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_Thickness_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DPart__"></a> Thickness\(ComWrapper<ICamApi25DPart\>\)

Stock thickness along Z; 0 - not defined

```csharp
public static double Thickness(this ComWrapper<ICamApi25DPart> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DPart](CAMAPI.Feature25D.ICamApi25DPart.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_ThreadLength_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DFeature__"></a> ThreadLength\(ComWrapper<ICamApi25DFeature\>\)

Length of the thread from the entry along Z by the drawing geometry; 0 - no thread or it goes the full depth

```csharp
public static double ThreadLength(this ComWrapper<ICamApi25DFeature> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_Title_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DTurned__"></a> Title\(ComWrapper<ICamApi25DTurned\>\)

Title made by the drawing analysis, for the log (see [ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md))

```csharp
public static string Title(this ComWrapper<ICamApi25DTurned> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DTurned](CAMAPI.Feature25D.ICamApi25DTurned.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_TitleBlockField_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DPmiBinding__"></a> TitleBlockField\(ComWrapper<ICamApi25DPmiBinding\>\)

For ca25ppTitleBlock - the name of the field of the title block (material, mass...); empty otherwise

```csharp
public static string TitleBlockField(this ComWrapper<ICamApi25DPmiBinding> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DPmiBinding](CAMAPI.Feature25D.ICamApi25DPmiBinding.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_Width_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DRectangle__"></a> Width\(ComWrapper<ICamApi25DRectangle\>\)

Width: the shorter side

```csharp
public static double Width(this ComWrapper<ICamApi25DRectangle> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DRectangle](CAMAPI.Feature25D.ICamApi25DRectangle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Feature25D_Feature25DHelper_Width_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Feature25D_ICamApi25DSlot__"></a> Width\(ComWrapper<ICamApi25DSlot\>\)

Width: the diameter of the ends

```csharp
public static double Width(this ComWrapper<ICamApi25DSlot> c)
```

#### Parameters

`c` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApi25DSlot](CAMAPI.Feature25D.ICamApi25DSlot.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

