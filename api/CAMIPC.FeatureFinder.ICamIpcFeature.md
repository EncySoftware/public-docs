# <a id="CAMIPC_FeatureFinder_ICamIpcFeature"></a> Interface ICamIpcFeature

Namespace: [CAMIPC.FeatureFinder](CAMIPC.FeatureFinder.md)  
Assembly: CAMIPC.FeatureFinder.dll  

```csharp
[Guid("2660C228-6968-4B4F-A8CD-18A5E6EB2197")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcFeature
```

## Properties

### <a id="CAMIPC_FeatureFinder_ICamIpcFeature_BaseEntityCount"></a> BaseEntityCount

```csharp
int BaseEntityCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeature_BaseEntityName_System_Int32_"></a> BaseEntityName\[int\]

```csharp
string BaseEntityName[int Index] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeature_Caption"></a> Caption

```csharp
string Caption { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeature_FeatureType"></a> FeatureType

```csharp
TCamApiFeatureType FeatureType { get; }
```

#### Property Value

 [TCamApiFeatureType](CAMAPI.FeatureFinder.TCamApiFeatureType.md)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeature_Highlighted"></a> Highlighted

```csharp
bool Highlighted { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeature_Id"></a> Id

```csharp
string Id { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeature_IsMachined"></a> IsMachined

```csharp
bool IsMachined { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeature_IsValid"></a> IsValid

```csharp
bool IsValid { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeature_Lcs"></a> Lcs

```csharp
TST3DMatrix Lcs { get; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeature_Selected"></a> Selected

```csharp
bool Selected { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeature_Status"></a> Status

```csharp
TCamApiFeatureStatus Status { get; }
```

#### Property Value

 [TCamApiFeatureStatus](CAMAPI.FeatureFinder.TCamApiFeatureStatus.md)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeature_SubFeature_System_Int32_"></a> SubFeature\[int\]

```csharp
ICamIpcFeature SubFeature[int Index] { get; }
```

#### Property Value

 [ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeature_SubFeatureCount"></a> SubFeatureCount

```csharp
int SubFeatureCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeature_ZMax"></a> ZMax

```csharp
double ZMax { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_FeatureFinder_ICamIpcFeature_ZMin"></a> ZMin

```csharp
double ZMin { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMIPC_FeatureFinder_ICamIpcFeature_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

