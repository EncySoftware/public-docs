# <a id="CAMIPC_SimulationScene_ICamIpcSimulationSceneFrame"></a> Interface ICamIpcSimulationSceneFrame

Namespace: [CAMIPC.SimulationScene](CAMIPC.SimulationScene.md)  
Assembly: CAMIPC.SimulationScene.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("6164D166-38CA-4DA9-95AF-49247B540590")]
public interface ICamIpcSimulationSceneFrame
```

## Properties

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationSceneFrame_ChangedObjectCount"></a> ChangedObjectCount

```csharp
int ChangedObjectCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationSceneFrame_ChangedObjectIndex_System_Int32_"></a> ChangedObjectIndex\[int\]

```csharp
int ChangedObjectIndex[int Index] { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationSceneFrame_ChangedObjectRevision_System_Int32_"></a> ChangedObjectRevision\[int\]

```csharp
int ChangedObjectRevision[int Index] { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationSceneFrame_Generation"></a> Generation

```csharp
int Generation { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationSceneFrame_NodeCount"></a> NodeCount

```csharp
int NodeCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationSceneFrame_Number"></a> Number

```csharp
int Number { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationSceneFrame_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationSceneFrame_GetNodeMatrixData"></a> GetNodeMatrixData\(\)

```csharp
string GetNodeMatrixData()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

