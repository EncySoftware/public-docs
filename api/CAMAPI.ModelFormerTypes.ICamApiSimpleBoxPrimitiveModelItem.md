# <a id="CAMAPI_ModelFormerTypes_ICamApiSimpleBoxPrimitiveModelItem"></a> Interface ICamApiSimpleBoxPrimitiveModelItem

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("AF772566-1B7C-47A3-8306-93FC4802E4B0")]
public interface ICamApiSimpleBoxPrimitiveModelItem
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiSimpleBoxPrimitiveModelItem_CreationMethod"></a> CreationMethod

```csharp
TSimpleBoxPrimitiveCreationMethod CreationMethod { get; set; }
```

#### Property Value

 [TSimpleBoxPrimitiveCreationMethod](CAMAPI.ModelFormerTypes.TSimpleBoxPrimitiveCreationMethod.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiSimpleBoxPrimitiveModelItem_Dimensions"></a> Dimensions

```csharp
TST3DPoint Dimensions { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiSimpleBoxPrimitiveModelItem_SecondPoint"></a> SecondPoint

```csharp
TST3DPoint SecondPoint { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiSimpleBoxPrimitiveModelItem_StartPoint"></a> StartPoint

```csharp
TST3DPoint StartPoint { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiSimpleBoxPrimitiveModelItem_SetAsCenterPoint_STTypes_TST3DPoint_System_Double_System_Double_System_Double_"></a> SetAsCenterPoint\(TST3DPoint, double, double, double\)

```csharp
void SetAsCenterPoint(TST3DPoint Centr, double dX, double dY, double dZ)
```

#### Parameters

`Centr` [TST3DPoint](STTypes.TST3DPoint.md)

`dX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dZ` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiSimpleBoxPrimitiveModelItem_SetAsCornerPoint_STTypes_TST3DPoint_System_Double_System_Double_System_Double_"></a> SetAsCornerPoint\(TST3DPoint, double, double, double\)

```csharp
void SetAsCornerPoint(TST3DPoint Corner, double dX, double dY, double dZ)
```

#### Parameters

`Corner` [TST3DPoint](STTypes.TST3DPoint.md)

`dX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dZ` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiSimpleBoxPrimitiveModelItem_SetAsTwoPoints_STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> SetAsTwoPoints\(TST3DPoint, TST3DPoint\)

```csharp
void SetAsTwoPoints(TST3DPoint P1, TST3DPoint P2)
```

#### Parameters

`P1` [TST3DPoint](STTypes.TST3DPoint.md)

`P2` [TST3DPoint](STTypes.TST3DPoint.md)

