# <a id="CAMAPI_DotnetHelper_ModelFormerWithPolygonalPrismHelper"></a> Class ModelFormerWithPolygonalPrismHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelFormerWithPolygonalPrism](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPolygonalPrism.md)

```csharp
public static class ModelFormerWithPolygonalPrismHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithPolygonalPrismHelper](CAMAPI.DotnetHelper.ModelFormerWithPolygonalPrismHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPolygonalPrismHelper_AddPolygonalPrism_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPolygonalPrism__CAMAPI_ModelFormerTypes_TCylinderAxisType_STTypes_TST3DPoint_System_Double_System_Double_System_Double_System_Int32_"></a> AddPolygonalPrism\(ComWrapper<ICamApiModelFormerWithPolygonalPrism\>, TCylinderAxisType, TST3DPoint, double, double, double, int\)

Add a polygonal prism workpiece primitive.

```csharp
public static ComWrapper<ICamApiPolygonalPrismModelItem> AddPolygonalPrism(this ComWrapper<ICamApiModelFormerWithPolygonalPrism> modelFormer, TCylinderAxisType axis, TST3DPoint center, double hMin, double hMax, double inscribedR, int sideFacetCount)
```

#### Parameters

`modelFormer` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPolygonalPrism](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPolygonalPrism.md)\>

`axis` [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

`center` [TST3DPoint](STTypes.TST3DPoint.md)

`hMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`hMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`inscribedR` [double](https://learn.microsoft.com/dotnet/api/system.double)

`sideFacetCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPolygonalPrismModelItem](CAMAPI.ModelFormerTypes.ICamApiPolygonalPrismModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPolygonalPrismHelper_AsWithPolygonalPrism_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> AsWithPolygonalPrism\(ComWrapper<ICamApiModelFormer\>\)

```csharp
public static ComWrapper<ICamApiModelFormerWithPolygonalPrism> AsWithPolygonalPrism(this ComWrapper<ICamApiModelFormer> mfCom)
```

#### Parameters

`mfCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPolygonalPrism](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPolygonalPrism.md)\>

