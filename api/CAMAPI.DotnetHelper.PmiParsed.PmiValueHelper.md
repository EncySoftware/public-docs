# <a id="CAMAPI_DotnetHelper_PmiParsed_PmiValueHelper"></a> Class PmiValueHelper

Namespace: [CAMAPI.DotnetHelper.PmiParsed](CAMAPI.DotnetHelper.PmiParsed.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiPmiValue](CAMAPI.Pmi.ICamApiPmiValue.md) (namespace of its own: the names of the methods are those of other helpers of [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md))

```csharp
public static class PmiValueHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PmiValueHelper](CAMAPI.DotnetHelper.PmiParsed.PmiValueHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiValueHelper_DecimalPlaces_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiValue__"></a> DecimalPlaces\(ComWrapper<ICamApiPmiValue\>\)

Decimal places of the nominal as written; -1 when it is written as a fraction (1/16)

```csharp
public static int DecimalPlaces(this ComWrapper<ICamApiPmiValue> valueCom)
```

#### Parameters

`valueCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiValue](CAMAPI.Pmi.ICamApiPmiValue.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiValueHelper_Fit_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiValue__"></a> Fit\(ComWrapper<ICamApiPmiValue\>\)

Tolerance class or fit as written, for example "H7", "g6" or "H7/g6"; empty when none

```csharp
public static string Fit(this ComWrapper<ICamApiPmiValue> valueCom)
```

#### Parameters

`valueCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiValue](CAMAPI.Pmi.ICamApiPmiValue.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiValueHelper_GetValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiDimension__"></a> GetValue\(ComWrapper<ICamApiPmiDimension\>\)

Value of the dimension with its tolerance, as written: the number the dimension shows, wherever the parsed callout (ICamApiPmiCallout) puts it - Ø, R, chamfer, bolt circle; nil when the source does not give it (then it is only in ICamApiPmi.Text)

```csharp
public static ComWrapper<ICamApiPmiValue> GetValue(this ComWrapper<ICamApiPmiDimension> dimensionCom)
```

#### Parameters

`dimensionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiDimension](CAMAPI.Pmi.ICamApiPmiDimension.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiValue](CAMAPI.Pmi.ICamApiPmiValue.md)\>

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiValueHelper_HasTolerance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiValue__"></a> HasTolerance\(ComWrapper<ICamApiPmiValue\>\)

Whether the deviations are written

```csharp
public static bool HasTolerance(this ComWrapper<ICamApiPmiValue> valueCom)
```

#### Parameters

`valueCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiValue](CAMAPI.Pmi.ICamApiPmiValue.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiValueHelper_IsReference_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiValue__"></a> IsReference\(ComWrapper<ICamApiPmiValue\>\)

Whether the value is a reference one: (82.9), 75*

```csharp
public static bool IsReference(this ComWrapper<ICamApiPmiValue> valueCom)
```

#### Parameters

`valueCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiValue](CAMAPI.Pmi.ICamApiPmiValue.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiValueHelper_Limit_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiValue__"></a> Limit\(ComWrapper<ICamApiPmiValue\>\)

Limit the value is written as

```csharp
public static TCamApiPmiValueLimit Limit(this ComWrapper<ICamApiPmiValue> valueCom)
```

#### Parameters

`valueCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiValue](CAMAPI.Pmi.ICamApiPmiValue.md)\>

#### Returns

 [TCamApiPmiValueLimit](CAMAPI.Pmi.TCamApiPmiValueLimit.md)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiValueHelper_LowerDeviation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiValue__"></a> LowerDeviation\(ComWrapper<ICamApiPmiValue\>\)

Lower deviation with its sign; 0 unless HasTolerance

```csharp
public static double LowerDeviation(this ComWrapper<ICamApiPmiValue> valueCom)
```

#### Parameters

`valueCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiValue](CAMAPI.Pmi.ICamApiPmiValue.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiValueHelper_LowerDeviationInProjectUnits_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiValue__"></a> LowerDeviationInProjectUnits\(ComWrapper<ICamApiPmiValue\>\)

Lower deviation in project units (see NominalInProjectUnits); 0 unless HasTolerance

```csharp
public static double LowerDeviationInProjectUnits(this ComWrapper<ICamApiPmiValue> valueCom)
```

#### Parameters

`valueCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiValue](CAMAPI.Pmi.ICamApiPmiValue.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiValueHelper_Nominal_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiValue__"></a> Nominal\(ComWrapper<ICamApiPmiValue\>\)

Nominal as written

```csharp
public static double Nominal(this ComWrapper<ICamApiPmiValue> valueCom)
```

#### Parameters

`valueCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiValue](CAMAPI.Pmi.ICamApiPmiValue.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiValueHelper_NominalInProjectUnits_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiValue__"></a> NominalInProjectUnits\(ComWrapper<ICamApiPmiValue\>\)

Nominal in project units: a number written with a unit - by it, without one - by the units of the drawing text (a drawing imported from a file in other units than the project - converted; a drawing made in SCAD - in project units); a number the drawing computed by its geometry is in project units already; an angle - in degrees, as written

```csharp
public static double NominalInProjectUnits(this ComWrapper<ICamApiPmiValue> valueCom)
```

#### Parameters

`valueCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiValue](CAMAPI.Pmi.ICamApiPmiValue.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiValueHelper_Units_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiValue__"></a> Units\(ComWrapper<ICamApiPmiValue\>\)

Unit written next to the value

```csharp
public static TCamApiPmiWrittenUnits Units(this ComWrapper<ICamApiPmiValue> valueCom)
```

#### Parameters

`valueCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiValue](CAMAPI.Pmi.ICamApiPmiValue.md)\>

#### Returns

 [TCamApiPmiWrittenUnits](CAMAPI.Pmi.TCamApiPmiWrittenUnits.md)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiValueHelper_UpperDeviation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiValue__"></a> UpperDeviation\(ComWrapper<ICamApiPmiValue\>\)

Upper deviation with its sign; 0 unless HasTolerance

```csharp
public static double UpperDeviation(this ComWrapper<ICamApiPmiValue> valueCom)
```

#### Parameters

`valueCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiValue](CAMAPI.Pmi.ICamApiPmiValue.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiValueHelper_UpperDeviationInProjectUnits_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiValue__"></a> UpperDeviationInProjectUnits\(ComWrapper<ICamApiPmiValue\>\)

Upper deviation in project units (see NominalInProjectUnits); 0 unless HasTolerance

```csharp
public static double UpperDeviationInProjectUnits(this ComWrapper<ICamApiPmiValue> valueCom)
```

#### Parameters

`valueCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiValue](CAMAPI.Pmi.ICamApiPmiValue.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

