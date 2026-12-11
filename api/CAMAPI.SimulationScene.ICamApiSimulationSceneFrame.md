# <a id="CAMAPI_SimulationScene_ICamApiSimulationSceneFrame"></a> Interface ICamApiSimulationSceneFrame

Namespace: [CAMAPI.SimulationScene](CAMAPI.SimulationScene.md)  
Assembly: CAMAPI.SimulationScene.dll  

```csharp
[Guid("5480BC18-D859-4B1A-A989-9D63C2EE774C")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiSimulationSceneFrame
```

## Properties

### <a id="CAMAPI_SimulationScene_ICamApiSimulationSceneFrame_ChangedObjectCount"></a> ChangedObjectCount

```csharp
int ChangedObjectCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_SimulationScene_ICamApiSimulationSceneFrame_ChangedObjectIndex_System_Int32_"></a> ChangedObjectIndex\[int\]

```csharp
int ChangedObjectIndex[int Index] { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_SimulationScene_ICamApiSimulationSceneFrame_ChangedObjectRevision_System_Int32_"></a> ChangedObjectRevision\[int\]

```csharp
int ChangedObjectRevision[int Index] { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_SimulationScene_ICamApiSimulationSceneFrame_Generation"></a> Generation

```csharp
int Generation { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_SimulationScene_ICamApiSimulationSceneFrame_NodeCount"></a> NodeCount

```csharp
int NodeCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_SimulationScene_ICamApiSimulationSceneFrame_Number"></a> Number

```csharp
int Number { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_SimulationScene_ICamApiSimulationSceneFrame_CopyNodeMatrices_System_IntPtr_System_Int32_"></a> CopyNodeMatrices\(nint, int\)

```csharp
int CopyNodeMatrices(nint Matrices, int MatrixCapacity)
```

#### Parameters

`Matrices` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

`MatrixCapacity` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

