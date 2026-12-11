# <a id="CADAPI_DotnetHelper_RevolveFeatureHelper"></a> Class RevolveFeatureHelper

Namespace: [CADAPI.DotnetHelper](CADAPI.DotnetHelper.md)  
Assembly: CADAPI.DotnetHelper.dll  

Helper extensions for [ICadApiRevolveFeature](CADAPI.Feature.ICadApiRevolveFeature.md).

```csharp
public static class RevolveFeatureHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[RevolveFeatureHelper](CADAPI.DotnetHelper.RevolveFeatureHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CADAPI_DotnetHelper_RevolveFeatureHelper_AsFeature_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiRevolveFeature__"></a> AsFeature\(ComWrapper<ICadApiRevolveFeature\>\)

QI-cast to [ICadApiFeature](CADAPI.Feature.ICadApiFeature.md).

```csharp
public static ComWrapper<ICadApiFeature> AsFeature(this ComWrapper<ICadApiRevolveFeature> revCom)
```

#### Parameters

`revCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiRevolveFeature](CADAPI.Feature.ICadApiRevolveFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFeature](CADAPI.Feature.ICadApiFeature.md)\>

### <a id="CADAPI_DotnetHelper_RevolveFeatureHelper_BodyId_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiRevolveFeature__"></a> BodyId\(ComWrapper<ICadApiRevolveFeature\>\)

id of the body targeted by the boolean operation; empty for <code>bo_New</code>.

```csharp
public static string BodyId(this ComWrapper<ICadApiRevolveFeature> revCom)
```

#### Parameters

`revCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiRevolveFeature](CADAPI.Feature.ICadApiRevolveFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_DotnetHelper_RevolveFeatureHelper_GetAngle_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiRevolveFeature__"></a> GetAngle\(ComWrapper<ICadApiRevolveFeature\>\)

Revolve angle in degrees (default 360 for a full revolution).

```csharp
public static double GetAngle(this ComWrapper<ICadApiRevolveFeature> revCom)
```

#### Parameters

`revCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiRevolveFeature](CADAPI.Feature.ICadApiRevolveFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADAPI_DotnetHelper_RevolveFeatureHelper_GetAxisDirection_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiRevolveFeature__"></a> GetAxisDirection\(ComWrapper<ICadApiRevolveFeature\>\)

Direction vector of the rotation axis (not necessarily normalised).

```csharp
public static (double X, double Y, double Z) GetAxisDirection(this ComWrapper<ICadApiRevolveFeature> revCom)
```

#### Parameters

`revCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiRevolveFeature](CADAPI.Feature.ICadApiRevolveFeature.md)\>

#### Returns

 \([double](https://learn.microsoft.com/dotnet/api/system.double) [X](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.double,system.double,system.double\-.x), [double](https://learn.microsoft.com/dotnet/api/system.double) [Y](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.double,system.double,system.double\-.y), [double](https://learn.microsoft.com/dotnet/api/system.double) [Z](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.double,system.double,system.double\-.z)\)

### <a id="CADAPI_DotnetHelper_RevolveFeatureHelper_GetAxisPoint_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiRevolveFeature__"></a> GetAxisPoint\(ComWrapper<ICadApiRevolveFeature\>\)

A point lying on the rotation axis, in model coordinates.

```csharp
public static (double X, double Y, double Z) GetAxisPoint(this ComWrapper<ICadApiRevolveFeature> revCom)
```

#### Parameters

`revCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiRevolveFeature](CADAPI.Feature.ICadApiRevolveFeature.md)\>

#### Returns

 \([double](https://learn.microsoft.com/dotnet/api/system.double) [X](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.double,system.double,system.double\-.x), [double](https://learn.microsoft.com/dotnet/api/system.double) [Y](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.double,system.double,system.double\-.y), [double](https://learn.microsoft.com/dotnet/api/system.double) [Z](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.double,system.double,system.double\-.z)\)

### <a id="CADAPI_DotnetHelper_RevolveFeatureHelper_Operation_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiRevolveFeature__"></a> Operation\(ComWrapper<ICadApiRevolveFeature\>\)

Boolean operation applied against existing bodies on <code>Save</code>.

```csharp
public static TCadApiBooleanOperation Operation(this ComWrapper<ICadApiRevolveFeature> revCom)
```

#### Parameters

`revCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiRevolveFeature](CADAPI.Feature.ICadApiRevolveFeature.md)\>

#### Returns

 [TCadApiBooleanOperation](CADAPI.Feature.TCadApiBooleanOperation.md)

### <a id="CADAPI_DotnetHelper_RevolveFeatureHelper_SetAngle_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiRevolveFeature__System_Double_"></a> SetAngle\(ComWrapper<ICadApiRevolveFeature\>, double\)

Set the revolve angle in degrees. Call <code>model.Save()</code> to materialise the body change.

```csharp
public static void SetAngle(this ComWrapper<ICadApiRevolveFeature> revCom, double angle)
```

#### Parameters

`revCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiRevolveFeature](CADAPI.Feature.ICadApiRevolveFeature.md)\>

`angle` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADAPI_DotnetHelper_RevolveFeatureHelper_SetAxisDirection_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiRevolveFeature__System_Double_System_Double_System_Double_"></a> SetAxisDirection\(ComWrapper<ICadApiRevolveFeature\>, double, double, double\)

Set the direction vector of the rotation axis. Throws if the vector
is zero. Call <code>model.Save()</code> to materialise the body change.

```csharp
public static void SetAxisDirection(this ComWrapper<ICadApiRevolveFeature> revCom, double x, double y, double z)
```

#### Parameters

`revCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiRevolveFeature](CADAPI.Feature.ICadApiRevolveFeature.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`z` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADAPI_DotnetHelper_RevolveFeatureHelper_SetAxisPoint_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiRevolveFeature__System_Double_System_Double_System_Double_"></a> SetAxisPoint\(ComWrapper<ICadApiRevolveFeature\>, double, double, double\)

Move the rotation axis so that it passes through the given point.
Call <code>model.Save()</code> to materialise the body change.

```csharp
public static void SetAxisPoint(this ComWrapper<ICadApiRevolveFeature> revCom, double x, double y, double z)
```

#### Parameters

`revCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiRevolveFeature](CADAPI.Feature.ICadApiRevolveFeature.md)\>

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`z` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADAPI_DotnetHelper_RevolveFeatureHelper_SetBodyId_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiRevolveFeature__System_String_"></a> SetBodyId\(ComWrapper<ICadApiRevolveFeature\>, string\)

Set the body targeted by the boolean operation.

```csharp
public static void SetBodyId(this ComWrapper<ICadApiRevolveFeature> revCom, string value)
```

#### Parameters

`revCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiRevolveFeature](CADAPI.Feature.ICadApiRevolveFeature.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_DotnetHelper_RevolveFeatureHelper_SetOperation_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiRevolveFeature__CADAPI_Feature_TCadApiBooleanOperation_"></a> SetOperation\(ComWrapper<ICadApiRevolveFeature\>, TCadApiBooleanOperation\)

Set the boolean operation. Call <code>model.Save()</code> to materialise the change.

```csharp
public static void SetOperation(this ComWrapper<ICadApiRevolveFeature> revCom, TCadApiBooleanOperation value)
```

#### Parameters

`revCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiRevolveFeature](CADAPI.Feature.ICadApiRevolveFeature.md)\>

`value` [TCadApiBooleanOperation](CADAPI.Feature.TCadApiBooleanOperation.md)

