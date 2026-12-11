# <a id="CAMIPC_DotnetHelper_ModelFormerWithCylinderPrimitivesHelper"></a> Class ModelFormerWithCylinderPrimitivesHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcModelFormerWithCylinderPrimitives](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithCylinderPrimitives.md)

```csharp
public static class ModelFormerWithCylinderPrimitivesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithCylinderPrimitivesHelper](CAMIPC.DotnetHelper.ModelFormerWithCylinderPrimitivesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ModelFormerWithCylinderPrimitivesHelper_AddCylinderAround_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithCylinderPrimitives__CAMAPI_ModelFormerTypes_TModelFormerDefinitionMethod_CAMAPI_ModelFormerTypes_TCylinderAxisType_System_Boolean_System_Boolean_System_Double_System_Double_System_Double_"></a> AddCylinderAround\(ComWrapper<ICamIpcModelFormerWithCylinderPrimitives\>, TModelFormerDefinitionMethod, TCylinderAxisType, bool, bool, double, double, double\)

Add a cylinder around the part, the job assignment or the selected geometry model (method: mfdmAroundPart,
mfdmAroundJobAssignment, mfdmAroundGeomModel) with the given axis, center, circumscription flag and stocks. The
cylinder is calculated once, with these values. Another method is an error.

```csharp
public static ComWrapper<ICamIpcCylinderPrimitiveModelItem> AddCylinderAround(this ComWrapper<ICamIpcModelFormerWithCylinderPrimitives> com, TModelFormerDefinitionMethod method, TCylinderAxisType axis, bool centerIsCenterOfBox, bool isCircumscribedAroundBox, double radStock, double hMinStock, double hMaxStock)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithCylinderPrimitives](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithCylinderPrimitives.md)\>

`method` [TModelFormerDefinitionMethod](CAMAPI.ModelFormerTypes.TModelFormerDefinitionMethod.md)

`axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

`centerIsCenterOfBox` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`isCircumscribedAroundBox` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`radStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`hMinStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`hMaxStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcCylinderPrimitiveModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithCylinderPrimitivesHelper_AddCylinderAroundGeomModel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithCylinderPrimitives__"></a> AddCylinderAroundGeomModel\(ComWrapper<ICamIpcModelFormerWithCylinderPrimitives\>\)

Add cylinder around geom model

```csharp
public static ComWrapper<ICamIpcCylinderPrimitiveModelItem> AddCylinderAroundGeomModel(this ComWrapper<ICamIpcModelFormerWithCylinderPrimitives> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithCylinderPrimitives](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithCylinderPrimitives.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcCylinderPrimitiveModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithCylinderPrimitivesHelper_AddCylinderAroundJobAssignment_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithCylinderPrimitives__"></a> AddCylinderAroundJobAssignment\(ComWrapper<ICamIpcModelFormerWithCylinderPrimitives\>\)

Add cylinder around job assignment

```csharp
public static ComWrapper<ICamIpcCylinderPrimitiveModelItem> AddCylinderAroundJobAssignment(this ComWrapper<ICamIpcModelFormerWithCylinderPrimitives> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithCylinderPrimitives](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithCylinderPrimitives.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcCylinderPrimitiveModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithCylinderPrimitivesHelper_AddCylinderAroundPart_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithCylinderPrimitives__"></a> AddCylinderAroundPart\(ComWrapper<ICamIpcModelFormerWithCylinderPrimitives\>\)

Add cylinder around part

```csharp
public static ComWrapper<ICamIpcCylinderPrimitiveModelItem> AddCylinderAroundPart(this ComWrapper<ICamIpcModelFormerWithCylinderPrimitives> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithCylinderPrimitives](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithCylinderPrimitives.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcCylinderPrimitiveModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithCylinderPrimitivesHelper_AddCylinderFromCenterPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithCylinderPrimitives__CAMAPI_ModelFormerTypes_TCylinderAxisType_STTypes_TST3DPoint_System_Double_System_Double_System_Double_"></a> AddCylinderFromCenterPoint\(ComWrapper<ICamIpcModelFormerWithCylinderPrimitives\>, TCylinderAxisType, TST3DPoint, double, double, double\)

Add cylinder from center point

```csharp
public static ComWrapper<ICamIpcCylinderPrimitiveModelItem> AddCylinderFromCenterPoint(this ComWrapper<ICamIpcModelFormerWithCylinderPrimitives> com, TCylinderAxisType axis, TST3DPoint center, double hMin, double hMax, double radius)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithCylinderPrimitives](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithCylinderPrimitives.md)\>

`axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

`center` [TST3DPoint](STTypes.TST3DPoint.md)

`hMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`hMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcCylinderPrimitiveModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithCylinderPrimitivesHelper_AddTubeAround_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithCylinderPrimitives__CAMAPI_ModelFormerTypes_TModelFormerDefinitionMethod_CAMAPI_ModelFormerTypes_TCylinderAxisType_System_Boolean_System_Boolean_System_Double_System_Double_System_Double_System_Double_"></a> AddTubeAround\(ComWrapper<ICamIpcModelFormerWithCylinderPrimitives\>, TModelFormerDefinitionMethod, TCylinderAxisType, bool, bool, double, double, double, double\)

Add a tube around the part, the job assignment or the selected geometry model, as AddCylinderAround, with the
stock of the hole holeRadStock.

```csharp
public static ComWrapper<ICamIpcCylinderPrimitiveModelItem> AddTubeAround(this ComWrapper<ICamIpcModelFormerWithCylinderPrimitives> com, TModelFormerDefinitionMethod method, TCylinderAxisType axis, bool centerIsCenterOfBox, bool isCircumscribedAroundBox, double radStock, double hMinStock, double hMaxStock, double holeRadStock)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithCylinderPrimitives](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithCylinderPrimitives.md)\>

`method` [TModelFormerDefinitionMethod](CAMAPI.ModelFormerTypes.TModelFormerDefinitionMethod.md)

`axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

`centerIsCenterOfBox` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`isCircumscribedAroundBox` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`radStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`hMinStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`hMaxStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`holeRadStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcCylinderPrimitiveModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithCylinderPrimitivesHelper_AddTubeAroundGeomModel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithCylinderPrimitives__"></a> AddTubeAroundGeomModel\(ComWrapper<ICamIpcModelFormerWithCylinderPrimitives\>\)

Add tube (cylinder with hole) around geom model

```csharp
public static ComWrapper<ICamIpcCylinderPrimitiveModelItem> AddTubeAroundGeomModel(this ComWrapper<ICamIpcModelFormerWithCylinderPrimitives> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithCylinderPrimitives](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithCylinderPrimitives.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcCylinderPrimitiveModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithCylinderPrimitivesHelper_AddTubeAroundJobAssignment_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithCylinderPrimitives__"></a> AddTubeAroundJobAssignment\(ComWrapper<ICamIpcModelFormerWithCylinderPrimitives\>\)

Add tube (cylinder with hole) around job assignment

```csharp
public static ComWrapper<ICamIpcCylinderPrimitiveModelItem> AddTubeAroundJobAssignment(this ComWrapper<ICamIpcModelFormerWithCylinderPrimitives> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithCylinderPrimitives](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithCylinderPrimitives.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcCylinderPrimitiveModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithCylinderPrimitivesHelper_AddTubeAroundPart_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithCylinderPrimitives__"></a> AddTubeAroundPart\(ComWrapper<ICamIpcModelFormerWithCylinderPrimitives\>\)

Add tube (cylinder with hole) around part

```csharp
public static ComWrapper<ICamIpcCylinderPrimitiveModelItem> AddTubeAroundPart(this ComWrapper<ICamIpcModelFormerWithCylinderPrimitives> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithCylinderPrimitives](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithCylinderPrimitives.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcCylinderPrimitiveModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithCylinderPrimitivesHelper_AddTubeFromCenterPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithCylinderPrimitives__CAMAPI_ModelFormerTypes_TCylinderAxisType_STTypes_TST3DPoint_System_Double_System_Double_System_Double_System_Double_"></a> AddTubeFromCenterPoint\(ComWrapper<ICamIpcModelFormerWithCylinderPrimitives\>, TCylinderAxisType, TST3DPoint, double, double, double, double\)

Add tube (cylinder with hole) from center point

```csharp
public static ComWrapper<ICamIpcCylinderPrimitiveModelItem> AddTubeFromCenterPoint(this ComWrapper<ICamIpcModelFormerWithCylinderPrimitives> com, TCylinderAxisType axis, TST3DPoint center, double hMin, double hMax, double radius, double holeRadius)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithCylinderPrimitives](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithCylinderPrimitives.md)\>

`axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

`center` [TST3DPoint](STTypes.TST3DPoint.md)

`hMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`hMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

`holeRadius` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCylinderPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcCylinderPrimitiveModelItem.md)\>

