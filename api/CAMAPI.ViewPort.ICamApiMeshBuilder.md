# <a id="CAMAPI_ViewPort_ICamApiMeshBuilder"></a> Interface ICamApiMeshBuilder

Namespace: [CAMAPI.ViewPort](CAMAPI.ViewPort.md)  
Assembly: CAMAPI.ViewPort.dll  

```csharp
[Guid("078E118C-F9EC-44CD-BA06-DC6205AFBF14")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiMeshBuilder
```

## Properties

### <a id="CAMAPI_ViewPort_ICamApiMeshBuilder_TriangleCount"></a> TriangleCount

```csharp
int TriangleCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ViewPort_ICamApiMeshBuilder_VertexCount"></a> VertexCount

```csharp
int VertexCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_ViewPort_ICamApiMeshBuilder_AddFaceLoop_System_IntPtr_System_Int32_"></a> AddFaceLoop\(nint, int\)

```csharp
void AddFaceLoop(nint Coords, int CoordCount)
```

#### Parameters

`Coords` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

`CoordCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ViewPort_ICamApiMeshBuilder_AddLoopPoint_STTypes_TST3DPoint_"></a> AddLoopPoint\(TST3DPoint\)

```csharp
void AddLoopPoint(TST3DPoint P)
```

#### Parameters

`P` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ViewPort_ICamApiMeshBuilder_AddTriangle_System_Int32_System_Int32_System_Int32_"></a> AddTriangle\(int, int, int\)

```csharp
void AddTriangle(int I1, int I2, int I3)
```

#### Parameters

`I1` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`I2` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`I3` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ViewPort_ICamApiMeshBuilder_AddTriangles_System_IntPtr_System_Int32_"></a> AddTriangles\(nint, int\)

```csharp
void AddTriangles(nint Indices, int IndexCount)
```

#### Parameters

`Indices` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

`IndexCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ViewPort_ICamApiMeshBuilder_AddVertex_STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> AddVertex\(TST3DPoint, TST3DPoint\)

```csharp
int AddVertex(TST3DPoint P, TST3DPoint Normal)
```

#### Parameters

`P` [TST3DPoint](STTypes.TST3DPoint.md)

`Normal` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ViewPort_ICamApiMeshBuilder_AddVertexColored_STTypes_TST3DPoint_STTypes_TST3DPoint_System_Int32_"></a> AddVertexColored\(TST3DPoint, TST3DPoint, int\)

```csharp
int AddVertexColored(TST3DPoint P, TST3DPoint Normal, int Color)
```

#### Parameters

`P` [TST3DPoint](STTypes.TST3DPoint.md)

`Normal` [TST3DPoint](STTypes.TST3DPoint.md)

`Color` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ViewPort_ICamApiMeshBuilder_AddVertexUV_STTypes_TST3DPoint_STTypes_TST3DPoint_System_Double_System_Double_"></a> AddVertexUV\(TST3DPoint, TST3DPoint, double, double\)

```csharp
int AddVertexUV(TST3DPoint P, TST3DPoint Normal, double U, double V)
```

#### Parameters

`P` [TST3DPoint](STTypes.TST3DPoint.md)

`Normal` [TST3DPoint](STTypes.TST3DPoint.md)

`U` [double](https://learn.microsoft.com/dotnet/api/system.double)

`V` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ViewPort_ICamApiMeshBuilder_AddVertices_System_IntPtr_System_Int32_System_IntPtr_System_Int32_"></a> AddVertices\(nint, int, nint, int\)

```csharp
void AddVertices(nint Coords, int CoordCount, nint Normals, int NormalCount)
```

#### Parameters

`Coords` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

`CoordCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Normals` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

`NormalCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ViewPort_ICamApiMeshBuilder_AddVerticesColored_System_IntPtr_System_Int32_System_IntPtr_System_Int32_System_IntPtr_System_Int32_"></a> AddVerticesColored\(nint, int, nint, int, nint, int\)

```csharp
void AddVerticesColored(nint Coords, int CoordCount, nint Normals, int NormalCount, nint Colors, int ColorCount)
```

#### Parameters

`Coords` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

`CoordCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Normals` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

`NormalCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Colors` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

`ColorCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ViewPort_ICamApiMeshBuilder_AddVerticesUV_System_IntPtr_System_Int32_System_IntPtr_System_Int32_System_IntPtr_System_Int32_"></a> AddVerticesUV\(nint, int, nint, int, nint, int\)

```csharp
void AddVerticesUV(nint Coords, int CoordCount, nint Normals, int NormalCount, nint UVs, int UVCount)
```

#### Parameters

`Coords` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

`CoordCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Normals` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

`NormalCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`UVs` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

`UVCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ViewPort_ICamApiMeshBuilder_BeginFace"></a> BeginFace\(\)

```csharp
void BeginFace()
```

### <a id="CAMAPI_ViewPort_ICamApiMeshBuilder_BeginFaceLoop"></a> BeginFaceLoop\(\)

```csharp
void BeginFaceLoop()
```

### <a id="CAMAPI_ViewPort_ICamApiMeshBuilder_Clear"></a> Clear\(\)

```csharp
void Clear()
```

### <a id="CAMAPI_ViewPort_ICamApiMeshBuilder_EndFace"></a> EndFace\(\)

```csharp
void EndFace()
```

### <a id="CAMAPI_ViewPort_ICamApiMeshBuilder_EndFaceLoop"></a> EndFaceLoop\(\)

```csharp
void EndFaceLoop()
```

