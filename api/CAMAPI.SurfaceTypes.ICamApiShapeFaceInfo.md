# <a id="CAMAPI_SurfaceTypes_ICamApiShapeFaceInfo"></a> Interface ICamApiShapeFaceInfo

Namespace: [CAMAPI.SurfaceTypes](CAMAPI.SurfaceTypes.md)  
Assembly: CAMAPI.SurfaceTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("874D5C76-2F23-4BF3-8958-3CBE57FAE76F")]
public interface ICamApiShapeFaceInfo
```

## Properties

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeFaceInfo_Area"></a> Area

```csharp
double Area { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeFaceInfo_BoxMax"></a> BoxMax

```csharp
TST3DPoint BoxMax { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeFaceInfo_BoxMin"></a> BoxMin

```csharp
TST3DPoint BoxMin { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeFaceInfo_CurvatureRatio"></a> CurvatureRatio

```csharp
double CurvatureRatio { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeFaceInfo_LoopCount"></a> LoopCount

```csharp
int LoopCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeFaceInfo_MaxCurvatureRadius"></a> MaxCurvatureRadius

```csharp
double MaxCurvatureRadius { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeFaceInfo_MinCurvatureRadius"></a> MinCurvatureRadius

```csharp
double MinCurvatureRadius { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeFaceInfo_SurfaceKind"></a> SurfaceKind

```csharp
TCamApiSurfaceKind SurfaceKind { get; }
```

#### Property Value

 [TCamApiSurfaceKind](CAMAPI.SurfaceTypes.TCamApiSurfaceKind.md)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeFaceInfo_VectorSchemaVersion"></a> VectorSchemaVersion

```csharp
int VectorSchemaVersion { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeFaceInfo_VectorSize"></a> VectorSize

```csharp
int VectorSize { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeFaceInfo_VectorValue_System_Int32_"></a> VectorValue\[int\]

```csharp
double VectorValue[int i] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMAPI_SurfaceTypes_ICamApiShapeFaceInfo_GetNormalizedInertia_STTypes_TST3DPoint__"></a> GetNormalizedInertia\(out TST3DPoint\)

```csharp
void GetNormalizedInertia(out TST3DPoint Moments)
```

#### Parameters

`Moments` [TST3DPoint](STTypes.TST3DPoint.md)

