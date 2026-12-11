# <a id="CADAPI_DotnetHelper_ChamferFeatureHelper"></a> Class ChamferFeatureHelper

Namespace: [CADAPI.DotnetHelper](CADAPI.DotnetHelper.md)  
Assembly: CADAPI.DotnetHelper.dll  

Helper extensions for [ICadApiChamferFeature](CADAPI.Feature.ICadApiChamferFeature.md).

```csharp
public static class ChamferFeatureHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ChamferFeatureHelper](CADAPI.DotnetHelper.ChamferFeatureHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CADAPI_DotnetHelper_ChamferFeatureHelper_AsFeature_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiChamferFeature__"></a> AsFeature\(ComWrapper<ICadApiChamferFeature\>\)

QI-cast to [ICadApiFeature](CADAPI.Feature.ICadApiFeature.md).

```csharp
public static ComWrapper<ICadApiFeature> AsFeature(this ComWrapper<ICadApiChamferFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiChamferFeature](CADAPI.Feature.ICadApiChamferFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFeature](CADAPI.Feature.ICadApiFeature.md)\>

### <a id="CADAPI_DotnetHelper_ChamferFeatureHelper_Caption_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiChamferFeature__"></a> Caption\(ComWrapper<ICadApiChamferFeature\>\)

Human-readable caption.

```csharp
public static string Caption(this ComWrapper<ICadApiChamferFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiChamferFeature](CADAPI.Feature.ICadApiChamferFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_DotnetHelper_ChamferFeatureHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiChamferFeature__"></a> Id\(ComWrapper<ICadApiChamferFeature\>\)

Stable identifier in the feature tree.

```csharp
public static string Id(this ComWrapper<ICadApiChamferFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiChamferFeature](CADAPI.Feature.ICadApiChamferFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_DotnetHelper_ChamferFeatureHelper_SetSize_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiChamferFeature__System_Double_"></a> SetSize\(ComWrapper<ICadApiChamferFeature\>, double\)

Set the chamfer size in model length units.

```csharp
public static void SetSize(this ComWrapper<ICadApiChamferFeature> chamferCom, double size)
```

#### Parameters

`chamferCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiChamferFeature](CADAPI.Feature.ICadApiChamferFeature.md)\>

`size` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADAPI_DotnetHelper_ChamferFeatureHelper_Size_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiChamferFeature__"></a> Size\(ComWrapper<ICadApiChamferFeature\>\)

Chamfer size in model length units.

```csharp
public static double Size(this ComWrapper<ICadApiChamferFeature> chamferCom)
```

#### Parameters

`chamferCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiChamferFeature](CADAPI.Feature.ICadApiChamferFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADAPI_DotnetHelper_ChamferFeatureHelper_TypeId_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiChamferFeature__"></a> TypeId\(ComWrapper<ICadApiChamferFeature\>\)

GeCAD feature type identifier.

```csharp
public static string TypeId(this ComWrapper<ICadApiChamferFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiChamferFeature](CADAPI.Feature.ICadApiChamferFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

