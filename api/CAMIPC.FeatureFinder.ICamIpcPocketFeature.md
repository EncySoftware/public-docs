# <a id="CAMIPC_FeatureFinder_ICamIpcPocketFeature"></a> Interface ICamIpcPocketFeature

Namespace: [CAMIPC.FeatureFinder](CAMIPC.FeatureFinder.md)  
Assembly: CAMIPC.FeatureFinder.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("865768B2-5DB3-4047-A0B9-7A0082C61504")]
public interface ICamIpcPocketFeature
```

## Properties

### <a id="CAMIPC_FeatureFinder_ICamIpcPocketFeature_BottomRadius"></a> BottomRadius

```csharp
double BottomRadius { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_FeatureFinder_ICamIpcPocketFeature_Convexity"></a> Convexity

```csharp
int Convexity { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_FeatureFinder_ICamIpcPocketFeature_Height"></a> Height

```csharp
double Height { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_FeatureFinder_ICamIpcPocketFeature_IsClosed"></a> IsClosed

```csharp
bool IsClosed { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_FeatureFinder_ICamIpcPocketFeature_IsThroughFeature"></a> IsThroughFeature

```csharp
bool IsThroughFeature { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_FeatureFinder_ICamIpcPocketFeature_MinCornerRadius"></a> MinCornerRadius

```csharp
double MinCornerRadius { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_FeatureFinder_ICamIpcPocketFeature_PocketType"></a> PocketType

```csharp
TCamApiPocketType PocketType { get; }
```

#### Property Value

 [TCamApiPocketType](CAMAPI.FeatureFinder.TCamApiPocketType.md)

### <a id="CAMIPC_FeatureFinder_ICamIpcPocketFeature_SideLength"></a> SideLength

```csharp
double SideLength { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMIPC_FeatureFinder_ICamIpcPocketFeature_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

