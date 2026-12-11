# <a id="CAMIPC_DotnetHelper_ModelFormerWithBoxPrimitivesHelper"></a> Class ModelFormerWithBoxPrimitivesHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcModelFormerWithBoxPrimitives](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithBoxPrimitives.md)

```csharp
public static class ModelFormerWithBoxPrimitivesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithBoxPrimitivesHelper](CAMIPC.DotnetHelper.ModelFormerWithBoxPrimitivesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ModelFormerWithBoxPrimitivesHelper_AddBox_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithBoxPrimitives__"></a> AddBox\(ComWrapper<ICamIpcModelFormerWithBoxPrimitives\>\)

Add box

```csharp
[Obsolete("Use AddBoxAroundGeomModel instead.")]
public static ComWrapper<ICamIpcBoxPrimitiveModelItem> AddBox(this ComWrapper<ICamIpcModelFormerWithBoxPrimitives> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithBoxPrimitives](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithBoxPrimitives.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithBoxPrimitivesHelper_AddBoxAround_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithBoxPrimitives__CAMAPI_ModelFormerTypes_TModelFormerDefinitionMethod_System_Double_System_Double_System_Double_System_Double_System_Double_System_Double_"></a> AddBoxAround\(ComWrapper<ICamIpcModelFormerWithBoxPrimitives\>, TModelFormerDefinitionMethod, double, double, double, double, double, double\)

Add a box around the part, the job assignment or the selected geometry model (method: mfdmAroundPart,
mfdmAroundJobAssignment, mfdmAroundGeomModel) with the given stocks. The box is calculated once, with these
values. Another method is an error.

```csharp
public static ComWrapper<ICamIpcBoxPrimitiveModelItem> AddBoxAround(this ComWrapper<ICamIpcModelFormerWithBoxPrimitives> com, TModelFormerDefinitionMethod method, double xMinStock, double xMaxStock, double yMinStock, double yMaxStock, double zMinStock, double zMaxStock)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithBoxPrimitives](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithBoxPrimitives.md)\>

`method` [TModelFormerDefinitionMethod](CAMAPI.ModelFormerTypes.TModelFormerDefinitionMethod.md)

`xMinStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`xMaxStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`yMinStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`yMaxStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`zMinStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`zMaxStock` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithBoxPrimitivesHelper_AddBoxAroundGeomModel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithBoxPrimitives__"></a> AddBoxAroundGeomModel\(ComWrapper<ICamIpcModelFormerWithBoxPrimitives\>\)

Add box around geom model

```csharp
public static ComWrapper<ICamIpcBoxPrimitiveModelItem> AddBoxAroundGeomModel(this ComWrapper<ICamIpcModelFormerWithBoxPrimitives> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithBoxPrimitives](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithBoxPrimitives.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithBoxPrimitivesHelper_AddBoxAroundJobAssignment_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithBoxPrimitives__"></a> AddBoxAroundJobAssignment\(ComWrapper<ICamIpcModelFormerWithBoxPrimitives\>\)

Add box around job assignment

```csharp
public static ComWrapper<ICamIpcBoxPrimitiveModelItem> AddBoxAroundJobAssignment(this ComWrapper<ICamIpcModelFormerWithBoxPrimitives> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithBoxPrimitives](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithBoxPrimitives.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithBoxPrimitivesHelper_AddBoxAroundPart_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithBoxPrimitives__"></a> AddBoxAroundPart\(ComWrapper<ICamIpcModelFormerWithBoxPrimitives\>\)

Add box around part

```csharp
public static ComWrapper<ICamIpcBoxPrimitiveModelItem> AddBoxAroundPart(this ComWrapper<ICamIpcModelFormerWithBoxPrimitives> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithBoxPrimitives](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithBoxPrimitives.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithBoxPrimitivesHelper_AddBoxFromBottomSouthwestPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithBoxPrimitives__STTypes_TST3DPoint_System_Double_System_Double_System_Double_"></a> AddBoxFromBottomSouthwestPoint\(ComWrapper<ICamIpcModelFormerWithBoxPrimitives\>, TST3DPoint, double, double, double\)

Add box from bottom southwest point

```csharp
public static ComWrapper<ICamIpcBoxPrimitiveModelItem> AddBoxFromBottomSouthwestPoint(this ComWrapper<ICamIpcModelFormerWithBoxPrimitives> com, TST3DPoint corner, double dX, double dY, double dZ)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithBoxPrimitives](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithBoxPrimitives.md)\>

`corner` [TST3DPoint](STTypes.TST3DPoint.md)

`dX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dZ` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithBoxPrimitivesHelper_AddBoxFromCenterPoint_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithBoxPrimitives__STTypes_TST3DPoint_System_Double_System_Double_System_Double_"></a> AddBoxFromCenterPoint\(ComWrapper<ICamIpcModelFormerWithBoxPrimitives\>, TST3DPoint, double, double, double\)

Add box from center point

```csharp
public static ComWrapper<ICamIpcBoxPrimitiveModelItem> AddBoxFromCenterPoint(this ComWrapper<ICamIpcModelFormerWithBoxPrimitives> com, TST3DPoint centr, double dX, double dY, double dZ)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithBoxPrimitives](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithBoxPrimitives.md)\>

`centr` [TST3DPoint](STTypes.TST3DPoint.md)

`dX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`dZ` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithBoxPrimitivesHelper_AddBoxFromTwoPoints_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithBoxPrimitives__STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> AddBoxFromTwoPoints\(ComWrapper<ICamIpcModelFormerWithBoxPrimitives\>, TST3DPoint, TST3DPoint\)

Add box from two points

```csharp
public static ComWrapper<ICamIpcBoxPrimitiveModelItem> AddBoxFromTwoPoints(this ComWrapper<ICamIpcModelFormerWithBoxPrimitives> com, TST3DPoint p1, TST3DPoint p2)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithBoxPrimitives](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithBoxPrimitives.md)\>

`p1` [TST3DPoint](STTypes.TST3DPoint.md)

`p2` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBoxPrimitiveModelItem](CAMIPC.ModelFormerTypes.ICamIpcBoxPrimitiveModelItem.md)\>

