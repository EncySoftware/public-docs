# <a id="CAMAPI_Workpiece_ICamApiWorkpieceCoordinateSystem"></a> Interface ICamApiWorkpieceCoordinateSystem

Namespace: [CAMAPI.Workpiece](CAMAPI.Workpiece.md)  
Assembly: CAMAPI.Workpiece.dll  

```csharp
[Guid("B31672F7-67FE-4608-98EA-D16769ADCED8")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiWorkpieceCoordinateSystem
```

## Properties

### <a id="CAMAPI_Workpiece_ICamApiWorkpieceCoordinateSystem_CoordinateSystemName"></a> CoordinateSystemName

```csharp
string CoordinateSystemName { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Workpiece_ICamApiWorkpieceCoordinateSystem_ID"></a> ID

```csharp
string ID { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Workpiece_ICamApiWorkpieceCoordinateSystem_Mode"></a> Mode

```csharp
TCamApiWorkpieceCoordinateSystemMode Mode { get; set; }
```

#### Property Value

 [TCamApiWorkpieceCoordinateSystemMode](CAMAPI.Workpiece.TCamApiWorkpieceCoordinateSystemMode.md)

### <a id="CAMAPI_Workpiece_ICamApiWorkpieceCoordinateSystem_Offset"></a> Offset

```csharp
TST3DPoint Offset { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

