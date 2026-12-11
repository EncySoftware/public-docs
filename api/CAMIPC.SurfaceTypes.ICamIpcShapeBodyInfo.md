# <a id="CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo"></a> Interface ICamIpcShapeBodyInfo

Namespace: [CAMIPC.SurfaceTypes](CAMIPC.SurfaceTypes.md)  
Assembly: CAMIPC.SurfaceTypes.dll  

```csharp
[Guid("47D1FF70-3B4C-4C7D-BD91-70241C265E3B")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcShapeBodyInfo
```

## Properties

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo_BoundaryEdgeCount"></a> BoundaryEdgeCount

```csharp
int BoundaryEdgeCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo_BoxMax"></a> BoxMax

```csharp
TST3DPoint BoxMax { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo_BoxMin"></a> BoxMin

```csharp
TST3DPoint BoxMin { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo_Centroid"></a> Centroid

```csharp
TST3DPoint Centroid { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo_ConcaveEdgeCount"></a> ConcaveEdgeCount

```csharp
int ConcaveEdgeCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo_ConvexEdgeCount"></a> ConvexEdgeCount

```csharp
int ConvexEdgeCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo_DistanceHistogramBin_System_Int32_"></a> DistanceHistogramBin\[int\]

```csharp
double DistanceHistogramBin[int i] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo_DistanceHistogramBinCount"></a> DistanceHistogramBinCount

```csharp
int DistanceHistogramBinCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo_FaceCount"></a> FaceCount

```csharp
int FaceCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo_IsClosed"></a> IsClosed

```csharp
bool IsClosed { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo_SmoothEdgeCount"></a> SmoothEdgeCount

```csharp
int SmoothEdgeCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo_Sphericity"></a> Sphericity

```csharp
double Sphericity { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo_TotalArea"></a> TotalArea

```csharp
double TotalArea { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo_VectorSchemaVersion"></a> VectorSchemaVersion

```csharp
int VectorSchemaVersion { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo_VectorSize"></a> VectorSize

```csharp
int VectorSize { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo_VectorValue_System_Int32_"></a> VectorValue\[int\]

```csharp
double VectorValue[int i] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo_Volume"></a> Volume

```csharp
double Volume { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo_GetFaceCountByKind_CAMIPC_SurfaceTypes_TCamIpcSurfaceKind_"></a> GetFaceCountByKind\(TCamIpcSurfaceKind\)

```csharp
int GetFaceCountByKind(TCamIpcSurfaceKind Kind)
```

#### Parameters

`Kind` [TCamIpcSurfaceKind](CAMIPC.SurfaceTypes.TCamIpcSurfaceKind.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo_GetNormalizedInertia_STTypes_TST3DPoint__"></a> GetNormalizedInertia\(out TST3DPoint\)

```csharp
void GetNormalizedInertia(out TST3DPoint Moments)
```

#### Parameters

`Moments` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeBodyInfo_GetPrincipalInertia_STTypes_TST3DPoint__STTypes_TST3DPoint__STTypes_TST3DPoint__STTypes_TST3DPoint__"></a> GetPrincipalInertia\(out TST3DPoint, out TST3DPoint, out TST3DPoint, out TST3DPoint\)

```csharp
void GetPrincipalInertia(out TST3DPoint Moments, out TST3DPoint Axis1, out TST3DPoint Axis2, out TST3DPoint Axis3)
```

#### Parameters

`Moments` [TST3DPoint](STTypes.TST3DPoint.md)

`Axis1` [TST3DPoint](STTypes.TST3DPoint.md)

`Axis2` [TST3DPoint](STTypes.TST3DPoint.md)

`Axis3` [TST3DPoint](STTypes.TST3DPoint.md)

