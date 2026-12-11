# <a id="CAMIPC_DotnetHelper_FeatureFinderHelper"></a> Class FeatureFinderHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcFeatureFinder](CAMIPC.FeatureFinder.ICamIpcFeatureFinder.md)

```csharp
public static class FeatureFinderHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FeatureFinderHelper](CAMIPC.DotnetHelper.FeatureFinderHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_FeatureFinderHelper_CancelRecognition_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeatureFinder__"></a> CancelRecognition\(ComWrapper<ICamIpcFeatureFinder\>\)

Abort an in-progress background recognition (started by RunRecognition). No-op if nothing
is running.

```csharp
public static void CancelRecognition(this ComWrapper<ICamIpcFeatureFinder> ffCom)
```

#### Parameters

`ffCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeatureFinder](CAMIPC.FeatureFinder.ICamIpcFeatureFinder.md)\>

### <a id="CAMIPC_DotnetHelper_FeatureFinderHelper_GetAllFeatures_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeatureFinder__System_Boolean_"></a> GetAllFeatures\(ComWrapper<ICamIpcFeatureFinder\>, bool\)

Features across all setups of the entire model.

```csharp
public static ComWrapper<ICamIpcFeatureList> GetAllFeatures(this ComWrapper<ICamIpcFeatureFinder> ffCom, bool includeDeleted = false)
```

#### Parameters

`ffCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeatureFinder](CAMIPC.FeatureFinder.ICamIpcFeatureFinder.md)\>

`includeDeleted` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeatureList](CAMIPC.FeatureFinder.ICamIpcFeatureList.md)\>

### <a id="CAMIPC_DotnetHelper_FeatureFinderHelper_GetFeatureById_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeatureFinder__System_String_"></a> GetFeatureById\(ComWrapper<ICamIpcFeatureFinder\>, string\)

Find a feature by its unique identifier

```csharp
public static ComWrapper<ICamIpcFeature> GetFeatureById(this ComWrapper<ICamIpcFeatureFinder> ffCom, string id)
```

#### Parameters

`ffCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeatureFinder](CAMIPC.FeatureFinder.ICamIpcFeatureFinder.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

### <a id="CAMIPC_DotnetHelper_FeatureFinderHelper_GetFeatures_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeatureFinder__System_Boolean_"></a> GetFeatures\(ComWrapper<ICamIpcFeatureFinder\>, bool\)

Features of the current part setup.

```csharp
public static ComWrapper<ICamIpcFeatureList> GetFeatures(this ComWrapper<ICamIpcFeatureFinder> ffCom, bool includeDeleted = false)
```

#### Parameters

`ffCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeatureFinder](CAMIPC.FeatureFinder.ICamIpcFeatureFinder.md)\>

`includeDeleted` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeatureList](CAMIPC.FeatureFinder.ICamIpcFeatureList.md)\>

### <a id="CAMIPC_DotnetHelper_FeatureFinderHelper_GetFeaturesForNode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeatureFinder__System_String_System_Boolean_STTypes_TST3DMatrix_"></a> GetFeaturesForNode\(ComWrapper<ICamIpcFeatureFinder\>, string, bool, TST3DMatrix\)

Recognize features for a specific geometry tree node by its full name.
nodeName = ICAMAPIGeometryTreeNode.NodeFullName.

```csharp
public static ComWrapper<ICamIpcFeatureList> GetFeaturesForNode(this ComWrapper<ICamIpcFeatureFinder> ffCom, string nodeName, bool useRefMatrix = false, TST3DMatrix refMatrix = default)
```

#### Parameters

`ffCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeatureFinder](CAMIPC.FeatureFinder.ICamIpcFeatureFinder.md)\>

`nodeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`useRefMatrix` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`refMatrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeatureList](CAMIPC.FeatureFinder.ICamIpcFeatureList.md)\>

### <a id="CAMIPC_DotnetHelper_FeatureFinderHelper_GetFeaturesForSelected_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeatureFinder__"></a> GetFeaturesForSelected\(ComWrapper<ICamIpcFeatureFinder\>\)

Recognize candidate features for the currently selected geometry tree nodes.

```csharp
public static ComWrapper<ICamIpcFeatureList> GetFeaturesForSelected(this ComWrapper<ICamIpcFeatureFinder> ffCom)
```

#### Parameters

`ffCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeatureFinder](CAMIPC.FeatureFinder.ICamIpcFeatureFinder.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeatureList](CAMIPC.FeatureFinder.ICamIpcFeatureList.md)\>

### <a id="CAMIPC_DotnetHelper_FeatureFinderHelper_GetSelectedFeatures_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeatureFinder__"></a> GetSelectedFeatures\(ComWrapper<ICamIpcFeatureFinder\>\)

Currently selected features

```csharp
public static ComWrapper<ICamIpcFeatureList> GetSelectedFeatures(this ComWrapper<ICamIpcFeatureFinder> ffCom)
```

#### Parameters

`ffCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeatureFinder](CAMIPC.FeatureFinder.ICamIpcFeatureFinder.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeatureList](CAMIPC.FeatureFinder.ICamIpcFeatureList.md)\>

### <a id="CAMIPC_DotnetHelper_FeatureFinderHelper_IsUpdating_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeatureFinder__"></a> IsUpdating\(ComWrapper<ICamIpcFeatureFinder\>\)

True while feature recognition is running in background

```csharp
public static bool IsUpdating(this ComWrapper<ICamIpcFeatureFinder> ffCom)
```

#### Parameters

`ffCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeatureFinder](CAMIPC.FeatureFinder.ICamIpcFeatureFinder.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FeatureFinderHelper_RecognitionProgress_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeatureFinder__"></a> RecognitionProgress\(ComWrapper<ICamIpcFeatureFinder\>\)

Current recognition progress (0..100)

```csharp
public static double RecognitionProgress(this ComWrapper<ICamIpcFeatureFinder> ffCom)
```

#### Parameters

`ffCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeatureFinder](CAMIPC.FeatureFinder.ICamIpcFeatureFinder.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_FeatureFinderHelper_RunRecognition_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeatureFinder__System_Boolean_"></a> RunRecognition\(ComWrapper<ICamIpcFeatureFinder\>, bool\)

Start feature recognition.
waitForCompletion = false: starts in background, subscribe to FeatureFinderUpdated for completion.
waitForCompletion = true: blocks until recognition finishes.

```csharp
public static void RunRecognition(this ComWrapper<ICamIpcFeatureFinder> ffCom, bool waitForCompletion = false)
```

#### Parameters

`ffCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeatureFinder](CAMIPC.FeatureFinder.ICamIpcFeatureFinder.md)\>

`waitForCompletion` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FeatureFinderHelper_SelectFeatureByBaseEntities_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeatureFinder__System_String_System_Int32_"></a> SelectFeatureByBaseEntities\(ComWrapper<ICamIpcFeatureFinder\>, string, int\)

Select, in the geometry model, the base entities of the recognized feature whose base-entity
names cover <code class="paramref">baseEntityNames</code> (newline-separated) and whose type equals
<code class="paramref">featureType</code>. Mirrors the recognize-menu pick so a following CreateOperation
consumes them into its Job Assignment. Returns false if no feature matched.

```csharp
public static bool SelectFeatureByBaseEntities(this ComWrapper<ICamIpcFeatureFinder> ffCom, string baseEntityNames, int featureType)
```

#### Parameters

`ffCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeatureFinder](CAMIPC.FeatureFinder.ICamIpcFeatureFinder.md)\>

`baseEntityNames` [string](https://learn.microsoft.com/dotnet/api/system.string)

`featureType` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FeatureFinderHelper_UpdateStamp_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeatureFinder__"></a> UpdateStamp\(ComWrapper<ICamIpcFeatureFinder\>\)

Incremented each time the feature list changes

```csharp
public static int UpdateStamp(this ComWrapper<ICamIpcFeatureFinder> ffCom)
```

#### Parameters

`ffCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeatureFinder](CAMIPC.FeatureFinder.ICamIpcFeatureFinder.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

