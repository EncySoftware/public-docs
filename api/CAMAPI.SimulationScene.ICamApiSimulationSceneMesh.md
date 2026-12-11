# <a id="CAMAPI_SimulationScene_ICamApiSimulationSceneMesh"></a> Interface ICamApiSimulationSceneMesh

Namespace: [CAMAPI.SimulationScene](CAMAPI.SimulationScene.md)  
Assembly: CAMAPI.SimulationScene.dll  

```csharp
[Guid("DF3E6EA9-4459-4872-8D4F-A146CEC332A1")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiSimulationSceneMesh
```

## Properties

### <a id="CAMAPI_SimulationScene_ICamApiSimulationSceneMesh_TriangleCount"></a> TriangleCount

```csharp
int TriangleCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_SimulationScene_ICamApiSimulationSceneMesh_VertexCount"></a> VertexCount

```csharp
int VertexCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_SimulationScene_ICamApiSimulationSceneMesh_CopyTriangles_System_IntPtr_System_Int32_"></a> CopyTriangles\(nint, int\)

```csharp
int CopyTriangles(nint Indices, int IndexCapacity)
```

#### Parameters

`Indices` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

`IndexCapacity` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_SimulationScene_ICamApiSimulationSceneMesh_CopyVertices_System_IntPtr_System_Int32_System_IntPtr_System_Int32_"></a> CopyVertices\(nint, int, nint, int\)

```csharp
int CopyVertices(nint Coords, int CoordCapacity, nint Normals, int NormalCapacity)
```

#### Parameters

`Coords` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

`CoordCapacity` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Normals` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

`NormalCapacity` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

