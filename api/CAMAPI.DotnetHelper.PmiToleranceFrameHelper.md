# <a id="CAMAPI_DotnetHelper_PmiToleranceFrameHelper"></a> Class PmiToleranceFrameHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiPmiToleranceFrame](CAMAPI.Pmi.ICamApiPmiToleranceFrame.md)

```csharp
public static class PmiToleranceFrameHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PmiToleranceFrameHelper](CAMAPI.DotnetHelper.PmiToleranceFrameHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_PmiToleranceFrameHelper_AsPmiToleranceFrame_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmi__"></a> AsPmiToleranceFrame\(ComWrapper<ICamApiPmi\>\)

Geometric tolerance frame (pkToleranceFrame); null wrapper when the annotation is of another kind or its source gives no values

```csharp
public static ComWrapper<ICamApiPmiToleranceFrame> AsPmiToleranceFrame(this ComWrapper<ICamApiPmi> pmiCom)
```

#### Parameters

`pmiCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmi](CAMAPI.Pmi.ICamApiPmi.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiToleranceFrame](CAMAPI.Pmi.ICamApiPmiToleranceFrame.md)\>

### <a id="CAMAPI_DotnetHelper_PmiToleranceFrameHelper_Characteristic_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiToleranceFrame__"></a> Characteristic\(ComWrapper<ICamApiPmiToleranceFrame\>\)

Geometric characteristic

```csharp
public static TCamApiPmiToleranceCharacteristic Characteristic(this ComWrapper<ICamApiPmiToleranceFrame> frameCom)
```

#### Parameters

`frameCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiToleranceFrame](CAMAPI.Pmi.ICamApiPmiToleranceFrame.md)\>

#### Returns

 [TCamApiPmiToleranceCharacteristic](CAMAPI.Pmi.TCamApiPmiToleranceCharacteristic.md)

### <a id="CAMAPI_DotnetHelper_PmiToleranceFrameHelper_IsDiameterZone_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiToleranceFrame__"></a> IsDiameterZone\(ComWrapper<ICamApiPmiToleranceFrame\>\)

Whether the tolerance zone is a cylinder

```csharp
public static bool IsDiameterZone(this ComWrapper<ICamApiPmiToleranceFrame> frameCom)
```

#### Parameters

`frameCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiToleranceFrame](CAMAPI.Pmi.ICamApiPmiToleranceFrame.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PmiToleranceFrameHelper_MaterialCondition_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiToleranceFrame__"></a> MaterialCondition\(ComWrapper<ICamApiPmiToleranceFrame\>\)

Material condition modifier

```csharp
public static TCamApiPmiMaterialCondition MaterialCondition(this ComWrapper<ICamApiPmiToleranceFrame> frameCom)
```

#### Parameters

`frameCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiToleranceFrame](CAMAPI.Pmi.ICamApiPmiToleranceFrame.md)\>

#### Returns

 [TCamApiPmiMaterialCondition](CAMAPI.Pmi.TCamApiPmiMaterialCondition.md)

### <a id="CAMAPI_DotnetHelper_PmiToleranceFrameHelper_PrimaryDatum_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiToleranceFrame__"></a> PrimaryDatum\(ComWrapper<ICamApiPmiToleranceFrame\>\)

Primary datum reference as written, empty when none

```csharp
public static string PrimaryDatum(this ComWrapper<ICamApiPmiToleranceFrame> frameCom)
```

#### Parameters

`frameCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiToleranceFrame](CAMAPI.Pmi.ICamApiPmiToleranceFrame.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PmiToleranceFrameHelper_SecondaryDatum_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiToleranceFrame__"></a> SecondaryDatum\(ComWrapper<ICamApiPmiToleranceFrame\>\)

Secondary datum reference as written, empty when none

```csharp
public static string SecondaryDatum(this ComWrapper<ICamApiPmiToleranceFrame> frameCom)
```

#### Parameters

`frameCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiToleranceFrame](CAMAPI.Pmi.ICamApiPmiToleranceFrame.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PmiToleranceFrameHelper_TertiaryDatum_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiToleranceFrame__"></a> TertiaryDatum\(ComWrapper<ICamApiPmiToleranceFrame\>\)

Tertiary datum reference as written, empty when none

```csharp
public static string TertiaryDatum(this ComWrapper<ICamApiPmiToleranceFrame> frameCom)
```

#### Parameters

`frameCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiToleranceFrame](CAMAPI.Pmi.ICamApiPmiToleranceFrame.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PmiToleranceFrameHelper_Tolerance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiToleranceFrame__"></a> Tolerance\(ComWrapper<ICamApiPmiToleranceFrame\>\)

Tolerance value as written in the frame, without the diameter sign

```csharp
public static string Tolerance(this ComWrapper<ICamApiPmiToleranceFrame> frameCom)
```

#### Parameters

`frameCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiToleranceFrame](CAMAPI.Pmi.ICamApiPmiToleranceFrame.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PmiToleranceFrameHelper_ToleranceValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiToleranceFrame__"></a> ToleranceValue\(ComWrapper<ICamApiPmiToleranceFrame\>\)

The tolerance as a number: the first number of Tolerance as written, in the units it was written in (not converted to project units); 0 when Tolerance has no number

```csharp
public static double ToleranceValue(this ComWrapper<ICamApiPmiToleranceFrame> frameCom)
```

#### Parameters

`frameCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiToleranceFrame](CAMAPI.Pmi.ICamApiPmiToleranceFrame.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PmiToleranceFrameHelper_ToleranceValueInProjectUnits_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiToleranceFrame__"></a> ToleranceValueInProjectUnits\(ComWrapper<ICamApiPmiToleranceFrame\>\)

ToleranceValue in project units: by the units of the drawing text, as ICamApiPmiValue.NominalInProjectUnits of a number written without a unit; 0 when Tolerance has no number

```csharp
public static double ToleranceValueInProjectUnits(this ComWrapper<ICamApiPmiToleranceFrame> frameCom)
```

#### Parameters

`frameCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiToleranceFrame](CAMAPI.Pmi.ICamApiPmiToleranceFrame.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

