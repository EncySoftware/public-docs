# <a id="CAMAPI_DotnetHelper_ModelFormerWithHolesHelper"></a> Class ModelFormerWithHolesHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelFormerWithHoles](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithHoles.md)

```csharp
public static class ModelFormerWithHolesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithHolesHelper](CAMAPI.DotnetHelper.ModelFormerWithHolesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelFormerWithHolesHelper_AddHoleFromFeature_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithHoles__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__"></a> AddHoleFromFeature\(ComWrapper<ICamApiModelFormerWithHoles\>, ComWrapper<ICamApiFeature\>\)

Adds hole(s) to the former from a recognized hole feature.
For a simple [ICamApiHoleFeature](CAMAPI.FeatureFinder.ICamApiHoleFeature.md), creates one hole item.
For an [ICamApiComplexHoleFeature](CAMAPI.FeatureFinder.ICamApiComplexHoleFeature.md), creates one item per step.
Preserves the base cylindrical/conical face from recognition.

```csharp
public static ComWrapper<ICamApiListModelItem> AddHoleFromFeature(this ComWrapper<ICamApiModelFormerWithHoles> modelFormerWithHolesCom, ComWrapper<ICamApiFeature> featureCom)
```

#### Parameters

`modelFormerWithHolesCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithHoles](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithHoles.md)\>

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeature](CAMAPI.FeatureFinder.ICamApiFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithHolesHelper_AddHolesBatch_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithHoles__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleSpecList__"></a> AddHolesBatch\(ComWrapper<ICamApiModelFormerWithHoles\>, ComWrapper<ICamApiHoleSpecList\>\)

Batch-creates holes from the supplied specification list. Returns the list of created model items.

```csharp
public static ComWrapper<ICamApiListModelItem> AddHolesBatch(this ComWrapper<ICamApiModelFormerWithHoles> modelFormerWithHolesCom, ComWrapper<ICamApiHoleSpecList> specsCom)
```

#### Parameters

`modelFormerWithHolesCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithHoles](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithHoles.md)\>

`specsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleSpecList](CAMAPI.ModelFormerTypes.ICamApiHoleSpecList.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithHolesHelper_AddHolesSelected_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithHoles__"></a> AddHolesSelected\(ComWrapper<ICamApiModelFormerWithHoles\>\)

```csharp
public static ComWrapper<ICamApiListModelItem> AddHolesSelected(this ComWrapper<ICamApiModelFormerWithHoles> modelFormerWithHolesCom)
```

#### Parameters

`modelFormerWithHolesCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithHoles](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithHoles.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithHolesHelper_AsWithHoles_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> AsWithHoles\(ComWrapper<ICamApiModelFormer\>\)

```csharp
public static ComWrapper<ICamApiModelFormerWithHoles> AsWithHoles(this ComWrapper<ICamApiModelFormer> mfCom)
```

#### Parameters

`mfCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithHoles](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithHoles.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithHolesHelper_CreateHoleSpecList_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithHoles__"></a> CreateHoleSpecList\(ComWrapper<ICamApiModelFormerWithHoles\>\)

Creates a new empty [ICamApiHoleSpecList](CAMAPI.ModelFormerTypes.ICamApiHoleSpecList.md). Configure (LCS, Top/Bottom) and fill via
pattern Add* methods, then pass to [AddHolesBatch(ComWrapper\<ICamApiModelFormerWithHoles\>, ComWrapper\<ICamApiHoleSpecList\>)](CAMAPI.DotnetHelper.ModelFormerWithHolesHelper.md#CAMAPI_DotnetHelper_ModelFormerWithHolesHelper_AddHolesBatch_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithHoles__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiHoleSpecList__).

```csharp
public static ComWrapper<ICamApiHoleSpecList> CreateHoleSpecList(this ComWrapper<ICamApiModelFormerWithHoles> modelFormerWithHolesCom)
```

#### Parameters

`modelFormerWithHolesCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithHoles](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithHoles.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleSpecList](CAMAPI.ModelFormerTypes.ICamApiHoleSpecList.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithHolesHelper_CreateNewHole_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithHoles__STTypes_TST3DMatrix_System_Double_"></a> CreateNewHole\(ComWrapper<ICamApiModelFormerWithHoles\>, TST3DMatrix, double\)

```csharp
public static ComWrapper<ICamApiHoleModelItem> CreateNewHole(this ComWrapper<ICamApiModelFormerWithHoles> modelFormerWithHolesCom, TST3DMatrix holeLCS, double diameter)
```

#### Parameters

`modelFormerWithHolesCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithHoles](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithHoles.md)\>

`holeLCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

`diameter` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHoleModelItem](CAMAPI.ModelFormerTypes.ICamApiHoleModelItem.md)\>

