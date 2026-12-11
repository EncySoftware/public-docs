# <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithBoxPrimitives"></a> Interface ICamApiModelFormerWithBoxPrimitives

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[Guid("44C3CBA3-DB9A-4E76-83B8-3B534A77319A")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiModelFormerWithBoxPrimitives
```

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithBoxPrimitives_AddBox_CAMAPI_ResultStatus_TResultStatus__"></a> AddBox\(out TResultStatus\)

```csharp
ICamApiBoxPrimitiveModelItem AddBox(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiBoxPrimitiveModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithBoxPrimitives_AddBoxAround_CAMAPI_ModelFormerTypes_TModelFormerDefinitionMethod_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddBoxAround\(TModelFormerDefinitionMethod, double, double, double, double, double, double, out TResultStatus\)

```csharp
ICamApiBoxPrimitiveModelItem AddBoxAround(TModelFormerDefinitionMethod Method, double XMinStock, double XMaxStock, double YMinStock, double YMaxStock, double ZMinStock, double ZMaxStock, out TResultStatus ret)
```

#### Parameters

`Method` [TModelFormerDefinitionMethod](CAMAPI.ModelFormerTypes.TModelFormerDefinitionMethod.md)

`XMinStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`XMaxStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`YMinStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`YMaxStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ZMinStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ZMaxStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiBoxPrimitiveModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithBoxPrimitives_AddBoxAroundGeomModel_CAMAPI_ResultStatus_TResultStatus__"></a> AddBoxAroundGeomModel\(out TResultStatus\)

```csharp
ICamApiBoxPrimitiveModelItem AddBoxAroundGeomModel(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiBoxPrimitiveModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithBoxPrimitives_AddBoxAroundJobAssignment_CAMAPI_ResultStatus_TResultStatus__"></a> AddBoxAroundJobAssignment\(out TResultStatus\)

```csharp
ICamApiBoxPrimitiveModelItem AddBoxAroundJobAssignment(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiBoxPrimitiveModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithBoxPrimitives_AddBoxAroundPart_CAMAPI_ResultStatus_TResultStatus__"></a> AddBoxAroundPart\(out TResultStatus\)

```csharp
ICamApiBoxPrimitiveModelItem AddBoxAroundPart(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiBoxPrimitiveModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithBoxPrimitives_AddBoxFromBottomSouthwestPoint_STTypes_TST3DPoint_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddBoxFromBottomSouthwestPoint\(TST3DPoint, double, double, double, out TResultStatus\)

```csharp
ICamApiBoxPrimitiveModelItem AddBoxFromBottomSouthwestPoint(TST3DPoint Corner, double dX, double dY, double dZ, out TResultStatus ret)
```

#### Parameters

`Corner` [TST3DPoint](STTypes.TST3DPoint.md)

`dX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dZ` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiBoxPrimitiveModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithBoxPrimitives_AddBoxFromCenterPoint_STTypes_TST3DPoint_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddBoxFromCenterPoint\(TST3DPoint, double, double, double, out TResultStatus\)

```csharp
ICamApiBoxPrimitiveModelItem AddBoxFromCenterPoint(TST3DPoint Centr, double dX, double dY, double dZ, out TResultStatus ret)
```

#### Parameters

`Centr` [TST3DPoint](STTypes.TST3DPoint.md)

`dX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dZ` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiBoxPrimitiveModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithBoxPrimitives_AddBoxFromTwoPoints_STTypes_TST3DPoint_STTypes_TST3DPoint_CAMAPI_ResultStatus_TResultStatus__"></a> AddBoxFromTwoPoints\(TST3DPoint, TST3DPoint, out TResultStatus\)

```csharp
ICamApiBoxPrimitiveModelItem AddBoxFromTwoPoints(TST3DPoint P1, TST3DPoint P2, out TResultStatus ret)
```

#### Parameters

`P1` [TST3DPoint](STTypes.TST3DPoint.md)

`P2` [TST3DPoint](STTypes.TST3DPoint.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiBoxPrimitiveModelItem.md)

