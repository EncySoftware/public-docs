# <a id="CAMIPC_DotnetHelper_ModelFormerWithPocketHelper"></a> Class ModelFormerWithPocketHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcModelFormerWithPocket](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPocket.md)

```csharp
public static class ModelFormerWithPocketHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithPocketHelper](CAMIPC.DotnetHelper.ModelFormerWithPocketHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPocketHelper_AddPocketFromFeature_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPocket__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__"></a> AddPocketFromFeature\(ComWrapper<ICamIpcModelFormerWithPocket\>, ComWrapper<ICamIpcFeature\>\)

Adds pocket item(s) to the former from a recognized feature, without touching the
geometry selection. A pocket is recognized on each base face of the feature, the same
way [AddPocketSelected(ComWrapper\<ICamIpcModelFormerWithPocket\>)](CAMIPC.DotnetHelper.ModelFormerWithPocketHelper.md#CAMIPC_DotnetHelper_ModelFormerWithPocketHelper_AddPocketSelected_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPocket__) recognizes one on a selected face.
The list is empty when the feature stands on no face, or yields no pocket.
Pockets and features are found by two independent recognizers, so a part may hold a
pocket on a face no feature stands on: feeding every feature of a part does not
necessarily reach every pocket of it. Select the part node and call
[AddPocketSelected(ComWrapper\<ICamIpcModelFormerWithPocket\>)](CAMIPC.DotnetHelper.ModelFormerWithPocketHelper.md#CAMIPC_DotnetHelper_ModelFormerWithPocketHelper_AddPocketSelected_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPocket__) to take them all.

```csharp
public static ComWrapper<ICamIpcListModelItem> AddPocketFromFeature(this ComWrapper<ICamIpcModelFormerWithPocket> com, ComWrapper<ICamIpcFeature> featureCom)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPocket](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPocket.md)\>

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcListModelItem](CAMIPC.ModelFormerTypes.ICamIpcListModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithPocketHelper_AddPocketSelected_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPocket__"></a> AddPocketSelected\(ComWrapper<ICamIpcModelFormerWithPocket\>\)

Add selected pocket geometry to the model former. A pocket is recognized on every
selected face; a selected group node stands for every face nested under it, so
selecting the part node and calling this takes every pocket the part has.

```csharp
public static ComWrapper<ICamIpcListModelItem> AddPocketSelected(this ComWrapper<ICamIpcModelFormerWithPocket> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithPocket](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithPocket.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcListModelItem](CAMIPC.ModelFormerTypes.ICamIpcListModelItem.md)\>

