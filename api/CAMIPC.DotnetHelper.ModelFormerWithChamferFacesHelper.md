# <a id="CAMIPC_DotnetHelper_ModelFormerWithChamferFacesHelper"></a> Class ModelFormerWithChamferFacesHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcModelFormerWithChamferFaces](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithChamferFaces.md)

```csharp
public static class ModelFormerWithChamferFacesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithChamferFacesHelper](CAMIPC.DotnetHelper.ModelFormerWithChamferFacesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ModelFormerWithChamferFacesHelper_AddChamferFacesSelected_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithChamferFaces__"></a> AddChamferFacesSelected\(ComWrapper<ICamIpcModelFormerWithChamferFaces\>\)

Add selected chamfer faces to the model former

```csharp
public static ComWrapper<ICamIpcListModelItem> AddChamferFacesSelected(this ComWrapper<ICamIpcModelFormerWithChamferFaces> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithChamferFaces](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithChamferFaces.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcListModelItem](CAMIPC.ModelFormerTypes.ICamIpcListModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithChamferFacesHelper_RecognizeChamfers_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithChamferFaces__"></a> RecognizeChamfers\(ComWrapper<ICamIpcModelFormerWithChamferFaces\>\)

Automatically detect chamfer candidates (sharp edges, CAD chamfers, fillets)
in the current scene geometry. Equivalent of the "Recognize" button in the
Chamfering UI. Requires a TSTConicalTool set on the operation; clears any
existing chamfer items before populating detected ones. Only meaningful for
the Chamfering (ChamferingMillOp) operation.

```csharp
public static ComWrapper<ICamIpcListModelItem> RecognizeChamfers(this ComWrapper<ICamIpcModelFormerWithChamferFaces> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithChamferFaces](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithChamferFaces.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcListModelItem](CAMIPC.ModelFormerTypes.ICamIpcListModelItem.md)\>

