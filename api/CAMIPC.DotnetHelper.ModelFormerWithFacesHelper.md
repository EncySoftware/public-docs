# <a id="CAMIPC_DotnetHelper_ModelFormerWithFacesHelper"></a> Class ModelFormerWithFacesHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcModelFormerWithFaces](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithFaces.md)

```csharp
public static class ModelFormerWithFacesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithFacesHelper](CAMIPC.DotnetHelper.ModelFormerWithFacesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ModelFormerWithFacesHelper_AddFacesSelected_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithFaces__"></a> AddFacesSelected\(ComWrapper<ICamIpcModelFormerWithFaces\>\)

Add selected faces to the model former

```csharp
public static ComWrapper<ICamIpcListModelItem> AddFacesSelected(this ComWrapper<ICamIpcModelFormerWithFaces> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithFaces](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithFaces.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcListModelItem](CAMIPC.ModelFormerTypes.ICamIpcListModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithFacesHelper_AsWithFaces_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormer__"></a> AsWithFaces\(ComWrapper<ICamIpcModelFormer\>\)

Cast a model former to its face-assignment interface.

```csharp
public static ComWrapper<ICamIpcModelFormerWithFaces> AsWithFaces(this ComWrapper<ICamIpcModelFormer> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithFaces](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithFaces.md)\>

