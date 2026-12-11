# <a id="CAMIPC_FeatureFinder_ICamIpcFeatureFinder"></a> Interface ICamIpcFeatureFinder

Namespace: [CAMIPC.FeatureFinder](CAMIPC.FeatureFinder.md)  
Assembly: CAMIPC.FeatureFinder.dll  

```csharp
[Guid("3C74A9F1-736A-4066-AC01-DBC153BF3BD8")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcFeatureFinder
```

## Properties

### <a id="CAMIPC_FeatureFinder_ICamIpcFeatureFinder_IsUpdating"></a> IsUpdating

```csharp
bool IsUpdating { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeatureFinder_RecognitionProgress"></a> RecognitionProgress

```csharp
double RecognitionProgress { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeatureFinder_UpdateStamp"></a> UpdateStamp

```csharp
int UpdateStamp { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_FeatureFinder_ICamIpcFeatureFinder_CancelRecognition_CAMIPC_ExecuteContext_TExecuteContext__"></a> CancelRecognition\(ref TExecuteContext\)

```csharp
void CancelRecognition(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeatureFinder_GetAllFeatures_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAllFeatures\(bool, ref TExecuteContext\)

```csharp
ICamIpcFeatureList GetAllFeatures(bool IncludeDeleted, ref TExecuteContext ExecuteContext)
```

#### Parameters

`IncludeDeleted` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcFeatureList](CAMIPC.FeatureFinder.ICamIpcFeatureList.md)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeatureFinder_GetFeatureById_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFeatureById\(string, ref TExecuteContext\)

```csharp
ICamIpcFeature GetFeatureById(string Id, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeatureFinder_GetFeatures_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFeatures\(bool, ref TExecuteContext\)

```csharp
ICamIpcFeatureList GetFeatures(bool IncludeDeleted, ref TExecuteContext ExecuteContext)
```

#### Parameters

`IncludeDeleted` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcFeatureList](CAMIPC.FeatureFinder.ICamIpcFeatureList.md)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeatureFinder_GetFeaturesForNode_System_String_System_Boolean_STTypes_TST3DMatrix_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFeaturesForNode\(string, bool, TST3DMatrix, ref TExecuteContext\)

```csharp
ICamIpcFeatureList GetFeaturesForNode(string NodeName, bool UseRefMatrix, TST3DMatrix RefMatrix, ref TExecuteContext ExecuteContext)
```

#### Parameters

`NodeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`UseRefMatrix` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`RefMatrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcFeatureList](CAMIPC.FeatureFinder.ICamIpcFeatureList.md)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeatureFinder_GetFeaturesForSelected_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFeaturesForSelected\(ref TExecuteContext\)

```csharp
ICamIpcFeatureList GetFeaturesForSelected(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcFeatureList](CAMIPC.FeatureFinder.ICamIpcFeatureList.md)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeatureFinder_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeatureFinder_GetSelectedFeatures_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSelectedFeatures\(ref TExecuteContext\)

```csharp
ICamIpcFeatureList GetSelectedFeatures(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcFeatureList](CAMIPC.FeatureFinder.ICamIpcFeatureList.md)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeatureFinder_RunRecognition_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> RunRecognition\(bool, ref TExecuteContext\)

```csharp
void RunRecognition(bool WaitForCompletion, ref TExecuteContext ExecuteContext)
```

#### Parameters

`WaitForCompletion` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeatureFinder_SelectFeatureByBaseEntities_System_String_CAMAPI_FeatureFinder_TCamApiFeatureType_CAMIPC_ExecuteContext_TExecuteContext__"></a> SelectFeatureByBaseEntities\(string, TCamApiFeatureType, ref TExecuteContext\)

```csharp
bool SelectFeatureByBaseEntities(string BaseEntityNames, TCamApiFeatureType FeatureType, ref TExecuteContext ExecuteContext)
```

#### Parameters

`BaseEntityNames` [string](https://learn.microsoft.com/dotnet/api/system.string)

`FeatureType` [TCamApiFeatureType](CAMAPI.FeatureFinder.TCamApiFeatureType.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

