# <a id="CADAPI_DotnetHelper_ExtrudeFeatureHelper"></a> Class ExtrudeFeatureHelper

Namespace: [CADAPI.DotnetHelper](CADAPI.DotnetHelper.md)  
Assembly: CADAPI.DotnetHelper.dll  

Helper extensions for [ICadApiExtrudeFeature](CADAPI.Feature.ICadApiExtrudeFeature.md).

```csharp
public static class ExtrudeFeatureHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtrudeFeatureHelper](CADAPI.DotnetHelper.ExtrudeFeatureHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CADAPI_DotnetHelper_ExtrudeFeatureHelper_AsFeature_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiExtrudeFeature__"></a> AsFeature\(ComWrapper<ICadApiExtrudeFeature\>\)

QI-cast to [ICadApiFeature](CADAPI.Feature.ICadApiFeature.md).

```csharp
public static ComWrapper<ICadApiFeature> AsFeature(this ComWrapper<ICadApiExtrudeFeature> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiExtrudeFeature](CADAPI.Feature.ICadApiExtrudeFeature.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiFeature](CADAPI.Feature.ICadApiFeature.md)\>

### <a id="CADAPI_DotnetHelper_ExtrudeFeatureHelper_BodyId_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiExtrudeFeature__"></a> BodyId\(ComWrapper<ICadApiExtrudeFeature\>\)

id of the body the boolean operation is applied against (see
[Operation(ComWrapper\<ICadApiExtrudeFeature\>)](CADAPI.DotnetHelper.ExtrudeFeatureHelper.md#CADAPI_DotnetHelper_ExtrudeFeatureHelper_Operation_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiExtrudeFeature__)). Empty string for <code>bo_New</code> (fresh body).
Model must be saved after a write before geometry updates.

```csharp
public static string BodyId(this ComWrapper<ICadApiExtrudeFeature> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiExtrudeFeature](CADAPI.Feature.ICadApiExtrudeFeature.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_DotnetHelper_ExtrudeFeatureHelper_Depth_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiExtrudeFeature__"></a> Depth\(ComWrapper<ICadApiExtrudeFeature\>\)

Signed height of the extrusion measured from the sketch plane
along the sketch normal. Positive = up, negative = down.
Model must be saved after a write before geometry updates.

```csharp
public static double Depth(this ComWrapper<ICadApiExtrudeFeature> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiExtrudeFeature](CADAPI.Feature.ICadApiExtrudeFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADAPI_DotnetHelper_ExtrudeFeatureHelper_Operation_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiExtrudeFeature__"></a> Operation\(ComWrapper<ICadApiExtrudeFeature\>\)

Boolean operation applied against existing bodies on <code>Save</code>.
Model must be saved after a write before geometry updates.

```csharp
public static TCadApiBooleanOperation Operation(this ComWrapper<ICadApiExtrudeFeature> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiExtrudeFeature](CADAPI.Feature.ICadApiExtrudeFeature.md)\>

#### Returns

 [TCadApiBooleanOperation](CADAPI.Feature.TCadApiBooleanOperation.md)

### <a id="CADAPI_DotnetHelper_ExtrudeFeatureHelper_SetBodyId_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiExtrudeFeature__System_String_"></a> SetBodyId\(ComWrapper<ICadApiExtrudeFeature\>, string\)

Set the target body for the boolean operation. Call <code>model.Save()</code> to materialise the change.

```csharp
public static void SetBodyId(this ComWrapper<ICadApiExtrudeFeature> extCom, string value)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiExtrudeFeature](CADAPI.Feature.ICadApiExtrudeFeature.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CADAPI_DotnetHelper_ExtrudeFeatureHelper_SetDepth_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiExtrudeFeature__System_Double_"></a> SetDepth\(ComWrapper<ICadApiExtrudeFeature\>, double\)

Set extrusion depth. Call <code>model.Save()</code> to materialise the body change.

```csharp
public static void SetDepth(this ComWrapper<ICadApiExtrudeFeature> extCom, double value)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiExtrudeFeature](CADAPI.Feature.ICadApiExtrudeFeature.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADAPI_DotnetHelper_ExtrudeFeatureHelper_SetOperation_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiExtrudeFeature__CADAPI_Feature_TCadApiBooleanOperation_"></a> SetOperation\(ComWrapper<ICadApiExtrudeFeature\>, TCadApiBooleanOperation\)

Set boolean operation. Call <code>model.Save()</code> to materialise the change.

```csharp
public static void SetOperation(this ComWrapper<ICadApiExtrudeFeature> extCom, TCadApiBooleanOperation value)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiExtrudeFeature](CADAPI.Feature.ICadApiExtrudeFeature.md)\>

`value` [TCadApiBooleanOperation](CADAPI.Feature.TCadApiBooleanOperation.md)

### <a id="CADAPI_DotnetHelper_ExtrudeFeatureHelper_SetThickness_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiExtrudeFeature__System_Double_"></a> SetThickness\(ComWrapper<ICadApiExtrudeFeature\>, double\)

Set shell thickness. Call <code>model.Save()</code> to materialise the change.

```csharp
public static void SetThickness(this ComWrapper<ICadApiExtrudeFeature> extCom, double value)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiExtrudeFeature](CADAPI.Feature.ICadApiExtrudeFeature.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADAPI_DotnetHelper_ExtrudeFeatureHelper_SetThicknessDirection_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiExtrudeFeature__System_Boolean_"></a> SetThicknessDirection\(ComWrapper<ICadApiExtrudeFeature\>, bool\)

Set shell offset direction. Call <code>model.Save()</code> to materialise the change.

```csharp
public static void SetThicknessDirection(this ComWrapper<ICadApiExtrudeFeature> extCom, bool value)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiExtrudeFeature](CADAPI.Feature.ICadApiExtrudeFeature.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CADAPI_DotnetHelper_ExtrudeFeatureHelper_SetUseThickness_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiExtrudeFeature__System_Boolean_"></a> SetUseThickness\(ComWrapper<ICadApiExtrudeFeature\>, bool\)

Enable/disable shell extrusion. Call <code>model.Save()</code> to materialise the change.

```csharp
public static void SetUseThickness(this ComWrapper<ICadApiExtrudeFeature> extCom, bool value)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiExtrudeFeature](CADAPI.Feature.ICadApiExtrudeFeature.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CADAPI_DotnetHelper_ExtrudeFeatureHelper_Thickness_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiExtrudeFeature__"></a> Thickness\(ComWrapper<ICadApiExtrudeFeature\>\)

Shell thickness in model length units (used when <code>UseThickness</code> is true).

```csharp
public static double Thickness(this ComWrapper<ICadApiExtrudeFeature> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiExtrudeFeature](CADAPI.Feature.ICadApiExtrudeFeature.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CADAPI_DotnetHelper_ExtrudeFeatureHelper_ThicknessDirection_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiExtrudeFeature__"></a> ThicknessDirection\(ComWrapper<ICadApiExtrudeFeature\>\)

Shell offset direction from the sketch face (used when <code>UseThickness</code> is true).

```csharp
public static bool ThicknessDirection(this ComWrapper<ICadApiExtrudeFeature> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiExtrudeFeature](CADAPI.Feature.ICadApiExtrudeFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CADAPI_DotnetHelper_ExtrudeFeatureHelper_UseThickness_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiExtrudeFeature__"></a> UseThickness\(ComWrapper<ICadApiExtrudeFeature\>\)

True when the extrusion is a shell of [Thickness(ComWrapper\<ICadApiExtrudeFeature\>)](CADAPI.DotnetHelper.ExtrudeFeatureHelper.md#CADAPI_DotnetHelper_ExtrudeFeatureHelper_Thickness_CAMAPI_DotnetHelper_ComWrapper_CADAPI_Feature_ICadApiExtrudeFeature__) rather than a solid.

```csharp
public static bool UseThickness(this ComWrapper<ICadApiExtrudeFeature> extCom)
```

#### Parameters

`extCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiExtrudeFeature](CADAPI.Feature.ICadApiExtrudeFeature.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

