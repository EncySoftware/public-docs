# <a id="CAMIPC_FeatureFinder_ICamIpcComplexHoleFeature"></a> Interface ICamIpcComplexHoleFeature

Namespace: [CAMIPC.FeatureFinder](CAMIPC.FeatureFinder.md)  
Assembly: CAMIPC.FeatureFinder.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("080A45B2-5E67-443F-9441-6968DF18464E")]
public interface ICamIpcComplexHoleFeature
```

## Properties

### <a id="CAMIPC_FeatureFinder_ICamIpcComplexHoleFeature_CircumAngle"></a> CircumAngle

```csharp
double CircumAngle { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_FeatureFinder_ICamIpcComplexHoleFeature_Groove_System_Int32_"></a> Groove\[int\]

```csharp
ICamIpcFeature Groove[int Index] { get; }
```

#### Property Value

 [ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)

### <a id="CAMIPC_FeatureFinder_ICamIpcComplexHoleFeature_GrooveCount"></a> GrooveCount

```csharp
int GrooveCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_FeatureFinder_ICamIpcComplexHoleFeature_IsConicalHole"></a> IsConicalHole

```csharp
bool IsConicalHole { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMIPC_FeatureFinder_ICamIpcComplexHoleFeature_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

