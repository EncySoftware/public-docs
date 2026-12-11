# <a id="CAMAPI_DotnetHelper_ModelFormerWithCylinderPrimitivesHelper"></a> Class ModelFormerWithCylinderPrimitivesHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelFormerWithCylinderPrimitives](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithCylinderPrimitives.md)

```csharp
public static class ModelFormerWithCylinderPrimitivesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithCylinderPrimitivesHelper](CAMAPI.DotnetHelper.ModelFormerWithCylinderPrimitivesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelFormerWithCylinderPrimitivesHelper_AddCylinderAround_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithCylinderPrimitives__CAMAPI_ModelFormerTypes_TModelFormerDefinitionMethod_CAMAPI_ModelFormerTypes_TCylinderAxisType_System_Boolean_System_Boolean_System_Double_System_Double_System_Double_"></a> AddCylinderAround\(ComWrapper<ICamApiModelFormerWithCylinderPrimitives\>, TModelFormerDefinitionMethod, TCylinderAxisType, bool, bool, double, double, double\)

Add a cylinder around the part, the job assignment or the selected geometry model (method: mfdmAroundPart,
mfdmAroundJobAssignment, mfdmAroundGeomModel) with the given axis, center, circumscription flag and stocks. The
cylinder is calculated once, with these values. Another method is an error.

```csharp
public static ComWrapper<ICamApiCylinderPrimitiveModelItem> AddCylinderAround(this ComWrapper<ICamApiModelFormerWithCylinderPrimitives> modelFormerWithCylinderPrimitivesCom, TModelFormerDefinitionMethod method, TCylinderAxisType axis, bool centerIsCenterOfBox, bool isCircumscribedAroundBox, double radStock, double hMinStock, double hMaxStock)
```

#### Parameters

`modelFormerWithCylinderPrimitivesCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithCylinderPrimitives](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithCylinderPrimitives.md)\>

`method` [TModelFormerDefinitionMethod](CAMAPI.ModelFormerTypes.TModelFormerDefinitionMethod.md)

`axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

`centerIsCenterOfBox` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`isCircumscribedAroundBox` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`radStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`hMinStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`hMaxStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithCylinderPrimitivesHelper_AddCylinderAroundGeomModel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithCylinderPrimitives__"></a> AddCylinderAroundGeomModel\(ComWrapper<ICamApiModelFormerWithCylinderPrimitives\>\)

```csharp
public static ComWrapper<ICamApiCylinderPrimitiveModelItem> AddCylinderAroundGeomModel(this ComWrapper<ICamApiModelFormerWithCylinderPrimitives> modelFormerWithCylinderPrimitivesCom)
```

#### Parameters

`modelFormerWithCylinderPrimitivesCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithCylinderPrimitives](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithCylinderPrimitives.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithCylinderPrimitivesHelper_AddCylinderAroundJobAssignment_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithCylinderPrimitives__"></a> AddCylinderAroundJobAssignment\(ComWrapper<ICamApiModelFormerWithCylinderPrimitives\>\)

```csharp
public static ComWrapper<ICamApiCylinderPrimitiveModelItem> AddCylinderAroundJobAssignment(this ComWrapper<ICamApiModelFormerWithCylinderPrimitives> modelFormerWithCylinderPrimitivesCom)
```

#### Parameters

`modelFormerWithCylinderPrimitivesCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithCylinderPrimitives](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithCylinderPrimitives.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithCylinderPrimitivesHelper_AddCylinderAroundPart_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithCylinderPrimitives__"></a> AddCylinderAroundPart\(ComWrapper<ICamApiModelFormerWithCylinderPrimitives\>\)

```csharp
public static ComWrapper<ICamApiCylinderPrimitiveModelItem> AddCylinderAroundPart(this ComWrapper<ICamApiModelFormerWithCylinderPrimitives> modelFormerWithCylinderPrimitivesCom)
```

#### Parameters

`modelFormerWithCylinderPrimitivesCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithCylinderPrimitives](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithCylinderPrimitives.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithCylinderPrimitivesHelper_AddCylinderFromCenterPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithCylinderPrimitives__CAMAPI_ModelFormerTypes_TCylinderAxisType_STTypes_TST3DPoint_System_Double_System_Double_System_Double_"></a> AddCylinderFromCenterPoint\(ComWrapper<ICamApiModelFormerWithCylinderPrimitives\>, TCylinderAxisType, TST3DPoint, double, double, double\)

```csharp
public static ComWrapper<ICamApiCylinderPrimitiveModelItem> AddCylinderFromCenterPoint(this ComWrapper<ICamApiModelFormerWithCylinderPrimitives> modelFormerWithCylinderPrimitivesCom, TCylinderAxisType axis, TST3DPoint center, double hMin, double hMax, double radius)
```

#### Parameters

`modelFormerWithCylinderPrimitivesCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithCylinderPrimitives](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithCylinderPrimitives.md)\>

`axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

`center` [TST3DPoint](STTypes.TST3DPoint.md)

`hMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`hMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithCylinderPrimitivesHelper_AddTubeAround_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithCylinderPrimitives__CAMAPI_ModelFormerTypes_TModelFormerDefinitionMethod_CAMAPI_ModelFormerTypes_TCylinderAxisType_System_Boolean_System_Boolean_System_Double_System_Double_System_Double_System_Double_"></a> AddTubeAround\(ComWrapper<ICamApiModelFormerWithCylinderPrimitives\>, TModelFormerDefinitionMethod, TCylinderAxisType, bool, bool, double, double, double, double\)

Add a tube around the part, the job assignment or the selected geometry model, as AddCylinderAround, with the
stock of the hole holeRadStock.

```csharp
public static ComWrapper<ICamApiCylinderPrimitiveModelItem> AddTubeAround(this ComWrapper<ICamApiModelFormerWithCylinderPrimitives> modelFormerWithCylinderPrimitivesCom, TModelFormerDefinitionMethod method, TCylinderAxisType axis, bool centerIsCenterOfBox, bool isCircumscribedAroundBox, double radStock, double hMinStock, double hMaxStock, double holeRadStock)
```

#### Parameters

`modelFormerWithCylinderPrimitivesCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithCylinderPrimitives](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithCylinderPrimitives.md)\>

`method` [TModelFormerDefinitionMethod](CAMAPI.ModelFormerTypes.TModelFormerDefinitionMethod.md)

`axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

`centerIsCenterOfBox` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`isCircumscribedAroundBox` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`radStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`hMinStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`hMaxStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`holeRadStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithCylinderPrimitivesHelper_AddTubeAroundGeomModel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithCylinderPrimitives__"></a> AddTubeAroundGeomModel\(ComWrapper<ICamApiModelFormerWithCylinderPrimitives\>\)

```csharp
public static ComWrapper<ICamApiCylinderPrimitiveModelItem> AddTubeAroundGeomModel(this ComWrapper<ICamApiModelFormerWithCylinderPrimitives> modelFormerWithCylinderPrimitivesCom)
```

#### Parameters

`modelFormerWithCylinderPrimitivesCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithCylinderPrimitives](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithCylinderPrimitives.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithCylinderPrimitivesHelper_AddTubeAroundJobAssignment_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithCylinderPrimitives__"></a> AddTubeAroundJobAssignment\(ComWrapper<ICamApiModelFormerWithCylinderPrimitives\>\)

```csharp
public static ComWrapper<ICamApiCylinderPrimitiveModelItem> AddTubeAroundJobAssignment(this ComWrapper<ICamApiModelFormerWithCylinderPrimitives> modelFormerWithCylinderPrimitivesCom)
```

#### Parameters

`modelFormerWithCylinderPrimitivesCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithCylinderPrimitives](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithCylinderPrimitives.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithCylinderPrimitivesHelper_AddTubeAroundPart_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithCylinderPrimitives__"></a> AddTubeAroundPart\(ComWrapper<ICamApiModelFormerWithCylinderPrimitives\>\)

```csharp
public static ComWrapper<ICamApiCylinderPrimitiveModelItem> AddTubeAroundPart(this ComWrapper<ICamApiModelFormerWithCylinderPrimitives> modelFormerWithCylinderPrimitivesCom)
```

#### Parameters

`modelFormerWithCylinderPrimitivesCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithCylinderPrimitives](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithCylinderPrimitives.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithCylinderPrimitivesHelper_AddTubeFromCenterPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithCylinderPrimitives__CAMAPI_ModelFormerTypes_TCylinderAxisType_STTypes_TST3DPoint_System_Double_System_Double_System_Double_System_Double_"></a> AddTubeFromCenterPoint\(ComWrapper<ICamApiModelFormerWithCylinderPrimitives\>, TCylinderAxisType, TST3DPoint, double, double, double, double\)

```csharp
public static ComWrapper<ICamApiCylinderPrimitiveModelItem> AddTubeFromCenterPoint(this ComWrapper<ICamApiModelFormerWithCylinderPrimitives> modelFormerWithCylinderPrimitivesCom, TCylinderAxisType axis, TST3DPoint center, double hMin, double hMax, double radius, double holeRadius)
```

#### Parameters

`modelFormerWithCylinderPrimitivesCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithCylinderPrimitives](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithCylinderPrimitives.md)\>

`axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

`center` [TST3DPoint](STTypes.TST3DPoint.md)

`hMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`hMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`holeRadius` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCylinderPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiCylinderPrimitiveModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithCylinderPrimitivesHelper_AsWithCylinderPrimitives_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> AsWithCylinderPrimitives\(ComWrapper<ICamApiModelFormer\>\)

```csharp
public static ComWrapper<ICamApiModelFormerWithCylinderPrimitives> AsWithCylinderPrimitives(this ComWrapper<ICamApiModelFormer> mfCom)
```

#### Parameters

`mfCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithCylinderPrimitives](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithCylinderPrimitives.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithCylinderPrimitivesHelper_GetDefaultAxis_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithCylinderPrimitives__"></a> GetDefaultAxis\(ComWrapper<ICamApiModelFormerWithCylinderPrimitives\>\)

Axis to offer for a new cylinder or tube: the axis of the global geometry CS the machine turns the workpiece
around. Null when there is none: the machine does not turn or turns around no axis of this CS.

```csharp
public static TCylinderAxisType? GetDefaultAxis(this ComWrapper<ICamApiModelFormerWithCylinderPrimitives> modelFormerWithCylinderPrimitivesCom)
```

#### Parameters

`modelFormerWithCylinderPrimitivesCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithCylinderPrimitives](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithCylinderPrimitives.md)\>

#### Returns

 [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)?

### <a id="CAMAPI_DotnetHelper_ModelFormerWithCylinderPrimitivesHelper_TryGetDefaultAxis_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithCylinderPrimitives__CAMAPI_ModelFormerTypes_TCylinderAxisType__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetDefaultAxis\(ComWrapper<ICamApiModelFormerWithCylinderPrimitives\>, out TCylinderAxisType, out TResultStatus\)

Axis to offer for a new cylinder or tube: the axis of the global geometry CS the machine turns the workpiece
around. False when there is none: the machine does not turn or turns around no axis of this CS.

```csharp
public static bool TryGetDefaultAxis(this ComWrapper<ICamApiModelFormerWithCylinderPrimitives> modelFormerWithCylinderPrimitivesCom, out TCylinderAxisType axis, out TResultStatus status)
```

#### Parameters

`modelFormerWithCylinderPrimitivesCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithCylinderPrimitives](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithCylinderPrimitives.md)\>

`axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

