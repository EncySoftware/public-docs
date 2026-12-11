# <a id="CAMAPI_DotnetHelper_ModelFormerWithBoxPrimitivesHelper"></a> Class ModelFormerWithBoxPrimitivesHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelFormerWithBoxPrimitives](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithBoxPrimitives.md)

```csharp
public static class ModelFormerWithBoxPrimitivesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithBoxPrimitivesHelper](CAMAPI.DotnetHelper.ModelFormerWithBoxPrimitivesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBoxPrimitivesHelper_AddBox_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithBoxPrimitives__"></a> AddBox\(ComWrapper<ICamApiModelFormerWithBoxPrimitives\>\)

```csharp
[Obsolete("Use AddBoxAroundGeomModel instead.")]
public static ComWrapper<ICamApiBoxPrimitiveModelItem> AddBox(this ComWrapper<ICamApiModelFormerWithBoxPrimitives> modelFormerWithBoxPrimitives)
```

#### Parameters

`modelFormerWithBoxPrimitives` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithBoxPrimitives](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithBoxPrimitives.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiBoxPrimitiveModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBoxPrimitivesHelper_AddBoxAround_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithBoxPrimitives__CAMAPI_ModelFormerTypes_TModelFormerDefinitionMethod_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_"></a> AddBoxAround\(ComWrapper<ICamApiModelFormerWithBoxPrimitives\>, TModelFormerDefinitionMethod, double, double, double, double, double, double\)

Add a box around the part, the job assignment or the selected geometry model (method: mfdmAroundPart,
mfdmAroundJobAssignment, mfdmAroundGeomModel) with the given stocks. The box is calculated once, with these
values. Another method is an error.

```csharp
public static ComWrapper<ICamApiBoxPrimitiveModelItem> AddBoxAround(this ComWrapper<ICamApiModelFormerWithBoxPrimitives> modelFormerWithBoxPrimitives, TModelFormerDefinitionMethod method, double xMinStock, double xMaxStock, double yMinStock, double yMaxStock, double zMinStock, double zMaxStock)
```

#### Parameters

`modelFormerWithBoxPrimitives` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithBoxPrimitives](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithBoxPrimitives.md)\>

`method` [TModelFormerDefinitionMethod](CAMAPI.ModelFormerTypes.TModelFormerDefinitionMethod.md)

`xMinStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`xMaxStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`yMinStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`yMaxStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`zMinStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`zMaxStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiBoxPrimitiveModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBoxPrimitivesHelper_AddBoxAroundGeomModel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithBoxPrimitives__"></a> AddBoxAroundGeomModel\(ComWrapper<ICamApiModelFormerWithBoxPrimitives\>\)

```csharp
public static ComWrapper<ICamApiBoxPrimitiveModelItem> AddBoxAroundGeomModel(this ComWrapper<ICamApiModelFormerWithBoxPrimitives> modelFormerWithBoxPrimitives)
```

#### Parameters

`modelFormerWithBoxPrimitives` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithBoxPrimitives](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithBoxPrimitives.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiBoxPrimitiveModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBoxPrimitivesHelper_AddBoxAroundJobAssignment_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithBoxPrimitives__"></a> AddBoxAroundJobAssignment\(ComWrapper<ICamApiModelFormerWithBoxPrimitives\>\)

```csharp
public static ComWrapper<ICamApiBoxPrimitiveModelItem> AddBoxAroundJobAssignment(this ComWrapper<ICamApiModelFormerWithBoxPrimitives> modelFormerWithBoxPrimitives)
```

#### Parameters

`modelFormerWithBoxPrimitives` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithBoxPrimitives](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithBoxPrimitives.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiBoxPrimitiveModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBoxPrimitivesHelper_AddBoxAroundPart_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithBoxPrimitives__"></a> AddBoxAroundPart\(ComWrapper<ICamApiModelFormerWithBoxPrimitives\>\)

```csharp
public static ComWrapper<ICamApiBoxPrimitiveModelItem> AddBoxAroundPart(this ComWrapper<ICamApiModelFormerWithBoxPrimitives> modelFormerWithBoxPrimitives)
```

#### Parameters

`modelFormerWithBoxPrimitives` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithBoxPrimitives](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithBoxPrimitives.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiBoxPrimitiveModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBoxPrimitivesHelper_AddBoxFromBottomSouthwestPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithBoxPrimitives__STTypes_TST3DPoint_System_Double_System_Double_System_Double_"></a> AddBoxFromBottomSouthwestPoint\(ComWrapper<ICamApiModelFormerWithBoxPrimitives\>, TST3DPoint, double, double, double\)

```csharp
public static ComWrapper<ICamApiBoxPrimitiveModelItem> AddBoxFromBottomSouthwestPoint(this ComWrapper<ICamApiModelFormerWithBoxPrimitives> modelFormerWithBoxPrimitives, TST3DPoint corner, double dX, double dY, double dZ)
```

#### Parameters

`modelFormerWithBoxPrimitives` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithBoxPrimitives](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithBoxPrimitives.md)\>

`corner` [TST3DPoint](STTypes.TST3DPoint.md)

`dX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dZ` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiBoxPrimitiveModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBoxPrimitivesHelper_AddBoxFromCenterPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithBoxPrimitives__STTypes_TST3DPoint_System_Double_System_Double_System_Double_"></a> AddBoxFromCenterPoint\(ComWrapper<ICamApiModelFormerWithBoxPrimitives\>, TST3DPoint, double, double, double\)

```csharp
public static ComWrapper<ICamApiBoxPrimitiveModelItem> AddBoxFromCenterPoint(this ComWrapper<ICamApiModelFormerWithBoxPrimitives> modelFormerWithBoxPrimitives, TST3DPoint centr, double dX, double dY, double dZ)
```

#### Parameters

`modelFormerWithBoxPrimitives` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithBoxPrimitives](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithBoxPrimitives.md)\>

`centr` [TST3DPoint](STTypes.TST3DPoint.md)

`dX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dZ` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiBoxPrimitiveModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBoxPrimitivesHelper_AddBoxFromTwoPoints_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithBoxPrimitives__STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> AddBoxFromTwoPoints\(ComWrapper<ICamApiModelFormerWithBoxPrimitives\>, TST3DPoint, TST3DPoint\)

```csharp
public static ComWrapper<ICamApiBoxPrimitiveModelItem> AddBoxFromTwoPoints(this ComWrapper<ICamApiModelFormerWithBoxPrimitives> modelFormerWithBoxPrimitives, TST3DPoint p1, TST3DPoint p2)
```

#### Parameters

`modelFormerWithBoxPrimitives` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithBoxPrimitives](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithBoxPrimitives.md)\>

`p1` [TST3DPoint](STTypes.TST3DPoint.md)

`p2` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBoxPrimitiveModelItem](CAMAPI.ModelFormerTypes.ICamApiBoxPrimitiveModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBoxPrimitivesHelper_AsWithBoxPrimitives_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> AsWithBoxPrimitives\(ComWrapper<ICamApiModelFormer\>\)

```csharp
public static ComWrapper<ICamApiModelFormerWithBoxPrimitives> AsWithBoxPrimitives(this ComWrapper<ICamApiModelFormer> mfCom)
```

#### Parameters

`mfCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithBoxPrimitives](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithBoxPrimitives.md)\>

