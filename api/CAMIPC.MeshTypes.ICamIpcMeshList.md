# <a id="CAMIPC_MeshTypes_ICamIpcMeshList"></a> Interface ICamIpcMeshList

Namespace: [CAMIPC.MeshTypes](CAMIPC.MeshTypes.md)  
Assembly: CAMIPC.MeshTypes.dll  

```csharp
[Guid("9DD1D5AD-3D1D-4CB7-BD03-6AB46DFD960D")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMeshList
```

## Properties

### <a id="CAMIPC_MeshTypes_ICamIpcMeshList_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_MeshTypes_ICamIpcMeshList_Mesh_System_Int32_"></a> Mesh\[int\]

```csharp
ICamIpcMesh Mesh[int i] { get; }
```

#### Property Value

 [ICamIpcMesh](CAMIPC.MeshTypes.ICamIpcMesh.md)

