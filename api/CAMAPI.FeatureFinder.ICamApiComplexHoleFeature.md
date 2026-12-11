# <a id="CAMAPI_FeatureFinder_ICamApiComplexHoleFeature"></a> Interface ICamApiComplexHoleFeature

Namespace: [CAMAPI.FeatureFinder](CAMAPI.FeatureFinder.md)  
Assembly: CAMAPI.FeatureFinder.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("6BA976CD-A968-44C1-AFD0-CD6A0388DB98")]
public interface ICamApiComplexHoleFeature
```

## Properties

### <a id="CAMAPI_FeatureFinder_ICamApiComplexHoleFeature_CircumAngle"></a> CircumAngle

```csharp
double CircumAngle { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_FeatureFinder_ICamApiComplexHoleFeature_Groove_System_Int32_"></a> Groove\[int\]

```csharp
ICamApiFeature Groove[int Index] { get; }
```

#### Property Value

 [ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)

### <a id="CAMAPI_FeatureFinder_ICamApiComplexHoleFeature_GrooveCount"></a> GrooveCount

```csharp
int GrooveCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_FeatureFinder_ICamApiComplexHoleFeature_IsConicalHole"></a> IsConicalHole

```csharp
bool IsConicalHole { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

