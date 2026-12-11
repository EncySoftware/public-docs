# <a id="CAMAPI_FeatureFinder_ICamApiFeature"></a> Interface ICamApiFeature

Namespace: [CAMAPI.FeatureFinder](CAMAPI.FeatureFinder.md)  
Assembly: CAMAPI.FeatureFinder.dll  

```csharp
[Guid("F8727973-EF9C-4EAD-8D7C-0C062587BF5E")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiFeature
```

## Properties

### <a id="CAMAPI_FeatureFinder_ICamApiFeature_BaseEntityCount"></a> BaseEntityCount

```csharp
int BaseEntityCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_FeatureFinder_ICamApiFeature_BaseEntityName_System_Int32_"></a> BaseEntityName\[int\]

```csharp
string BaseEntityName[int Index] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_FeatureFinder_ICamApiFeature_Caption"></a> Caption

```csharp
string Caption { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_FeatureFinder_ICamApiFeature_FeatureType"></a> FeatureType

```csharp
TCamApiFeatureType FeatureType { get; }
```

#### Property Value

 [TCamApiFeatureType](CAMAPI.FeatureFinder.TCamApiFeatureType.md)

### <a id="CAMAPI_FeatureFinder_ICamApiFeature_Highlighted"></a> Highlighted

```csharp
bool Highlighted { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_FeatureFinder_ICamApiFeature_Id"></a> Id

```csharp
string Id { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_FeatureFinder_ICamApiFeature_IsMachined"></a> IsMachined

```csharp
bool IsMachined { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_FeatureFinder_ICamApiFeature_IsValid"></a> IsValid

```csharp
bool IsValid { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_FeatureFinder_ICamApiFeature_Lcs"></a> Lcs

```csharp
TST3DMatrix Lcs { get; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_FeatureFinder_ICamApiFeature_Selected"></a> Selected

```csharp
bool Selected { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_FeatureFinder_ICamApiFeature_Status"></a> Status

```csharp
TCamApiFeatureStatus Status { get; }
```

#### Property Value

 [TCamApiFeatureStatus](CAMAPI.FeatureFinder.TCamApiFeatureStatus.md)

### <a id="CAMAPI_FeatureFinder_ICamApiFeature_SubFeature_System_Int32_"></a> SubFeature\[int\]

```csharp
ICamApiFeature SubFeature[int Index] { get; }
```

#### Property Value

 [ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)

### <a id="CAMAPI_FeatureFinder_ICamApiFeature_SubFeatureCount"></a> SubFeatureCount

```csharp
int SubFeatureCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_FeatureFinder_ICamApiFeature_ZMax"></a> ZMax

```csharp
double ZMax { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_FeatureFinder_ICamApiFeature_ZMin"></a> ZMin

```csharp
double ZMin { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

