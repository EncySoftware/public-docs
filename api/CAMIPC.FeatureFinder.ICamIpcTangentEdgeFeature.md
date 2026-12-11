# <a id="CAMIPC_FeatureFinder_ICamIpcTangentEdgeFeature"></a> Interface ICamIpcTangentEdgeFeature

Namespace: [CAMIPC.FeatureFinder](CAMIPC.FeatureFinder.md)  
Assembly: CAMIPC.FeatureFinder.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("27C46E18-FD41-41B7-B81D-932595513C58")]
public interface ICamIpcTangentEdgeFeature
```

## Properties

### <a id="CAMIPC_FeatureFinder_ICamIpcTangentEdgeFeature_EdgeGeomType"></a> EdgeGeomType

```csharp
TCamApiEdgeGeomType EdgeGeomType { get; }
```

#### Property Value

 [TCamApiEdgeGeomType](CAMAPI.FeatureFinder.TCamApiEdgeGeomType.md)

### <a id="CAMIPC_FeatureFinder_ICamIpcTangentEdgeFeature_IsConvex"></a> IsConvex

```csharp
bool IsConvex { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_FeatureFinder_ICamIpcTangentEdgeFeature_IsSmooth"></a> IsSmooth

```csharp
bool IsSmooth { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_FeatureFinder_ICamIpcTangentEdgeFeature_Size"></a> Size

```csharp
double Size { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMIPC_FeatureFinder_ICamIpcTangentEdgeFeature_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

