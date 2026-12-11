# <a id="CAMIPC_SimulationScene_ICamIpcSimulationSceneMesh"></a> Interface ICamIpcSimulationSceneMesh

Namespace: [CAMIPC.SimulationScene](CAMIPC.SimulationScene.md)  
Assembly: CAMIPC.SimulationScene.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("5384E764-D39F-434E-8CF3-2AB448FA6054")]
public interface ICamIpcSimulationSceneMesh
```

## Properties

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationSceneMesh_TriangleCount"></a> TriangleCount

```csharp
int TriangleCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationSceneMesh_VertexCount"></a> VertexCount

```csharp
int VertexCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationSceneMesh_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationSceneMesh_GetNormalData"></a> GetNormalData\(\)

```csharp
string GetNormalData()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationSceneMesh_GetTriangleData"></a> GetTriangleData\(\)

```csharp
string GetTriangleData()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationSceneMesh_GetVertexData"></a> GetVertexData\(\)

```csharp
string GetVertexData()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

