# <a id="CAMIPC_SimulationScene_ICamIpcSimulationSceneObject"></a> Interface ICamIpcSimulationSceneObject

Namespace: [CAMIPC.SimulationScene](CAMIPC.SimulationScene.md)  
Assembly: CAMIPC.SimulationScene.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("9BD1F26A-CAB1-484E-8E21-ECBE8B134662")]
public interface ICamIpcSimulationSceneObject
```

## Properties

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationSceneObject_Color"></a> Color

```csharp
int Color { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationSceneObject_Id"></a> Id

```csharp
string Id { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationSceneObject_Kind"></a> Kind

```csharp
TCamApiSimulationSceneObjectKind Kind { get; }
```

#### Property Value

 [TCamApiSimulationSceneObjectKind](CAMAPI.SimulationScene.TCamApiSimulationSceneObjectKind.md)

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationSceneObject_ParentNodeId"></a> ParentNodeId

```csharp
string ParentNodeId { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationSceneObject_Revision"></a> Revision

```csharp
int Revision { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationSceneObject_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

