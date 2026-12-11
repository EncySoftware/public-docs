# <a id="CAMAPI_DotnetHelper_ModelFormerWithPocketHelper"></a> Class ModelFormerWithPocketHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelFormerWithPocket](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPocket.md)

```csharp
public static class ModelFormerWithPocketHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithPocketHelper](CAMAPI.DotnetHelper.ModelFormerWithPocketHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPocketHelper_AddPocketFromFeature_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPocket__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> AddPocketFromFeature\(ComWrapper<ICamApiModelFormerWithPocket\>, ComWrapper<ICamApiFeature\>\)

Adds pocket item(s) to the former from a recognized feature, without touching the
geometry selection. A pocket is recognized on each base face of the feature, the same
way [AddPocketSelected(ComWrapper\<ICamApiModelFormerWithPocket\>)](CAMAPI.DotnetHelper.ModelFormerWithPocketHelper.md#CAMAPI_DotnetHelper_ModelFormerWithPocketHelper_AddPocketSelected_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPocket__) recognizes one on a selected face.
The list is empty when the feature stands on no face, or yields no pocket.
Pockets and features are found by two independent recognizers, so a part may hold a
pocket on a face no feature stands on: feeding every feature of a part does not
necessarily reach every pocket of it. Select the part node and call
[AddPocketSelected(ComWrapper\<ICamApiModelFormerWithPocket\>)](CAMAPI.DotnetHelper.ModelFormerWithPocketHelper.md#CAMAPI_DotnetHelper_ModelFormerWithPocketHelper_AddPocketSelected_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPocket__) to take them all.

```csharp
public static ComWrapper<ICamApiListModelItem> AddPocketFromFeature(this ComWrapper<ICamApiModelFormerWithPocket> com, ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPocket](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPocket.md)\>

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPocketHelper_AddPocketSelected_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPocket__"></a> AddPocketSelected\(ComWrapper<ICamApiModelFormerWithPocket\>\)

Add selected pocket geometry to the model former. A pocket is recognized on every
selected face; a selected group node stands for every face nested under it, so
selecting the part node and calling this takes every pocket the part has.

```csharp
public static ComWrapper<ICamApiListModelItem> AddPocketSelected(this ComWrapper<ICamApiModelFormerWithPocket> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPocket](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPocket.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithPocketHelper_AsWithPocket_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> AsWithPocket\(ComWrapper<ICamApiModelFormer\>\)

```csharp
public static ComWrapper<ICamApiModelFormerWithPocket> AsWithPocket(this ComWrapper<ICamApiModelFormer> mfCom)
```

#### Parameters

`mfCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithPocket](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPocket.md)\>

