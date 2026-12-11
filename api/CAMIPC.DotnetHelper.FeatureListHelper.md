# <a id="CAMIPC_DotnetHelper_FeatureListHelper"></a> Class FeatureListHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcFeatureList](CAMIPC.FeatureFinder.ICamIpcFeatureList.md)

```csharp
public static class FeatureListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FeatureListHelper](CAMIPC.DotnetHelper.FeatureListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_FeatureListHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeatureList__"></a> Count\(ComWrapper<ICamIpcFeatureList\>\)

Number of features in the list

```csharp
public static int Count(this ComWrapper<ICamIpcFeatureList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeatureList](CAMIPC.FeatureFinder.ICamIpcFeatureList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_FeatureListHelper_Enumerate_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeatureList__"></a> Enumerate\(ComWrapper<ICamIpcFeatureList\>\)

Iterates over all features in the list.
Each [ComWrapper\<T\>](CAMAPI.DotnetHelper.ComWrapper-1.md) must be disposed by the caller.

```csharp
public static IEnumerable<ComWrapper<ICamIpcFeature>> Enumerate(this ComWrapper<ICamIpcFeatureList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeatureList](CAMIPC.FeatureFinder.ICamIpcFeatureList.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>\>

### <a id="CAMIPC_DotnetHelper_FeatureListHelper_GetFeature_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeatureList__System_Int32_"></a> GetFeature\(ComWrapper<ICamIpcFeatureList\>, int\)

Feature by index (0..Count-1)

```csharp
public static ComWrapper<ICamIpcFeature> GetFeature(this ComWrapper<ICamIpcFeatureList> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeatureList](CAMIPC.FeatureFinder.ICamIpcFeatureList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

