# <a id="CAMAPI_DotnetHelper_FeatureHelper"></a> Class FeatureHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md) and its specialised sub-interfaces.
Use <code>AsHoleFeature</code>, <code>AsPocketFeature</code>, etc. to obtain a typed wrapper
via QueryInterface.

```csharp
public static class FeatureHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FeatureHelper](CAMAPI.DotnetHelper.FeatureHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_FeatureHelper_AsChamferFeature_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> AsChamferFeature\(ComWrapper<ICamApiFeature\>\)

Returns the feature as [ICamApiChamferFeature](CAMAPI.FeatureFinder.ICamApiChamferFeature.md). Check <code>.IsNull</code> if not a chamfer.

```csharp
public static ComWrapper<ICamApiChamferFeature> AsChamferFeature(this ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiChamferFeature](CAMAPI.FeatureFinder.ICamApiChamferFeature.md)\>

### <a id="CAMAPI_DotnetHelper_FeatureHelper_AsComplexHoleFeature_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> AsComplexHoleFeature\(ComWrapper<ICamApiFeature\>\)

Returns the feature as [ICamApiComplexHoleFeature](CAMAPI.FeatureFinder.ICamApiComplexHoleFeature.md). Check <code>.IsNull</code> if not a complex hole.

```csharp
public static ComWrapper<ICamApiComplexHoleFeature> AsComplexHoleFeature(this ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiComplexHoleFeature](CAMAPI.FeatureFinder.ICamApiComplexHoleFeature.md)\>

### <a id="CAMAPI_DotnetHelper_FeatureHelper_AsEdgeFeature_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> AsEdgeFeature\(ComWrapper<ICamApiFeature\>\)

Returns the feature as [ICamApiEdgeFeature](CAMAPI.FeatureFinder.ICamApiEdgeFeature.md). Check <code>.IsNull</code> if not a loop/edge feature.

```csharp
public static ComWrapper<ICamApiEdgeFeature> AsEdgeFeature(this ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiEdgeFeature](CAMAPI.FeatureFinder.ICamApiEdgeFeature.md)\>

### <a id="CAMAPI_DotnetHelper_FeatureHelper_AsFilletFeature_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> AsFilletFeature\(ComWrapper<ICamApiFeature\>\)

Returns the feature as [ICamApiFilletFeature](CAMAPI.FeatureFinder.ICamApiFilletFeature.md). Check <code>.IsNull</code> if not a fillet.

```csharp
public static ComWrapper<ICamApiFilletFeature> AsFilletFeature(this ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFilletFeature](CAMAPI.FeatureFinder.ICamApiFilletFeature.md)\>

### <a id="CAMAPI_DotnetHelper_FeatureHelper_AsHoleFeature_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> AsHoleFeature\(ComWrapper<ICamApiFeature\>\)

Returns the feature as [ICamApiHoleFeature](CAMAPI.FeatureFinder.ICamApiHoleFeature.md). Check <code>.IsNull</code> if not a hole.

```csharp
public static ComWrapper<ICamApiHoleFeature> AsHoleFeature(this ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleFeature](CAMAPI.FeatureFinder.ICamApiHoleFeature.md)\>

### <a id="CAMAPI_DotnetHelper_FeatureHelper_AsPlaneFeature_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> AsPlaneFeature\(ComWrapper<ICamApiFeature\>\)

Returns the feature as [ICamApiPlaneFeature](CAMAPI.FeatureFinder.ICamApiPlaneFeature.md). Check <code>.IsNull</code> if not a plane.

```csharp
public static ComWrapper<ICamApiPlaneFeature> AsPlaneFeature(this ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPlaneFeature](CAMAPI.FeatureFinder.ICamApiPlaneFeature.md)\>

### <a id="CAMAPI_DotnetHelper_FeatureHelper_AsPocketFeature_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> AsPocketFeature\(ComWrapper<ICamApiFeature\>\)

Returns the feature as [ICamApiPocketFeature](CAMAPI.FeatureFinder.ICamApiPocketFeature.md). Check <code>.IsNull</code> if not a pocket/boss/side.

```csharp
public static ComWrapper<ICamApiPocketFeature> AsPocketFeature(this ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPocketFeature](CAMAPI.FeatureFinder.ICamApiPocketFeature.md)\>

### <a id="CAMAPI_DotnetHelper_FeatureHelper_AsTangentEdgeFeature_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> AsTangentEdgeFeature\(ComWrapper<ICamApiFeature\>\)

Returns the feature as [ICamApiTangentEdgeFeature](CAMAPI.FeatureFinder.ICamApiTangentEdgeFeature.md). Check <code>.IsNull</code> if not a tangent edge.

```csharp
public static ComWrapper<ICamApiTangentEdgeFeature> AsTangentEdgeFeature(this ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTangentEdgeFeature](CAMAPI.FeatureFinder.ICamApiTangentEdgeFeature.md)\>

### <a id="CAMAPI_DotnetHelper_FeatureHelper_BaseEntityCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> BaseEntityCount\(ComWrapper<ICamApiFeature\>\)

Number of base geometry entities that make up this feature.

```csharp
public static int BaseEntityCount(this ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_FeatureHelper_BaseEntityName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__System_Int32_"></a> BaseEntityName\(ComWrapper<ICamApiFeature\>, int\)

Display name of a base geometry entity (0..BaseEntityCount-1).

```csharp
public static string BaseEntityName(this ComWrapper<ICamApiFeature> featureCom, int index)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_FeatureHelper_BaseEntityNames_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> BaseEntityNames\(ComWrapper<ICamApiFeature\>\)

All base entity names for this feature.

```csharp
public static IReadOnlyList<string> BaseEntityNames(this ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMAPI_DotnetHelper_FeatureHelper_Caption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> Caption\(ComWrapper<ICamApiFeature\>\)

Display caption of the feature.

```csharp
public static string Caption(this ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_FeatureHelper_FeatureType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> FeatureType\(ComWrapper<ICamApiFeature\>\)

Type of the feature.

```csharp
public static TCamApiFeatureType FeatureType(this ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [TCamApiFeatureType](CAMAPI.FeatureFinder.TCamApiFeatureType.md)

### <a id="CAMAPI_DotnetHelper_FeatureHelper_GetSubFeature_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__System_Int32_"></a> GetSubFeature\(ComWrapper<ICamApiFeature\>, int\)

Sub-feature by index (0..SubFeatureCount-1).

```csharp
public static ComWrapper<ICamApiFeature> GetSubFeature(this ComWrapper<ICamApiFeature> featureCom, int index)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

### <a id="CAMAPI_DotnetHelper_FeatureHelper_Highlighted_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> Highlighted\(ComWrapper<ICamApiFeature\>\)

True if the feature's base entities are transiently highlighted in the viewport.

```csharp
public static bool Highlighted(this ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FeatureHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> Id\(ComWrapper<ICamApiFeature\>\)

Unique identifier of the feature.

```csharp
public static string Id(this ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_FeatureHelper_IsMachined_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> IsMachined\(ComWrapper<ICamApiFeature\>\)

True if the feature is marked as machined.

```csharp
public static bool IsMachined(this ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FeatureHelper_IsValid_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> IsValid\(ComWrapper<ICamApiFeature\>\)

True if the feature is geometrically valid.

```csharp
public static bool IsValid(this ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FeatureHelper_Lcs_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> Lcs\(ComWrapper<ICamApiFeature\>\)

Local coordinate system of the feature (axis and position).

```csharp
public static TST3DMatrix Lcs(this ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_FeatureHelper_Selected_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> Selected\(ComWrapper<ICamApiFeature\>\)

True if the feature is selected in the UI.

```csharp
public static bool Selected(this ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FeatureHelper_SetHighlighted_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__System_Boolean_"></a> SetHighlighted\(ComWrapper<ICamApiFeature\>, bool\)

Transiently highlight or unhighlight the feature's base entities in the viewport.
Unlike [SetSelected(ComWrapper\<ICamApiFeature\>, bool)](CAMAPI.DotnetHelper.FeatureHelper.md#CAMAPI_DotnetHelper_FeatureHelper_SetSelected_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__System_Boolean_) it does not change the actual selection, so it is
suitable for hover-preview and is not captured as a macro selection step.

```csharp
public static void SetHighlighted(this ComWrapper<ICamApiFeature> featureCom, bool value)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FeatureHelper_SetSelected_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__System_Boolean_"></a> SetSelected\(ComWrapper<ICamApiFeature\>, bool\)

Select or deselect the feature. Selecting highlights the feature and its base
geometry entities in the viewport.

```csharp
public static void SetSelected(this ComWrapper<ICamApiFeature> featureCom, bool value)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FeatureHelper_Status_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> Status\(ComWrapper<ICamApiFeature\>\)

Status of the feature.

```csharp
public static TCamApiFeatureStatus Status(this ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [TCamApiFeatureStatus](CAMAPI.FeatureFinder.TCamApiFeatureStatus.md)

### <a id="CAMAPI_DotnetHelper_FeatureHelper_SubFeatureCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> SubFeatureCount\(ComWrapper<ICamApiFeature\>\)

Number of sub-features (e.g. steps in a complex hole).

```csharp
public static int SubFeatureCount(this ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_FeatureHelper_ZMax_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> ZMax\(ComWrapper<ICamApiFeature\>\)

Maximum Z coordinate of the feature in its LCS.

```csharp
public static double ZMax(this ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureHelper_ZMin_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> ZMin\(ComWrapper<ICamApiFeature\>\)

Minimum Z coordinate of the feature in its LCS.

```csharp
public static double ZMin(this ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

