# <a id="CAMIPC_SurfaceTypes_ICamIpcShapeFaceInfo"></a> Interface ICamIpcShapeFaceInfo

Namespace: [CAMIPC.SurfaceTypes](CAMIPC.SurfaceTypes.md)  
Assembly: CAMIPC.SurfaceTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("44D4BD98-FEDA-499F-A43F-822B5185A726")]
public interface ICamIpcShapeFaceInfo
```

## Properties

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeFaceInfo_Area"></a> Area

```csharp
double Area { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeFaceInfo_BoxMax"></a> BoxMax

```csharp
TST3DPoint BoxMax { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeFaceInfo_BoxMin"></a> BoxMin

```csharp
TST3DPoint BoxMin { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeFaceInfo_CurvatureRatio"></a> CurvatureRatio

```csharp
double CurvatureRatio { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeFaceInfo_LoopCount"></a> LoopCount

```csharp
int LoopCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeFaceInfo_MaxCurvatureRadius"></a> MaxCurvatureRadius

```csharp
double MaxCurvatureRadius { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeFaceInfo_MinCurvatureRadius"></a> MinCurvatureRadius

```csharp
double MinCurvatureRadius { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeFaceInfo_SurfaceKind"></a> SurfaceKind

```csharp
TCamIpcSurfaceKind SurfaceKind { get; }
```

#### Property Value

 [TCamIpcSurfaceKind](CAMIPC.SurfaceTypes.TCamIpcSurfaceKind.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeFaceInfo_VectorSchemaVersion"></a> VectorSchemaVersion

```csharp
int VectorSchemaVersion { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeFaceInfo_VectorSize"></a> VectorSize

```csharp
int VectorSize { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeFaceInfo_VectorValue_System_Int32_"></a> VectorValue\[int\]

```csharp
double VectorValue[int i] { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeFaceInfo_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeFaceInfo_GetNormalizedInertia_STTypes_TST3DPoint__"></a> GetNormalizedInertia\(out TST3DPoint\)

```csharp
void GetNormalizedInertia(out TST3DPoint Moments)
```

#### Parameters

`Moments` [TST3DPoint](STTypes.TST3DPoint.md)

