# <a id="CADAPI_DotnetHelper_FilletFeatureHelper"></a> Class FilletFeatureHelper

Namespace: [CADAPI.DotnetHelper](CADAPI.DotnetHelper.md)  
Assembly: CADAPI.DotnetHelper.dll  

Helper extensions for [ICadApiFilletFeature](CADAPI.Feature.ICadApiFilletFeature.md).

```csharp
public static class FilletFeatureHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FilletFeatureHelper](CADAPI.DotnetHelper.FilletFeatureHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CADAPI_DotnetHelper_FilletFeatureHelper_AsFeature_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiFilletFeature__"></a> AsFeature\(ComWrapper<ICadApiFilletFeature\>\)

QI-cast to [ICadApiFeature](CADAPI.Feature.ICadApiFeature.md).

```csharp
public static ComWrapper<ICadApiFeature> AsFeature(this ComWrapper<ICadApiFilletFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFilletFeature](CADAPI.Feature.ICadApiFilletFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFeature](CADAPI.Feature.ICadApiFeature.md)\>

### <a id="CADAPI_DotnetHelper_FilletFeatureHelper_Caption_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiFilletFeature__"></a> Caption\(ComWrapper<ICadApiFilletFeature\>\)

Human-readable caption.

```csharp
public static string Caption(this ComWrapper<ICadApiFilletFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFilletFeature](CADAPI.Feature.ICadApiFilletFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_DotnetHelper_FilletFeatureHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiFilletFeature__"></a> Id\(ComWrapper<ICadApiFilletFeature\>\)

Stable identifier in the feature tree.

```csharp
public static string Id(this ComWrapper<ICadApiFilletFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFilletFeature](CADAPI.Feature.ICadApiFilletFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_DotnetHelper_FilletFeatureHelper_Radius_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiFilletFeature__"></a> Radius\(ComWrapper<ICadApiFilletFeature\>\)

Fillet radius in model length units.

```csharp
public static double Radius(this ComWrapper<ICadApiFilletFeature> filletCom)
```

#### Parameters

`filletCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFilletFeature](CADAPI.Feature.ICadApiFilletFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADAPI_DotnetHelper_FilletFeatureHelper_SetRadius_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiFilletFeature__System_Double_"></a> SetRadius\(ComWrapper<ICadApiFilletFeature\>, double\)

Set the fillet radius in model length units.

```csharp
public static void SetRadius(this ComWrapper<ICadApiFilletFeature> filletCom, double radius)
```

#### Parameters

`filletCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFilletFeature](CADAPI.Feature.ICadApiFilletFeature.md)\>

`radius` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADAPI_DotnetHelper_FilletFeatureHelper_TypeId_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiFilletFeature__"></a> TypeId\(ComWrapper<ICadApiFilletFeature\>\)

GeCAD feature type identifier.

```csharp
public static string TypeId(this ComWrapper<ICadApiFilletFeature> featureCom)
```

#### Parameters

`featureCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFilletFeature](CADAPI.Feature.ICadApiFilletFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

