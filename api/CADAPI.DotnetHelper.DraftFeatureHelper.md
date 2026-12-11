# <a id="CADAPI_DotnetHelper_DraftFeatureHelper"></a> Class DraftFeatureHelper

Namespace: [CADAPI.DotnetHelper](CADAPI.DotnetHelper.md)  
Assembly: CADAPI.DotnetHelper.dll  

Helper extensions for [ICadApiDraftFeature](CADAPI.Feature.ICadApiDraftFeature.md).

```csharp
public static class DraftFeatureHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DraftFeatureHelper](CADAPI.DotnetHelper.DraftFeatureHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CADAPI_DotnetHelper_DraftFeatureHelper_Angle_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiDraftFeature__"></a> Angle\(ComWrapper<ICadApiDraftFeature\>\)

Draft angle in degrees.

```csharp
public static double Angle(this ComWrapper<ICadApiDraftFeature> draftCom)
```

#### Parameters

`draftCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiDraftFeature](CADAPI.Feature.ICadApiDraftFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADAPI_DotnetHelper_DraftFeatureHelper_AsFeature_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiDraftFeature__"></a> AsFeature\(ComWrapper<ICadApiDraftFeature\>\)

QI-cast to [ICadApiFeature](CADAPI.Feature.ICadApiFeature.md).

```csharp
public static ComWrapper<ICadApiFeature> AsFeature(this ComWrapper<ICadApiDraftFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiDraftFeature](CADAPI.Feature.ICadApiDraftFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFeature](CADAPI.Feature.ICadApiFeature.md)\>

### <a id="CADAPI_DotnetHelper_DraftFeatureHelper_Caption_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiDraftFeature__"></a> Caption\(ComWrapper<ICadApiDraftFeature\>\)

Human-readable caption.

```csharp
public static string Caption(this ComWrapper<ICadApiDraftFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiDraftFeature](CADAPI.Feature.ICadApiDraftFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_DotnetHelper_DraftFeatureHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiDraftFeature__"></a> Id\(ComWrapper<ICadApiDraftFeature\>\)

Stable identifier in the feature tree.

```csharp
public static string Id(this ComWrapper<ICadApiDraftFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiDraftFeature](CADAPI.Feature.ICadApiDraftFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_DotnetHelper_DraftFeatureHelper_SetAngle_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiDraftFeature__System_Double_"></a> SetAngle\(ComWrapper<ICadApiDraftFeature\>, double\)

Set the draft angle in degrees.

```csharp
public static void SetAngle(this ComWrapper<ICadApiDraftFeature> draftCom, double angle)
```

#### Parameters

`draftCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiDraftFeature](CADAPI.Feature.ICadApiDraftFeature.md)\>

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADAPI_DotnetHelper_DraftFeatureHelper_TypeId_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiDraftFeature__"></a> TypeId\(ComWrapper<ICadApiDraftFeature\>\)

GeCAD feature type identifier.

```csharp
public static string TypeId(this ComWrapper<ICadApiDraftFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiDraftFeature](CADAPI.Feature.ICadApiDraftFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

