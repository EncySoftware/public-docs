# <a id="CAMIPC_DotnetHelper_ModelFormerWithGeom25DHelper"></a> Class ModelFormerWithGeom25DHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcModelFormerWithGeom25D](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithGeom25D.md)

```csharp
public static class ModelFormerWithGeom25DHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithGeom25DHelper](CAMIPC.DotnetHelper.ModelFormerWithGeom25DHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ModelFormerWithGeom25DHelper_AddSelected25D_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithGeom25D__CAMAPI_ModelFormerTypes_TModelFormer25DAddMode_"></a> AddSelected25D\(ComWrapper<ICamIpcModelFormerWithGeom25D\>, TModelFormer25DAddMode\)

Add selected 2.5D geometry to the model former with the specified add mode.

```csharp
public static ComWrapper<ICamIpcListModelItem> AddSelected25D(this ComWrapper<ICamIpcModelFormerWithGeom25D> com, TModelFormer25DAddMode addMode)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithGeom25D](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithGeom25D.md)\>

`addMode` [TModelFormer25DAddMode](CAMAPI.ModelFormerTypes.TModelFormer25DAddMode.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcListModelItem](CAMIPC.ModelFormerTypes.ICamIpcListModelItem.md)\>

