# <a id="CAMIPC_FeatureFinder_ICamIpcFeatureList"></a> Interface ICamIpcFeatureList

Namespace: [CAMIPC.FeatureFinder](CAMIPC.FeatureFinder.md)  
Assembly: CAMIPC.FeatureFinder.dll  

```csharp
[Guid("3BB0444C-9AB7-44F9-A11B-DFA328C42E20")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcFeatureList
```

## Properties

### <a id="CAMIPC_FeatureFinder_ICamIpcFeatureList_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeatureList_Feature_System_Int32_"></a> Feature\[int\]

```csharp
ICamIpcFeature Feature[int Index] { get; }
```

#### Property Value

 [ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)

## Methods

### <a id="CAMIPC_FeatureFinder_ICamIpcFeatureList_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

