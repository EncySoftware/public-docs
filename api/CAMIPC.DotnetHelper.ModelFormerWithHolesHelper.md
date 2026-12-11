# <a id="CAMIPC_DotnetHelper_ModelFormerWithHolesHelper"></a> Class ModelFormerWithHolesHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcModelFormerWithHoles](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithHoles.md)

```csharp
public static class ModelFormerWithHolesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithHolesHelper](CAMIPC.DotnetHelper.ModelFormerWithHolesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ModelFormerWithHolesHelper_AddHoleFromFeature_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithHoles__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_FeatureFinder_ICamIpcFeature__"></a> AddHoleFromFeature\(ComWrapper<ICamIpcModelFormerWithHoles\>, ComWrapper<ICamIpcFeature\>\)

Adds hole(s) to the former from a recognized hole feature.
For a simple [ICamIpcHoleFeature](CAMIPC.FeatureFinder.ICamIpcHoleFeature.md), creates one hole item.
For an [ICamIpcComplexHoleFeature](CAMIPC.FeatureFinder.ICamIpcComplexHoleFeature.md), creates one item per step.
Preserves the base cylindrical/conical face from recognition.

```csharp
public static ComWrapper<ICamIpcListModelItem> AddHoleFromFeature(this ComWrapper<ICamIpcModelFormerWithHoles> com, ComWrapper<ICamIpcFeature> featureCom)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithHoles](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithHoles.md)\>

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeature](CAMIPC.FeatureFinder.ICamIpcFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcListModelItem](CAMIPC.ModelFormerTypes.ICamIpcListModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithHolesHelper_AddHolesSelected_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithHoles__"></a> AddHolesSelected\(ComWrapper<ICamIpcModelFormerWithHoles\>\)

Add selected holes to the model former

```csharp
public static ComWrapper<ICamIpcListModelItem> AddHolesSelected(this ComWrapper<ICamIpcModelFormerWithHoles> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithHoles](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithHoles.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcListModelItem](CAMIPC.ModelFormerTypes.ICamIpcListModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithHolesHelper_CreateNewHole_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithHoles__STTypes_TST3DMatrix_System_Double_"></a> CreateNewHole\(ComWrapper<ICamIpcModelFormerWithHoles\>, TST3DMatrix, double\)

Create a new hole with the given coordinate system and diameter

```csharp
public static ComWrapper<ICamIpcHoleModelItem> CreateNewHole(this ComWrapper<ICamIpcModelFormerWithHoles> com, TST3DMatrix holeLCS, double diameter)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithHoles](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithHoles.md)\>

`holeLCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

`diameter` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHoleModelItem](CAMIPC.ModelFormerTypes.ICamIpcHoleModelItem.md)\>

