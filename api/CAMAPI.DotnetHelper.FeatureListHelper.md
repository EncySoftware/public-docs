# <a id="CAMAPI_DotnetHelper_FeatureListHelper"></a> Class FeatureListHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiFeatureList](CAMAPI.FeatureFinder.ICamApiFeatureList.md)

```csharp
public static class FeatureListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FeatureListHelper](CAMAPI.DotnetHelper.FeatureListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_FeatureListHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeatureList__"></a> Count\(ComWrapper<ICamApiFeatureList\>\)

Number of features in the list

```csharp
public static int Count(this ComWrapper<ICamApiFeatureList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeatureList](CAMAPI.FeatureFinder.ICamApiFeatureList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_FeatureListHelper_Enumerate_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeatureList__"></a> Enumerate\(ComWrapper<ICamApiFeatureList\>\)

Iterates over all features in the list.
Each item is disposed by the enumerator after the caller's loop body — do not dispose manually.

```csharp
public static IEnumerable<ComWrapper<ICamApiFeature>> Enumerate(this ComWrapper<ICamApiFeatureList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeatureList](CAMAPI.FeatureFinder.ICamApiFeatureList.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>\>

### <a id="CAMAPI_DotnetHelper_FeatureListHelper_GetFeature_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeatureList__System_Int32_"></a> GetFeature\(ComWrapper<ICamApiFeatureList\>, int\)

Feature by index (0..Count-1)

```csharp
public static ComWrapper<ICamApiFeature> GetFeature(this ComWrapper<ICamApiFeatureList> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeatureList](CAMAPI.FeatureFinder.ICamApiFeatureList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

