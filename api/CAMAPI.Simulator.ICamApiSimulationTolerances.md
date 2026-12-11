# <a id="CAMAPI_Simulator_ICamApiSimulationTolerances"></a> Interface ICamApiSimulationTolerances

Namespace: [CAMAPI.Simulator](CAMAPI.Simulator.md)  
Assembly: CAMAPI.Simulator.dll  

```csharp
[Guid("1C505C45-88C3-49B9-B440-1CABE55D04AB")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiSimulationTolerances
```

## Properties

### <a id="CAMAPI_Simulator_ICamApiSimulationTolerances_ModelTolerance"></a> ModelTolerance

```csharp
ICamApiSimulationObjectTolerance ModelTolerance { get; }
```

#### Property Value

 [ICamApiSimulationObjectTolerance](CAMAPI.Simulator.ICamApiSimulationObjectTolerance.md)

### <a id="CAMAPI_Simulator_ICamApiSimulationTolerances_ToolTolerance"></a> ToolTolerance

```csharp
ICamApiSimulationObjectTolerance ToolTolerance { get; }
```

#### Property Value

 [ICamApiSimulationObjectTolerance](CAMAPI.Simulator.ICamApiSimulationObjectTolerance.md)

### <a id="CAMAPI_Simulator_ICamApiSimulationTolerances_UseApproxToolpath"></a> UseApproxToolpath

```csharp
bool UseApproxToolpath { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Simulator_ICamApiSimulationTolerances_UseOneWorkpieceForAllCopies"></a> UseOneWorkpieceForAllCopies

```csharp
bool UseOneWorkpieceForAllCopies { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

