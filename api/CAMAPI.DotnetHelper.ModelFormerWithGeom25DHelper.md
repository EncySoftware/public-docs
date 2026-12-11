# <a id="CAMAPI_DotnetHelper_ModelFormerWithGeom25DHelper"></a> Class ModelFormerWithGeom25DHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelFormerWithGeom25D](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithGeom25D.md)

```csharp
public static class ModelFormerWithGeom25DHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithGeom25DHelper](CAMAPI.DotnetHelper.ModelFormerWithGeom25DHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelFormerWithGeom25DHelper_AddSelected25D_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithGeom25D__CAMAPI_ModelFormerTypes_TModelFormer25DAddMode_"></a> AddSelected25D\(ComWrapper<ICamApiModelFormerWithGeom25D\>, TModelFormer25DAddMode\)

Add selected 2.5D geometry to the model former with the specified add mode.

```csharp
public static ComWrapper<ICamApiListModelItem> AddSelected25D(this ComWrapper<ICamApiModelFormerWithGeom25D> com, TModelFormer25DAddMode addMode)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithGeom25D](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithGeom25D.md)\>

`addMode` [TModelFormer25DAddMode](CAMAPI.ModelFormerTypes.TModelFormer25DAddMode.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithGeom25DHelper_AsWithGeom25D_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> AsWithGeom25D\(ComWrapper<ICamApiModelFormer\>\)

```csharp
public static ComWrapper<ICamApiModelFormerWithGeom25D> AsWithGeom25D(this ComWrapper<ICamApiModelFormer> mfCom)
```

#### Parameters

`mfCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithGeom25D](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithGeom25D.md)\>

