# <a id="CAMAPI_DotnetHelper_FeatureFinderHelper"></a> Class FeatureFinderHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiFeatureFinder](CAMAPI.FeatureFinder.ICamApiFeatureFinder.md)

```csharp
public static class FeatureFinderHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FeatureFinderHelper](CAMAPI.DotnetHelper.FeatureFinderHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_FeatureFinderHelper_CancelRecognition_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeatureFinder__"></a> CancelRecognition\(ComWrapper<ICamApiFeatureFinder\>\)

Abort an in-progress background recognition (started by RunRecognition). No-op if nothing
is running. Returns after signalling the cancel; IsUpdating clears once the worker stops.

```csharp
public static void CancelRecognition(this ComWrapper<ICamApiFeatureFinder> featureFinderCom)
```

#### Parameters

`featureFinderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeatureFinder](CAMAPI.FeatureFinder.ICamApiFeatureFinder.md)\>

### <a id="CAMAPI_DotnetHelper_FeatureFinderHelper_GetAllFeatures_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeatureFinder__System_Boolean_"></a> GetAllFeatures\(ComWrapper<ICamApiFeatureFinder\>, bool\)

Features across all setups of the entire model.

```csharp
public static ComWrapper<ICamApiFeatureList> GetAllFeatures(this ComWrapper<ICamApiFeatureFinder> featureFinderCom, bool includeDeleted = false)
```

#### Parameters

`featureFinderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeatureFinder](CAMAPI.FeatureFinder.ICamApiFeatureFinder.md)\>

Feature finder

`includeDeleted` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

When true, includes features with status <code>cafsDeleted</code>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeatureList](CAMAPI.FeatureFinder.ICamApiFeatureList.md)\>

### <a id="CAMAPI_DotnetHelper_FeatureFinderHelper_GetFeatureById_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeatureFinder__System_String_"></a> GetFeatureById\(ComWrapper<ICamApiFeatureFinder\>, string\)

Find a feature by its unique identifier. Returns null if not found.

```csharp
public static ComWrapper<ICamApiFeature>? GetFeatureById(this ComWrapper<ICamApiFeatureFinder> featureFinderCom, string id)
```

#### Parameters

`featureFinderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeatureFinder](CAMAPI.FeatureFinder.ICamApiFeatureFinder.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>?

### <a id="CAMAPI_DotnetHelper_FeatureFinderHelper_GetFeatures_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeatureFinder__System_Boolean_"></a> GetFeatures\(ComWrapper<ICamApiFeatureFinder\>, bool\)

Features of the current part setup.

```csharp
public static ComWrapper<ICamApiFeatureList> GetFeatures(this ComWrapper<ICamApiFeatureFinder> featureFinderCom, bool includeDeleted = false)
```

#### Parameters

`featureFinderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeatureFinder](CAMAPI.FeatureFinder.ICamApiFeatureFinder.md)\>

Feature finder

`includeDeleted` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

When true, includes features with status <code>cafsDeleted</code>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeatureList](CAMAPI.FeatureFinder.ICamApiFeatureList.md)\>

### <a id="CAMAPI_DotnetHelper_FeatureFinderHelper_GetFeaturesByType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeatureFinder__CAMAPI_FeatureFinder_TCamApiFeatureType_"></a> GetFeaturesByType\(ComWrapper<ICamApiFeatureFinder\>, TCamApiFeatureType\)

Features of one type. caft25DOutline..caft25DPart: the features of the SCAD drawings of the part setup;
while recognition runs they are refused with an error (ask again when IsUpdating is false).

```csharp
public static ComWrapper<ICamApiFeatureList> GetFeaturesByType(this ComWrapper<ICamApiFeatureFinder> featureFinderCom, TCamApiFeatureType featureType)
```

#### Parameters

`featureFinderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeatureFinder](CAMAPI.FeatureFinder.ICamApiFeatureFinder.md)\>

`featureType` [TCamApiFeatureType](CAMAPI.FeatureFinder.TCamApiFeatureType.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeatureList](CAMAPI.FeatureFinder.ICamApiFeatureList.md)\>

### <a id="CAMAPI_DotnetHelper_FeatureFinderHelper_GetFeaturesForNode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeatureFinder__System_String_System_Boolean_STTypes_TST3DMatrix_"></a> GetFeaturesForNode\(ComWrapper<ICamApiFeatureFinder\>, string, bool, TST3DMatrix\)

Recognize features for a specific geometry tree node by its full name.
nodeName = ICAMAPIGeometryTreeNode.NodeFullName.

```csharp
public static ComWrapper<ICamApiFeatureList> GetFeaturesForNode(this ComWrapper<ICamApiFeatureFinder> featureFinderCom, string nodeName, bool useRefMatrix = false, TST3DMatrix refMatrix = default)
```

#### Parameters

`featureFinderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeatureFinder](CAMAPI.FeatureFinder.ICamApiFeatureFinder.md)\>

`nodeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`useRefMatrix` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`refMatrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeatureList](CAMAPI.FeatureFinder.ICamApiFeatureList.md)\>

### <a id="CAMAPI_DotnetHelper_FeatureFinderHelper_GetFeaturesForSelected_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeatureFinder__"></a> GetFeaturesForSelected\(ComWrapper<ICamApiFeatureFinder\>\)

Recognize candidate features for the currently selected geometry tree nodes.

```csharp
public static ComWrapper<ICamApiFeatureList> GetFeaturesForSelected(this ComWrapper<ICamApiFeatureFinder> featureFinderCom)
```

#### Parameters

`featureFinderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeatureFinder](CAMAPI.FeatureFinder.ICamApiFeatureFinder.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeatureList](CAMAPI.FeatureFinder.ICamApiFeatureList.md)\>

### <a id="CAMAPI_DotnetHelper_FeatureFinderHelper_GetSelectedFeatures_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeatureFinder__"></a> GetSelectedFeatures\(ComWrapper<ICamApiFeatureFinder\>\)

Currently selected features

```csharp
public static ComWrapper<ICamApiFeatureList> GetSelectedFeatures(this ComWrapper<ICamApiFeatureFinder> featureFinderCom)
```

#### Parameters

`featureFinderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeatureFinder](CAMAPI.FeatureFinder.ICamApiFeatureFinder.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeatureList](CAMAPI.FeatureFinder.ICamApiFeatureList.md)\>

### <a id="CAMAPI_DotnetHelper_FeatureFinderHelper_IsUpdating_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeatureFinder__"></a> IsUpdating\(ComWrapper<ICamApiFeatureFinder\>\)

True while feature recognition is running in background

```csharp
public static bool IsUpdating(this ComWrapper<ICamApiFeatureFinder> featureFinderCom)
```

#### Parameters

`featureFinderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeatureFinder](CAMAPI.FeatureFinder.ICamApiFeatureFinder.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FeatureFinderHelper_RecognitionProgress_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeatureFinder__"></a> RecognitionProgress\(ComWrapper<ICamApiFeatureFinder\>\)

Current recognition progress (0..100)

```csharp
public static double RecognitionProgress(this ComWrapper<ICamApiFeatureFinder> featureFinderCom)
```

#### Parameters

`featureFinderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeatureFinder](CAMAPI.FeatureFinder.ICamApiFeatureFinder.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FeatureFinderHelper_RunRecognition_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeatureFinder__System_Boolean_"></a> RunRecognition\(ComWrapper<ICamApiFeatureFinder\>, bool\)

Start feature recognition.
waitForCompletion = false: starts in background, subscribe to FeatureFinderUpdated for completion.
waitForCompletion = true: blocks until recognition finishes.

```csharp
public static void RunRecognition(this ComWrapper<ICamApiFeatureFinder> featureFinderCom, bool waitForCompletion = false)
```

#### Parameters

`featureFinderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeatureFinder](CAMAPI.FeatureFinder.ICamApiFeatureFinder.md)\>

`waitForCompletion` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FeatureFinderHelper_SelectFeatureByBaseEntities_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeatureFinder__System_String_System_Int32_"></a> SelectFeatureByBaseEntities\(ComWrapper<ICamApiFeatureFinder\>, string, int\)

Select, in the geometry model, the base entities of the recognized feature whose base-entity
names cover <code class="paramref">baseEntityNames</code> (newline-separated) and whose type equals
<code class="paramref">featureType</code>. Mirrors the recognize-menu pick so a following CreateOperation
consumes them into its Job Assignment. Returns false if no feature matched.

```csharp
public static bool SelectFeatureByBaseEntities(this ComWrapper<ICamApiFeatureFinder> featureFinderCom, string baseEntityNames, int featureType)
```

#### Parameters

`featureFinderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeatureFinder](CAMAPI.FeatureFinder.ICamApiFeatureFinder.md)\>

`baseEntityNames` [string](https://learn.microsoft.com/dotnet/api/system.string)

`featureType` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FeatureFinderHelper_UpdateStamp_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeatureFinder__"></a> UpdateStamp\(ComWrapper<ICamApiFeatureFinder\>\)

Incremented each time the feature list changes

```csharp
public static int UpdateStamp(this ComWrapper<ICamApiFeatureFinder> featureFinderCom)
```

#### Parameters

`featureFinderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeatureFinder](CAMAPI.FeatureFinder.ICamApiFeatureFinder.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

