# <a id="CAMAPI_PartStage_ICamApiPartStage"></a> Interface ICamApiPartStage

Namespace: [CAMAPI.PartStage](CAMAPI.PartStage.md)  
Assembly: CAMAPI.PartStage.dll  

```csharp
[Guid("6CD5643E-6983-4D42-A303-5ED83C03C989")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiPartStage
```

## Properties

### <a id="CAMAPI_PartStage_ICamApiPartStage_Machine"></a> Machine

```csharp
ICamApiMachine Machine { get; }
```

#### Property Value

 [ICamApiMachine](CAMAPI.Machine.ICamApiMachine.md)

### <a id="CAMAPI_PartStage_ICamApiPartStage_PartIndex"></a> PartIndex

```csharp
int PartIndex { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_PartStage_ICamApiPartStage_SetupStageIndex"></a> SetupStageIndex

```csharp
int SetupStageIndex { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_PartStage_ICamApiPartStage_WorkpieceCoordinateSystem"></a> WorkpieceCoordinateSystem

```csharp
ICamApiWorkpieceCoordinateSystem WorkpieceCoordinateSystem { get; }
```

#### Property Value

 [ICamApiWorkpieceCoordinateSystem](CAMAPI.Workpiece.ICamApiWorkpieceCoordinateSystem.md)

### <a id="CAMAPI_PartStage_ICamApiPartStage_WorkpieceSetup"></a> WorkpieceSetup

```csharp
ICamApiWorkpieceSetup WorkpieceSetup { get; }
```

#### Property Value

 [ICamApiWorkpieceSetup](CAMAPI.Workpiece.ICamApiWorkpieceSetup.md)

