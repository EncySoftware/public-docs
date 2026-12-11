# <a id="CAMIPC_PartStage_ICamIpcPartStage"></a> Interface ICamIpcPartStage

Namespace: [CAMIPC.PartStage](CAMIPC.PartStage.md)  
Assembly: CAMIPC.PartStage.dll  

```csharp
[Guid("3B712A2A-C415-49CA-9F5B-E34288BFA160")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcPartStage
```

## Properties

### <a id="CAMIPC_PartStage_ICamIpcPartStage_Machine"></a> Machine

```csharp
ICamIpcMachine Machine { get; }
```

#### Property Value

 [ICamIpcMachine](CAMIPC.Machine.ICamIpcMachine.md)

### <a id="CAMIPC_PartStage_ICamIpcPartStage_PartIndex"></a> PartIndex

```csharp
int PartIndex { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_PartStage_ICamIpcPartStage_SetupStageIndex"></a> SetupStageIndex

```csharp
int SetupStageIndex { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_PartStage_ICamIpcPartStage_WorkpieceCoordinateSystem"></a> WorkpieceCoordinateSystem

```csharp
ICamIpcWorkpieceCoordinateSystem WorkpieceCoordinateSystem { get; }
```

#### Property Value

 [ICamIpcWorkpieceCoordinateSystem](CAMIPC.Workpiece.ICamIpcWorkpieceCoordinateSystem.md)

### <a id="CAMIPC_PartStage_ICamIpcPartStage_WorkpieceSetup"></a> WorkpieceSetup

```csharp
ICamIpcWorkpieceSetup WorkpieceSetup { get; }
```

#### Property Value

 [ICamIpcWorkpieceSetup](CAMIPC.Workpiece.ICamIpcWorkpieceSetup.md)

## Methods

### <a id="CAMIPC_PartStage_ICamIpcPartStage_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

