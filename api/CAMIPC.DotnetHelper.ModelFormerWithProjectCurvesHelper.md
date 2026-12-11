# <a id="CAMIPC_DotnetHelper_ModelFormerWithProjectCurvesHelper"></a> Class ModelFormerWithProjectCurvesHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcModelFormerWithProjectCurves](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProjectCurves.md)

```csharp
public static class ModelFormerWithProjectCurvesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithProjectCurvesHelper](CAMIPC.DotnetHelper.ModelFormerWithProjectCurvesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ModelFormerWithProjectCurvesHelper_AddProjectCurvesSelected_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithProjectCurves__System_Double_System_Boolean_"></a> AddProjectCurvesSelected\(ComWrapper<ICamIpcModelFormerWithProjectCurves\>, double, bool\)

Add selected projected curves to the model former

```csharp
public static ComWrapper<ICamIpcListModelItem> AddProjectCurvesSelected(this ComWrapper<ICamIpcModelFormerWithProjectCurves> com, double stock, bool is5DCurve)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithProjectCurves](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithProjectCurves.md)\>

`stock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`is5DCurve` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcListModelItem](CAMIPC.ModelFormerTypes.ICamIpcListModelItem.md)\>

