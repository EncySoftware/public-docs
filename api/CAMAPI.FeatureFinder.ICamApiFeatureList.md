# <a id="CAMAPI_FeatureFinder_ICamApiFeatureList"></a> Interface ICamApiFeatureList

Namespace: [CAMAPI.FeatureFinder](CAMAPI.FeatureFinder.md)  
Assembly: CAMAPI.FeatureFinder.dll  

```csharp
[Guid("7CCA5A83-514B-4DF6-9006-F4DCB0338954")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiFeatureList
```

## Properties

### <a id="CAMAPI_FeatureFinder_ICamApiFeatureList_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_FeatureFinder_ICamApiFeatureList_Feature_System_Int32_"></a> Feature\[int\]

```csharp
ICamApiFeature Feature[int Index] { get; }
```

#### Property Value

 [ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)

