# <a id="CAMAPI_MeshTypes_ICamApiMesh"></a> Interface ICamApiMesh

Namespace: [CAMAPI.MeshTypes](CAMAPI.MeshTypes.md)  
Assembly: CAMAPI.MeshTypes.dll  

```csharp
[Guid("36235CBF-0A0B-4444-AE40-23D7B15336E9")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiMesh
```

## Methods

### <a id="CAMAPI_MeshTypes_ICamApiMesh_GetTriangle_System_Int32_"></a> GetTriangle\(int\)

```csharp
TST3IPoint GetTriangle(int i)
```

#### Parameters

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TST3IPoint](STTypes.TST3IPoint.md)

### <a id="CAMAPI_MeshTypes_ICamApiMesh_GetTriangleCount"></a> GetTriangleCount\(\)

```csharp
int GetTriangleCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_MeshTypes_ICamApiMesh_GetTriangleNormal_System_Int32_"></a> GetTriangleNormal\(int\)

```csharp
TST3DPoint GetTriangleNormal(int i)
```

#### Parameters

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_MeshTypes_ICamApiMesh_GetVertex_System_Int32_"></a> GetVertex\(int\)

```csharp
TST3DPoint GetVertex(int i)
```

#### Parameters

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_MeshTypes_ICamApiMesh_GetVertexCount"></a> GetVertexCount\(\)

```csharp
int GetVertexCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

