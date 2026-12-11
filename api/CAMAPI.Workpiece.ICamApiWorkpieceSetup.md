# <a id="CAMAPI_Workpiece_ICamApiWorkpieceSetup"></a> Interface ICamApiWorkpieceSetup

Namespace: [CAMAPI.Workpiece](CAMAPI.Workpiece.md)  
Assembly: CAMAPI.Workpiece.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("3B1C2D3E-4F5A-6B7C-8D9E-A0B1C2D3E4F5")]
public interface ICamApiWorkpieceSetup
```

## Properties

### <a id="CAMAPI_Workpiece_ICamApiWorkpieceSetup_MachineSideConnectorIndex"></a> MachineSideConnectorIndex

```csharp
int MachineSideConnectorIndex { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Workpiece_ICamApiWorkpieceSetup_Offset"></a> Offset

```csharp
TST3DMatrix Offset { get; set; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_Workpiece_ICamApiWorkpieceSetup_WorkpieceSideCoordinateSystemName"></a> WorkpieceSideCoordinateSystemName

```csharp
string WorkpieceSideCoordinateSystemName { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

