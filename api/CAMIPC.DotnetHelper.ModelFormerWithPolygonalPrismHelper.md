# <a id="CAMIPC_DotnetHelper_ModelFormerWithPolygonalPrismHelper"></a> Class ModelFormerWithPolygonalPrismHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcModelFormerWithPolygonalPrism](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPolygonalPrism.md)

```csharp
public static class ModelFormerWithPolygonalPrismHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithPolygonalPrismHelper](CAMIPC.DotnetHelper.ModelFormerWithPolygonalPrismHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPolygonalPrismHelper_AddPolygonalPrism_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPolygonalPrism__CAMAPI_ModelFormerTypes_TCylinderAxisType_STTypes_TST3DPoint_System_Double_System_Double_System_Double_System_Int32_"></a> AddPolygonalPrism\(ComWrapper<ICamIpcModelFormerWithPolygonalPrism\>, TCylinderAxisType, TST3DPoint, double, double, double, int\)

Add a polygonal prism workpiece primitive.

```csharp
public static ComWrapper<ICamIpcPolygonalPrismModelItem> AddPolygonalPrism(this ComWrapper<ICamIpcModelFormerWithPolygonalPrism> com, TCylinderAxisType axis, TST3DPoint center, double hMin, double hMax, double inscribedR, int sideFacetCount)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPolygonalPrism](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPolygonalPrism.md)\>

`axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

`center` [TST3DPoint](STTypes.TST3DPoint.md)

`hMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`hMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`inscribedR` [double](https://learn.microsoft.com/dotnet/api/system.double)

`sideFacetCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPolygonalPrismModelItem](CAMIPC.ModelFormerTypes.ICamIpcPolygonalPrismModelItem.md)\>

