# <a id="CAMIPC_MeshTypes_ICamIpcMesh"></a> Interface ICamIpcMesh

Namespace: [CAMIPC.MeshTypes](CAMIPC.MeshTypes.md)  
Assembly: CAMIPC.MeshTypes.dll  

```csharp
[Guid("20D30EE7-755C-44F5-ADCB-2B0200C6EE93")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMesh
```

## Methods

### <a id="CAMIPC_MeshTypes_ICamIpcMesh_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_MeshTypes_ICamIpcMesh_GetTriangle_System_Int32_"></a> GetTriangle\(int\)

```csharp
TST3IPoint GetTriangle(int i)
```

#### Parameters

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TST3IPoint](STTypes.TST3IPoint.md)

### <a id="CAMIPC_MeshTypes_ICamIpcMesh_GetTriangleCount"></a> GetTriangleCount\(\)

```csharp
int GetTriangleCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_MeshTypes_ICamIpcMesh_GetTriangleNormal_System_Int32_"></a> GetTriangleNormal\(int\)

```csharp
TST3DPoint GetTriangleNormal(int i)
```

#### Parameters

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_MeshTypes_ICamIpcMesh_GetVertex_System_Int32_"></a> GetVertex\(int\)

```csharp
TST3DPoint GetVertex(int i)
```

#### Parameters

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_MeshTypes_ICamIpcMesh_GetVertexCount"></a> GetVertexCount\(\)

```csharp
int GetVertexCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

