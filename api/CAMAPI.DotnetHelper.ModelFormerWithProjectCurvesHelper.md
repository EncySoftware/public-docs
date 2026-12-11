# <a id="CAMAPI_DotnetHelper_ModelFormerWithProjectCurvesHelper"></a> Class ModelFormerWithProjectCurvesHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelFormerWithProjectCurves](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProjectCurves.md)

```csharp
public static class ModelFormerWithProjectCurvesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithProjectCurvesHelper](CAMAPI.DotnetHelper.ModelFormerWithProjectCurvesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelFormerWithProjectCurvesHelper_AddProjectCurvesSelected_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithProjectCurves__System_Double_System_Boolean_"></a> AddProjectCurvesSelected\(ComWrapper<ICamApiModelFormerWithProjectCurves\>, double, bool\)

Add selected projected curves to the model former

```csharp
public static ComWrapper<ICamApiListModelItem> AddProjectCurvesSelected(this ComWrapper<ICamApiModelFormerWithProjectCurves> com, double stock, bool is5DCurve)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithProjectCurves](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithProjectCurves.md)\>

`stock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`is5DCurve` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)\>

