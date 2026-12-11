# <a id="CAMIPC_Workpiece_ICamIpcWorkpieceSetup"></a> Interface ICamIpcWorkpieceSetup

Namespace: [CAMIPC.Workpiece](CAMIPC.Workpiece.md)  
Assembly: CAMIPC.Workpiece.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("29DC5FEE-A89A-4650-853A-B7DDB03A5347")]
public interface ICamIpcWorkpieceSetup
```

## Properties

### <a id="CAMIPC_Workpiece_ICamIpcWorkpieceSetup_MachineSideConnectorIndex"></a> MachineSideConnectorIndex

```csharp
int MachineSideConnectorIndex { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Workpiece_ICamIpcWorkpieceSetup_Offset"></a> Offset

```csharp
TST3DMatrix Offset { get; set; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_Workpiece_ICamIpcWorkpieceSetup_WorkpieceSideCoordinateSystemName"></a> WorkpieceSideCoordinateSystemName

```csharp
string WorkpieceSideCoordinateSystemName { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMIPC_Workpiece_ICamIpcWorkpieceSetup_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

