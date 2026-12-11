# <a id="CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo"></a> Interface ICamApiShapeBodyInfo

Namespace: [CAMAPI.SurfaceTypes](CAMAPI.SurfaceTypes.md)  
Assembly: CAMAPI.SurfaceTypes.dll  

```csharp
[Guid("E6242C9A-6234-4FE5-B966-7A5DE4D6F797")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiShapeBodyInfo
```

## Properties

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo_BoundaryEdgeCount"></a> BoundaryEdgeCount

```csharp
int BoundaryEdgeCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo_BoxMax"></a> BoxMax

```csharp
TST3DPoint BoxMax { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo_BoxMin"></a> BoxMin

```csharp
TST3DPoint BoxMin { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo_Centroid"></a> Centroid

```csharp
TST3DPoint Centroid { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo_ConcaveEdgeCount"></a> ConcaveEdgeCount

```csharp
int ConcaveEdgeCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo_ConvexEdgeCount"></a> ConvexEdgeCount

```csharp
int ConvexEdgeCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo_DistanceHistogramBin_System_Int32_"></a> DistanceHistogramBin\[int\]

```csharp
double DistanceHistogramBin[int i] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo_DistanceHistogramBinCount"></a> DistanceHistogramBinCount

```csharp
int DistanceHistogramBinCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo_FaceCount"></a> FaceCount

```csharp
int FaceCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo_IsClosed"></a> IsClosed

```csharp
bool IsClosed { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo_SmoothEdgeCount"></a> SmoothEdgeCount

```csharp
int SmoothEdgeCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo_Sphericity"></a> Sphericity

```csharp
double Sphericity { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo_TotalArea"></a> TotalArea

```csharp
double TotalArea { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo_VectorSchemaVersion"></a> VectorSchemaVersion

```csharp
int VectorSchemaVersion { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo_VectorSize"></a> VectorSize

```csharp
int VectorSize { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo_VectorValue_System_Int32_"></a> VectorValue\[int\]

```csharp
double VectorValue[int i] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo_Volume"></a> Volume

```csharp
double Volume { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo_GetFaceCountByKind_CAMAPI_SurfaceTypes_TCamApiSurfaceKind_"></a> GetFaceCountByKind\(TCamApiSurfaceKind\)

```csharp
int GetFaceCountByKind(TCamApiSurfaceKind Kind)
```

#### Parameters

`Kind` [TCamApiSurfaceKind](CAMAPI.SurfaceTypes.TCamApiSurfaceKind.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo_GetNormalizedInertia_STTypes_TST3DPoint__"></a> GetNormalizedInertia\(out TST3DPoint\)

```csharp
void GetNormalizedInertia(out TST3DPoint Moments)
```

#### Parameters

`Moments` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeBodyInfo_GetPrincipalInertia_STTypes_TST3DPoint__STTypes_TST3DPoint__STTypes_TST3DPoint__STTypes_TST3DPoint__"></a> GetPrincipalInertia\(out TST3DPoint, out TST3DPoint, out TST3DPoint, out TST3DPoint\)

```csharp
void GetPrincipalInertia(out TST3DPoint Moments, out TST3DPoint Axis1, out TST3DPoint Axis2, out TST3DPoint Axis3)
```

#### Parameters

`Moments` [TST3DPoint](STTypes.TST3DPoint.md)

`Axis1` [TST3DPoint](STTypes.TST3DPoint.md)

`Axis2` [TST3DPoint](STTypes.TST3DPoint.md)

`Axis3` [TST3DPoint](STTypes.TST3DPoint.md)

