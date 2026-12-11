# <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithCylinderPrimitives"></a> Interface ICamIpcModelFormerWithCylinderPrimitives

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("182382D6-3566-4C11-AA24-A91CC3108609")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcModelFormerWithCylinderPrimitives
```

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithCylinderPrimitives_AddCylinderAround_CAMAPI_ModelFormerTypes_TModelFormerDefinitionMethod_CAMAPI_ModelFormerTypes_TCylinderAxisType_System_Boolean_System_Boolean_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddCylinderAround\(TModelFormerDefinitionMethod, TCylinderAxisType, bool, bool, double, double, double, ref TExecuteContext\)

```csharp
ICamIpcCylinderPrimitiveModelItem AddCylinderAround(TModelFormerDefinitionMethod Method, TCylinderAxisType Axis, bool CenterIsCenterOfBox, bool IsCircumscribedAroundBox, double RadStock, double HMinStock, double HMaxStock, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Method` [TModelFormerDefinitionMethod](CAMAPI.ModelFormerTypes.TModelFormerDefinitionMethod.md)

`Axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

`CenterIsCenterOfBox` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`IsCircumscribedAroundBox` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`RadStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`HMinStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`HMaxStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcCylinderPrimitiveModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithCylinderPrimitives_AddCylinderAroundGeomModel_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddCylinderAroundGeomModel\(ref TExecuteContext\)

```csharp
ICamIpcCylinderPrimitiveModelItem AddCylinderAroundGeomModel(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcCylinderPrimitiveModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithCylinderPrimitives_AddCylinderAroundJobAssignment_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddCylinderAroundJobAssignment\(ref TExecuteContext\)

```csharp
ICamIpcCylinderPrimitiveModelItem AddCylinderAroundJobAssignment(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcCylinderPrimitiveModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithCylinderPrimitives_AddCylinderAroundPart_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddCylinderAroundPart\(ref TExecuteContext\)

```csharp
ICamIpcCylinderPrimitiveModelItem AddCylinderAroundPart(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcCylinderPrimitiveModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithCylinderPrimitives_AddCylinderFromCenterPoint_CAMAPI_ModelFormerTypes_TCylinderAxisType_STTypes_TST3DPoint_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddCylinderFromCenterPoint\(TCylinderAxisType, TST3DPoint, double, double, double, ref TExecuteContext\)

```csharp
ICamIpcCylinderPrimitiveModelItem AddCylinderFromCenterPoint(TCylinderAxisType Axis, TST3DPoint Center, double HMin, double HMax, double Radius, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

`Center` [TST3DPoint](STTypes.TST3DPoint.md)

`HMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`HMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcCylinderPrimitiveModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithCylinderPrimitives_AddTubeAround_CAMAPI_ModelFormerTypes_TModelFormerDefinitionMethod_CAMAPI_ModelFormerTypes_TCylinderAxisType_System_Boolean_System_Boolean_System_Double_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddTubeAround\(TModelFormerDefinitionMethod, TCylinderAxisType, bool, bool, double, double, double, double, ref TExecuteContext\)

```csharp
ICamIpcCylinderPrimitiveModelItem AddTubeAround(TModelFormerDefinitionMethod Method, TCylinderAxisType Axis, bool CenterIsCenterOfBox, bool IsCircumscribedAroundBox, double RadStock, double HMinStock, double HMaxStock, double HoleRadStock, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Method` [TModelFormerDefinitionMethod](CAMAPI.ModelFormerTypes.TModelFormerDefinitionMethod.md)

`Axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

`CenterIsCenterOfBox` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`IsCircumscribedAroundBox` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`RadStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`HMinStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`HMaxStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`HoleRadStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcCylinderPrimitiveModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithCylinderPrimitives_AddTubeAroundGeomModel_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddTubeAroundGeomModel\(ref TExecuteContext\)

```csharp
ICamIpcCylinderPrimitiveModelItem AddTubeAroundGeomModel(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcCylinderPrimitiveModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithCylinderPrimitives_AddTubeAroundJobAssignment_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddTubeAroundJobAssignment\(ref TExecuteContext\)

```csharp
ICamIpcCylinderPrimitiveModelItem AddTubeAroundJobAssignment(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcCylinderPrimitiveModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithCylinderPrimitives_AddTubeAroundPart_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddTubeAroundPart\(ref TExecuteContext\)

```csharp
ICamIpcCylinderPrimitiveModelItem AddTubeAroundPart(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcCylinderPrimitiveModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithCylinderPrimitives_AddTubeFromCenterPoint_CAMAPI_ModelFormerTypes_TCylinderAxisType_STTypes_TST3DPoint_System_Double_System_Double_System_Double_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddTubeFromCenterPoint\(TCylinderAxisType, TST3DPoint, double, double, double, double, ref TExecuteContext\)

```csharp
ICamIpcCylinderPrimitiveModelItem AddTubeFromCenterPoint(TCylinderAxisType Axis, TST3DPoint Center, double HMin, double HMax, double Radius, double HoleRadius, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

`Center` [TST3DPoint](STTypes.TST3DPoint.md)

`HMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`HMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`HoleRadius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcCylinderPrimitiveModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithCylinderPrimitives_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

