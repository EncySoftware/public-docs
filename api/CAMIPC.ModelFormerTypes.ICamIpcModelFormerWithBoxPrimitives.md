# <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithBoxPrimitives"></a> Interface ICamIpcModelFormerWithBoxPrimitives

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("498A17EF-E0C3-4326-9FF1-D2386F27172A")]
public interface ICamIpcModelFormerWithBoxPrimitives
```

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithBoxPrimitives_AddBox_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddBox\(ref TExecuteContext\)

```csharp
ICamIpcBoxPrimitiveModelItem AddBox(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithBoxPrimitives_AddBoxAround_CAMAPI_ModelFormerTypes_TModelFormerDefinitionMethod_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddBoxAround\(TModelFormerDefinitionMethod, double, double, double, double, double, double, ref TExecuteContext\)

```csharp
ICamIpcBoxPrimitiveModelItem AddBoxAround(TModelFormerDefinitionMethod Method, double XMinStock, double XMaxStock, double YMinStock, double YMaxStock, double ZMinStock, double ZMaxStock, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Method` [TModelFormerDefinitionMethod](CAMAPI.ModelFormerTypes.TModelFormerDefinitionMethod.md)

`XMinStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`XMaxStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`YMinStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`YMaxStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ZMinStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ZMaxStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithBoxPrimitives_AddBoxAroundGeomModel_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddBoxAroundGeomModel\(ref TExecuteContext\)

```csharp
ICamIpcBoxPrimitiveModelItem AddBoxAroundGeomModel(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithBoxPrimitives_AddBoxAroundJobAssignment_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddBoxAroundJobAssignment\(ref TExecuteContext\)

```csharp
ICamIpcBoxPrimitiveModelItem AddBoxAroundJobAssignment(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithBoxPrimitives_AddBoxAroundPart_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddBoxAroundPart\(ref TExecuteContext\)

```csharp
ICamIpcBoxPrimitiveModelItem AddBoxAroundPart(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithBoxPrimitives_AddBoxFromBottomSouthwestPoint_STTypes_TST3DPoint_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddBoxFromBottomSouthwestPoint\(TST3DPoint, double, double, double, ref TExecuteContext\)

```csharp
ICamIpcBoxPrimitiveModelItem AddBoxFromBottomSouthwestPoint(TST3DPoint Corner, double dX, double dY, double dZ, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Corner` [TST3DPoint](STTypes.TST3DPoint.md)

`dX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dZ` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithBoxPrimitives_AddBoxFromCenterPoint_STTypes_TST3DPoint_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddBoxFromCenterPoint\(TST3DPoint, double, double, double, ref TExecuteContext\)

```csharp
ICamIpcBoxPrimitiveModelItem AddBoxFromCenterPoint(TST3DPoint Centr, double dX, double dY, double dZ, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Centr` [TST3DPoint](STTypes.TST3DPoint.md)

`dX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dZ` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithBoxPrimitives_AddBoxFromTwoPoints_STTypes_TST3DPoint_STTypes_TST3DPoint_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddBoxFromTwoPoints\(TST3DPoint, TST3DPoint, ref TExecuteContext\)

```csharp
ICamIpcBoxPrimitiveModelItem AddBoxFromTwoPoints(TST3DPoint P1, TST3DPoint P2, ref TExecuteContext ExecuteContext)
```

#### Parameters

`P1` [TST3DPoint](STTypes.TST3DPoint.md)

`P2` [TST3DPoint](STTypes.TST3DPoint.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithBoxPrimitives_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

