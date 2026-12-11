# <a id="CAMAPI_DotnetHelper_Curve5DModelItemHelper"></a> Class Curve5DModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCurve5DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve5DModelItem.md)

```csharp
public static class Curve5DModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Curve5DModelItemHelper](CAMAPI.DotnetHelper.Curve5DModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_Curve5DModelItemHelper_AlternateDirection_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem__"></a> AlternateDirection\(ComWrapper<ICamApiCurve5DModelItem\>\)

```csharp
public static bool AlternateDirection(this ComWrapper<ICamApiCurve5DModelItem> curve5DModelItemCom)
```

#### Parameters

`curve5DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve5DModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_Curve5DModelItemHelper_AlternateFrontSide_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem__"></a> AlternateFrontSide\(ComWrapper<ICamApiCurve5DModelItem\>\)

```csharp
public static bool AlternateFrontSide(this ComWrapper<ICamApiCurve5DModelItem> curve5DModelItemCom)
```

#### Parameters

`curve5DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve5DModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_Curve5DModelItemHelper_Curve_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem__"></a> Curve\(ComWrapper<ICamApiCurve5DModelItem\>\)

```csharp
public static ComWrapper<ICamApiCurve5D> Curve(this ComWrapper<ICamApiCurve5DModelItem> curve5DModelItemCom)
```

#### Parameters

`curve5DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve5DModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5D](CAMAPI.CurveTypes.ICamApiCurve5D.md)\>

### <a id="CAMAPI_DotnetHelper_Curve5DModelItemHelper_EndNormal_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem__"></a> EndNormal\(ComWrapper<ICamApiCurve5DModelItem\>\)

Normal at the end point of the curve

```csharp
public static TST3DPoint EndNormal(this ComWrapper<ICamApiCurve5DModelItem> curve5DModelItemCom)
```

#### Parameters

`curve5DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve5DModelItem.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_Curve5DModelItemHelper_EndPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem__"></a> EndPoint\(ComWrapper<ICamApiCurve5DModelItem\>\)

End point of the curve

```csharp
public static TST3DPoint EndPoint(this ComWrapper<ICamApiCurve5DModelItem> curve5DModelItemCom)
```

#### Parameters

`curve5DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve5DModelItem.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_Curve5DModelItemHelper_EndTangent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem__"></a> EndTangent\(ComWrapper<ICamApiCurve5DModelItem\>\)

Tangent at the end point of the curve

```csharp
public static TST3DPoint EndTangent(this ComWrapper<ICamApiCurve5DModelItem> curve5DModelItemCom)
```

#### Parameters

`curve5DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve5DModelItem.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_Curve5DModelItemHelper_FeedPoints_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem__"></a> FeedPoints\(ComWrapper<ICamApiCurve5DModelItem\>\)

Feed points on the curve. May be empty, if UseCustomVectors is false

```csharp
public static ComWrapper<ICamApiFeedPointList> FeedPoints(this ComWrapper<ICamApiCurve5DModelItem> curve5DModelItemCom)
```

#### Parameters

`curve5DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve5DModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeedPointList](CAMAPI.ModelFormerTypes.ICamApiFeedPointList.md)\>

### <a id="CAMAPI_DotnetHelper_Curve5DModelItemHelper_Height_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem__"></a> Height\(ComWrapper<ICamApiCurve5DModelItem\>\)

Tool length above the curve surface (auto-calculated from tool geometry when 0)

```csharp
public static double Height(this ComWrapper<ICamApiCurve5DModelItem> curve5DModelItemCom)
```

#### Parameters

`curve5DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve5DModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Curve5DModelItemHelper_InterpolationMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem__"></a> InterpolationMode\(ComWrapper<ICamApiCurve5DModelItem\>\)

Interpolation mode for model former with curve 5D

```csharp
public static TModelFormerInterpolationMode InterpolationMode(this ComWrapper<ICamApiCurve5DModelItem> curve5DModelItemCom)
```

#### Parameters

`curve5DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve5DModelItem.md)\>

#### Returns

 [TModelFormerInterpolationMode](CAMAPI.ModelFormerTypes.TModelFormerInterpolationMode.md)

### <a id="CAMAPI_DotnetHelper_Curve5DModelItemHelper_SetAlternateDirection_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem__System_Boolean_"></a> SetAlternateDirection\(ComWrapper<ICamApiCurve5DModelItem\>, bool\)

```csharp
public static void SetAlternateDirection(this ComWrapper<ICamApiCurve5DModelItem> curve5DModelItemCom, bool value)
```

#### Parameters

`curve5DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve5DModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_Curve5DModelItemHelper_SetAlternateFrontSide_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem__System_Boolean_"></a> SetAlternateFrontSide\(ComWrapper<ICamApiCurve5DModelItem\>, bool\)

```csharp
public static void SetAlternateFrontSide(this ComWrapper<ICamApiCurve5DModelItem> curve5DModelItemCom, bool value)
```

#### Parameters

`curve5DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve5DModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_Curve5DModelItemHelper_SetHeight_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem__System_Double_"></a> SetHeight\(ComWrapper<ICamApiCurve5DModelItem\>, double\)

Tool length above the curve surface (auto-calculated from tool geometry when 0)

```csharp
public static void SetHeight(this ComWrapper<ICamApiCurve5DModelItem> curve5DModelItemCom, double value)
```

#### Parameters

`curve5DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve5DModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Curve5DModelItemHelper_SetInterpolationMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem__CAMAPI_ModelFormerTypes_TModelFormerInterpolationMode_"></a> SetInterpolationMode\(ComWrapper<ICamApiCurve5DModelItem\>, TModelFormerInterpolationMode\)

Interpolation mode for model former with curve 5D

```csharp
public static void SetInterpolationMode(this ComWrapper<ICamApiCurve5DModelItem> curve5DModelItemCom, TModelFormerInterpolationMode value)
```

#### Parameters

`curve5DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve5DModelItem.md)\>

`value` [TModelFormerInterpolationMode](CAMAPI.ModelFormerTypes.TModelFormerInterpolationMode.md)

### <a id="CAMAPI_DotnetHelper_Curve5DModelItemHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem__System_Double_"></a> SetStock\(ComWrapper<ICamApiCurve5DModelItem\>, double\)

```csharp
public static void SetStock(this ComWrapper<ICamApiCurve5DModelItem> curve5DModelItemCom, double value)
```

#### Parameters

`curve5DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve5DModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Curve5DModelItemHelper_SetUseCustomVectors_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem__System_Boolean_"></a> SetUseCustomVectors\(ComWrapper<ICamApiCurve5DModelItem\>, bool\)

Use custom vectors. Setting this property to false will empty all feed points and reset curve start and end
tangents and normals to default values, calculated by curve geometry. Setting this property to true will not
change anything, but allows to set custom values for feed points and curve tangents and normals.

```csharp
public static void SetUseCustomVectors(this ComWrapper<ICamApiCurve5DModelItem> curve5DModelItemCom, bool value)
```

#### Parameters

`curve5DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve5DModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_Curve5DModelItemHelper_StartNormal_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem__"></a> StartNormal\(ComWrapper<ICamApiCurve5DModelItem\>\)

Normal at the start point of the curve

```csharp
public static TST3DPoint StartNormal(this ComWrapper<ICamApiCurve5DModelItem> curve5DModelItemCom)
```

#### Parameters

`curve5DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve5DModelItem.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_Curve5DModelItemHelper_StartPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem__"></a> StartPoint\(ComWrapper<ICamApiCurve5DModelItem\>\)

Start point of the curve

```csharp
public static TST3DPoint StartPoint(this ComWrapper<ICamApiCurve5DModelItem> curve5DModelItemCom)
```

#### Parameters

`curve5DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve5DModelItem.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_Curve5DModelItemHelper_StartTangent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem__"></a> StartTangent\(ComWrapper<ICamApiCurve5DModelItem\>\)

Tangent at the start point of the curve

```csharp
public static TST3DPoint StartTangent(this ComWrapper<ICamApiCurve5DModelItem> curve5DModelItemCom)
```

#### Parameters

`curve5DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve5DModelItem.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_Curve5DModelItemHelper_Stock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem__"></a> Stock\(ComWrapper<ICamApiCurve5DModelItem\>\)

```csharp
public static double Stock(this ComWrapper<ICamApiCurve5DModelItem> curve5DModelItemCom)
```

#### Parameters

`curve5DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve5DModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_Curve5DModelItemHelper_UseCustomVectors_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCurve5DModelItem__"></a> UseCustomVectors\(ComWrapper<ICamApiCurve5DModelItem\>\)

Use custom vectors. Setting this property to false will empty all feed points and reset curve start and end
tangents and normals to default values, calculated by curve geometry. Setting this property to true will not
change anything, but allows to set custom values for feed points and curve tangents and normals.

```csharp
public static bool UseCustomVectors(this ComWrapper<ICamApiCurve5DModelItem> curve5DModelItemCom)
```

#### Parameters

`curve5DModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve5DModelItem](CAMAPI.ModelFormerTypes.ICamApiCurve5DModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

