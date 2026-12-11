# <a id="CAMAPI_FeatureFinder_ICamApiFeatureFinder"></a> Interface ICamApiFeatureFinder

Namespace: [CAMAPI.FeatureFinder](CAMAPI.FeatureFinder.md)  
Assembly: CAMAPI.FeatureFinder.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("4F2F777E-1125-47B7-BCD6-6A52383E8FEF")]
public interface ICamApiFeatureFinder
```

## Properties

### <a id="CAMAPI_FeatureFinder_ICamApiFeatureFinder_IsUpdating"></a> IsUpdating

```csharp
bool IsUpdating { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_FeatureFinder_ICamApiFeatureFinder_RecognitionProgress"></a> RecognitionProgress

```csharp
double RecognitionProgress { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_FeatureFinder_ICamApiFeatureFinder_UpdateStamp"></a> UpdateStamp

```csharp
int UpdateStamp { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_FeatureFinder_ICamApiFeatureFinder_CancelRecognition_CAMAPI_ResultStatus_TResultStatus__"></a> CancelRecognition\(out TResultStatus\)

```csharp
void CancelRecognition(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_FeatureFinder_ICamApiFeatureFinder_GetAllFeatures_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> GetAllFeatures\(bool, out TResultStatus\)

```csharp
ICamApiFeatureList GetAllFeatures(bool IncludeDeleted, out TResultStatus ResultStatus)
```

#### Parameters

`IncludeDeleted` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiFeatureList](CAMAPI.FeatureFinder.ICamApiFeatureList.md)

### <a id="CAMAPI_FeatureFinder_ICamApiFeatureFinder_GetFeatureById_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetFeatureById\(string, out TResultStatus\)

```csharp
ICamApiFeature GetFeatureById(string Id, out TResultStatus ResultStatus)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)

### <a id="CAMAPI_FeatureFinder_ICamApiFeatureFinder_GetFeatures_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> GetFeatures\(bool, out TResultStatus\)

```csharp
ICamApiFeatureList GetFeatures(bool IncludeDeleted, out TResultStatus ResultStatus)
```

#### Parameters

`IncludeDeleted` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiFeatureList](CAMAPI.FeatureFinder.ICamApiFeatureList.md)

### <a id="CAMAPI_FeatureFinder_ICamApiFeatureFinder_GetFeaturesByType_CAMAPI_FeatureFinder_TCamApiFeatureType_CAMAPI_ResultStatus_TResultStatus__"></a> GetFeaturesByType\(TCamApiFeatureType, out TResultStatus\)

```csharp
ICamApiFeatureList GetFeaturesByType(TCamApiFeatureType FeatureType, out TResultStatus ResultStatus)
```

#### Parameters

`FeatureType` [TCamApiFeatureType](CAMAPI.FeatureFinder.TCamApiFeatureType.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiFeatureList](CAMAPI.FeatureFinder.ICamApiFeatureList.md)

### <a id="CAMAPI_FeatureFinder_ICamApiFeatureFinder_GetFeaturesForNode_System_String_System_Boolean_STTypes_TST3DMatrix_CAMAPI_ResultStatus_TResultStatus__"></a> GetFeaturesForNode\(string, bool, TST3DMatrix, out TResultStatus\)

```csharp
ICamApiFeatureList GetFeaturesForNode(string NodeName, bool UseRefMatrix, TST3DMatrix RefMatrix, out TResultStatus ResultStatus)
```

#### Parameters

`NodeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`UseRefMatrix` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`RefMatrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiFeatureList](CAMAPI.FeatureFinder.ICamApiFeatureList.md)

### <a id="CAMAPI_FeatureFinder_ICamApiFeatureFinder_GetFeaturesForSelected_CAMAPI_ResultStatus_TResultStatus__"></a> GetFeaturesForSelected\(out TResultStatus\)

```csharp
ICamApiFeatureList GetFeaturesForSelected(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiFeatureList](CAMAPI.FeatureFinder.ICamApiFeatureList.md)

### <a id="CAMAPI_FeatureFinder_ICamApiFeatureFinder_GetSelectedFeatures_CAMAPI_ResultStatus_TResultStatus__"></a> GetSelectedFeatures\(out TResultStatus\)

```csharp
ICamApiFeatureList GetSelectedFeatures(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiFeatureList](CAMAPI.FeatureFinder.ICamApiFeatureList.md)

### <a id="CAMAPI_FeatureFinder_ICamApiFeatureFinder_RunRecognition_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> RunRecognition\(bool, out TResultStatus\)

```csharp
void RunRecognition(bool WaitForCompletion, out TResultStatus ResultStatus)
```

#### Parameters

`WaitForCompletion` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_FeatureFinder_ICamApiFeatureFinder_SelectFeatureByBaseEntities_System_String_CAMAPI_FeatureFinder_TCamApiFeatureType_CAMAPI_ResultStatus_TResultStatus__"></a> SelectFeatureByBaseEntities\(string, TCamApiFeatureType, out TResultStatus\)

```csharp
bool SelectFeatureByBaseEntities(string BaseEntityNames, TCamApiFeatureType FeatureType, out TResultStatus ResultStatus)
```

#### Parameters

`BaseEntityNames` [string](https://learn.microsoft.com/dotnet/api/system.string)

`FeatureType` [TCamApiFeatureType](CAMAPI.FeatureFinder.TCamApiFeatureType.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

