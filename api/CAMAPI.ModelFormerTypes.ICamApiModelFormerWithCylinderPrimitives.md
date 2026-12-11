# <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithCylinderPrimitives"></a> Interface ICamApiModelFormerWithCylinderPrimitives

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("DA1BE712-3084-4E7D-AFC3-32184BF01DC8")]
public interface ICamApiModelFormerWithCylinderPrimitives
```

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithCylinderPrimitives_AddCylinderAround_CAMAPI_ModelFormerTypes_TModelFormerDefinitionMethod_CAMAPI_ModelFormerTypes_TCylinderAxisType_System_Boolean_System_Boolean_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddCylinderAround\(TModelFormerDefinitionMethod, TCylinderAxisType, bool, bool, double, double, double, out TResultStatus\)

```csharp
ICamApiCylinderPrimitiveModelItem AddCylinderAround(TModelFormerDefinitionMethod Method, TCylinderAxisType Axis, bool CenterIsCenterOfBox, bool IsCircumscribedAroundBox, double RadStock, double HMinStock, double HMaxStock, out TResultStatus ret)
```

#### Parameters

`Method` [TModelFormerDefinitionMethod](CAMAPI.ModelFormerTypes.TModelFormerDefinitionMethod.md)

`Axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

`CenterIsCenterOfBox` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`IsCircumscribedAroundBox` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`RadStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`HMinStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`HMaxStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithCylinderPrimitives_AddCylinderAroundGeomModel_CAMAPI_ResultStatus_TResultStatus__"></a> AddCylinderAroundGeomModel\(out TResultStatus\)

```csharp
ICamApiCylinderPrimitiveModelItem AddCylinderAroundGeomModel(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithCylinderPrimitives_AddCylinderAroundJobAssignment_CAMAPI_ResultStatus_TResultStatus__"></a> AddCylinderAroundJobAssignment\(out TResultStatus\)

```csharp
ICamApiCylinderPrimitiveModelItem AddCylinderAroundJobAssignment(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithCylinderPrimitives_AddCylinderAroundPart_CAMAPI_ResultStatus_TResultStatus__"></a> AddCylinderAroundPart\(out TResultStatus\)

```csharp
ICamApiCylinderPrimitiveModelItem AddCylinderAroundPart(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithCylinderPrimitives_AddCylinderFromCenterPoint_CAMAPI_ModelFormerTypes_TCylinderAxisType_STTypes_TST3DPoint_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddCylinderFromCenterPoint\(TCylinderAxisType, TST3DPoint, double, double, double, out TResultStatus\)

```csharp
ICamApiCylinderPrimitiveModelItem AddCylinderFromCenterPoint(TCylinderAxisType Axis, TST3DPoint Center, double HMin, double HMax, double Radius, out TResultStatus ret)
```

#### Parameters

`Axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

`Center` [TST3DPoint](STTypes.TST3DPoint.md)

`HMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`HMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithCylinderPrimitives_AddTubeAround_CAMAPI_ModelFormerTypes_TModelFormerDefinitionMethod_CAMAPI_ModelFormerTypes_TCylinderAxisType_System_Boolean_System_Boolean_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddTubeAround\(TModelFormerDefinitionMethod, TCylinderAxisType, bool, bool, double, double, double, double, out TResultStatus\)

```csharp
ICamApiCylinderPrimitiveModelItem AddTubeAround(TModelFormerDefinitionMethod Method, TCylinderAxisType Axis, bool CenterIsCenterOfBox, bool IsCircumscribedAroundBox, double RadStock, double HMinStock, double HMaxStock, double HoleRadStock, out TResultStatus ret)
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

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithCylinderPrimitives_AddTubeAroundGeomModel_CAMAPI_ResultStatus_TResultStatus__"></a> AddTubeAroundGeomModel\(out TResultStatus\)

```csharp
ICamApiCylinderPrimitiveModelItem AddTubeAroundGeomModel(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithCylinderPrimitives_AddTubeAroundJobAssignment_CAMAPI_ResultStatus_TResultStatus__"></a> AddTubeAroundJobAssignment\(out TResultStatus\)

```csharp
ICamApiCylinderPrimitiveModelItem AddTubeAroundJobAssignment(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithCylinderPrimitives_AddTubeAroundPart_CAMAPI_ResultStatus_TResultStatus__"></a> AddTubeAroundPart\(out TResultStatus\)

```csharp
ICamApiCylinderPrimitiveModelItem AddTubeAroundPart(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithCylinderPrimitives_AddTubeFromCenterPoint_CAMAPI_ModelFormerTypes_TCylinderAxisType_STTypes_TST3DPoint_System_Double_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> AddTubeFromCenterPoint\(TCylinderAxisType, TST3DPoint, double, double, double, double, out TResultStatus\)

```csharp
ICamApiCylinderPrimitiveModelItem AddTubeFromCenterPoint(TCylinderAxisType Axis, TST3DPoint Center, double HMin, double HMax, double Radius, double HoleRadius, out TResultStatus ret)
```

#### Parameters

`Axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

`Center` [TST3DPoint](STTypes.TST3DPoint.md)

`HMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`HMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`HoleRadius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithCylinderPrimitives_GetDefaultAxis_CAMAPI_ModelFormerTypes_TCylinderAxisType__CAMAPI_ResultStatus_TResultStatus__"></a> GetDefaultAxis\(out TCylinderAxisType, out TResultStatus\)

```csharp
bool GetDefaultAxis(out TCylinderAxisType Axis, out TResultStatus ResultStatus)
```

#### Parameters

`Axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

