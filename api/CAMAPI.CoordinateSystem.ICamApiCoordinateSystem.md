# <a id="CAMAPI_CoordinateSystem_ICamApiCoordinateSystem"></a> Interface ICamApiCoordinateSystem

Namespace: [CAMAPI.CoordinateSystem](CAMAPI.CoordinateSystem.md)  
Assembly: CAMAPI.CoordinateSystem.dll  

```csharp
[Guid("09655B57-46AF-4899-AF44-53479B70E8D8")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiCoordinateSystem
```

## Properties

### <a id="CAMAPI_CoordinateSystem_ICamApiCoordinateSystem_Color"></a> Color

```csharp
int Color { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CoordinateSystem_ICamApiCoordinateSystem_Matrix"></a> Matrix

```csharp
TST3DMatrix Matrix { get; set; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_CoordinateSystem_ICamApiCoordinateSystem_Name"></a> Name

```csharp
string Name { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CoordinateSystem_ICamApiCoordinateSystem_Parent"></a> Parent

```csharp
ICamApiCoordinateSystem Parent { get; }
```

#### Property Value

 [ICamApiCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiCoordinateSystem.md)

