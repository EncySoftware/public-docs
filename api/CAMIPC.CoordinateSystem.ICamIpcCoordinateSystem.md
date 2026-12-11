# <a id="CAMIPC_CoordinateSystem_ICamIpcCoordinateSystem"></a> Interface ICamIpcCoordinateSystem

Namespace: [CAMIPC.CoordinateSystem](CAMIPC.CoordinateSystem.md)  
Assembly: CAMIPC.CoordinateSystem.dll  

```csharp
[Guid("DC7264BF-5FE5-46DC-9308-0B1C2223BFCE")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcCoordinateSystem
```

## Properties

### <a id="CAMIPC_CoordinateSystem_ICamIpcCoordinateSystem_Color"></a> Color

```csharp
int Color { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_CoordinateSystem_ICamIpcCoordinateSystem_Matrix"></a> Matrix

```csharp
TST3DMatrix Matrix { get; set; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_CoordinateSystem_ICamIpcCoordinateSystem_Name"></a> Name

```csharp
string Name { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_CoordinateSystem_ICamIpcCoordinateSystem_Parent"></a> Parent

```csharp
ICamIpcCoordinateSystem Parent { get; }
```

#### Property Value

 [ICamIpcCoordinateSystem](CAMIPC.CoordinateSystem.ICamIpcCoordinateSystem.md)

## Methods

### <a id="CAMIPC_CoordinateSystem_ICamIpcCoordinateSystem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

