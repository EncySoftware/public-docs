# <a id="CAMAPI_DotnetHelper_ModelFormerWithChamferFacesHelper"></a> Class ModelFormerWithChamferFacesHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelFormerWithChamferFaces](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithChamferFaces.md)

```csharp
public static class ModelFormerWithChamferFacesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithChamferFacesHelper](CAMAPI.DotnetHelper.ModelFormerWithChamferFacesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelFormerWithChamferFacesHelper_AddChamferFacesSelected_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithChamferFaces__"></a> AddChamferFacesSelected\(ComWrapper<ICamApiModelFormerWithChamferFaces\>\)

Add selected chamfer faces to the model former.

Returned items (TChamferFacesItem) extend TProjectCurvesItem, so each item
also exposes [ICamApiCurve5DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve5DModelItem.md) via QueryInterface — use
it to read/write Stock (the only property visible in the Chamfering item
dialog). AlternateDirection/AlternateFrontSide are present but UI-hidden
for chamfer faces and have no effect on toolpath; do not set them.

```csharp
public static ComWrapper<ICamApiListModelItem> AddChamferFacesSelected(this ComWrapper<ICamApiModelFormerWithChamferFaces> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithChamferFaces](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithChamferFaces.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithChamferFacesHelper_AsWithChamferFaces_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> AsWithChamferFaces\(ComWrapper<ICamApiModelFormer\>\)

```csharp
public static ComWrapper<ICamApiModelFormerWithChamferFaces> AsWithChamferFaces(this ComWrapper<ICamApiModelFormer> mfCom)
```

#### Parameters

`mfCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithChamferFaces](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithChamferFaces.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithChamferFacesHelper_RecognizeChamfers_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithChamferFaces__"></a> RecognizeChamfers\(ComWrapper<ICamApiModelFormerWithChamferFaces\>\)

Automatically detect chamfer candidates (sharp edges, CAD chamfers, fillets)
in the current scene geometry. Equivalent of the "Recognize" button in the
Chamfering UI. Requires a TSTConicalTool set on the operation; clears any
existing chamfer items before populating detected ones. Only meaningful for
the Chamfering (ChamferingMillOp) operation — on other operations the items
are ignored by toolpath calculation. Returns the list of newly added items.

```csharp
public static ComWrapper<ICamApiListModelItem> RecognizeChamfers(this ComWrapper<ICamApiModelFormerWithChamferFaces> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithChamferFaces](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithChamferFaces.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)\>

