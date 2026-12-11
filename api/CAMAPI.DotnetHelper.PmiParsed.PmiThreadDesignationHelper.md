# <a id="CAMAPI_DotnetHelper_PmiParsed_PmiThreadDesignationHelper"></a> Class PmiThreadDesignationHelper

Namespace: [CAMAPI.DotnetHelper.PmiParsed](CAMAPI.DotnetHelper.PmiParsed.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiPmiThreadDesignation](CAMAPI.Pmi.ICamApiPmiThreadDesignation.md) (namespace of its own: the names of the methods are those of other helpers of [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md))

```csharp
public static class PmiThreadDesignationHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PmiThreadDesignationHelper](CAMAPI.DotnetHelper.PmiParsed.PmiThreadDesignationHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiThreadDesignationHelper_AsPmiThreadDesignation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmi__"></a> AsPmiThreadDesignation\(ComWrapper<ICamApiPmi\>\)

Thread designation the annotation names, parsed; null wrapper when none or the source does not parse it

```csharp
public static ComWrapper<ICamApiPmiThreadDesignation> AsPmiThreadDesignation(this ComWrapper<ICamApiPmi> pmiCom)
```

#### Parameters

`pmiCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmi](CAMAPI.Pmi.ICamApiPmi.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiThreadDesignation](CAMAPI.Pmi.ICamApiPmiThreadDesignation.md)\>

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiThreadDesignationHelper_AsPmiThreadDesignation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiCallout__"></a> AsPmiThreadDesignation\(ComWrapper<ICamApiPmiCallout\>\)

Thread the callout names (the callout of a feature, ICamApi25DFeature.Callout, too); null wrapper when none

```csharp
public static ComWrapper<ICamApiPmiThreadDesignation> AsPmiThreadDesignation(this ComWrapper<ICamApiPmiCallout> calloutCom)
```

#### Parameters

`calloutCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiCallout](CAMAPI.Pmi.ICamApiPmiCallout.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiThreadDesignation](CAMAPI.Pmi.ICamApiPmiThreadDesignation.md)\>

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiThreadDesignationHelper_Designation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiThreadDesignation__"></a> Designation\(ComWrapper<ICamApiPmiThreadDesignation\>\)

Designation as written, for example "M8x1.25-6H"; empty when a thread is named without one ("tapped")

```csharp
public static string Designation(this ComWrapper<ICamApiPmiThreadDesignation> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiThreadDesignation](CAMAPI.Pmi.ICamApiPmiThreadDesignation.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiThreadDesignationHelper_GetLength_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiThreadDesignation__"></a> GetLength\(ComWrapper<ICamApiPmiThreadDesignation\>\)

Length of the thread as written; nil when not written

```csharp
public static ComWrapper<ICamApiPmiValue> GetLength(this ComWrapper<ICamApiPmiThreadDesignation> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiThreadDesignation](CAMAPI.Pmi.ICamApiPmiThreadDesignation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiValue](CAMAPI.Pmi.ICamApiPmiValue.md)\>

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiThreadDesignationHelper_IsLeftHand_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiThreadDesignation__"></a> IsLeftHand\(ComWrapper<ICamApiPmiThreadDesignation\>\)

Whether the thread is left-hand

```csharp
public static bool IsLeftHand(this ComWrapper<ICamApiPmiThreadDesignation> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiThreadDesignation](CAMAPI.Pmi.ICamApiPmiThreadDesignation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiThreadDesignationHelper_IsPitchWritten_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiThreadDesignation__"></a> IsPitchWritten\(ComWrapper<ICamApiPmiThreadDesignation\>\)

Whether the pitch is written (a fine metric thread, M8x1); otherwise it is the coarse one of the standard

```csharp
public static bool IsPitchWritten(this ComWrapper<ICamApiPmiThreadDesignation> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiThreadDesignation](CAMAPI.Pmi.ICamApiPmiThreadDesignation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiThreadDesignationHelper_IsThrough_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiThreadDesignation__"></a> IsThrough\(ComWrapper<ICamApiPmiThreadDesignation\>\)

Whether the thread goes through

```csharp
public static bool IsThrough(this ComWrapper<ICamApiPmiThreadDesignation> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiThreadDesignation](CAMAPI.Pmi.ICamApiPmiThreadDesignation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiThreadDesignationHelper_MajorDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiThreadDesignation__"></a> MajorDiameter\(ComWrapper<ICamApiPmiThreadDesignation\>\)

Major diameter by the designation, in project units; 0 when not known

```csharp
public static double MajorDiameter(this ComWrapper<ICamApiPmiThreadDesignation> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiThreadDesignation](CAMAPI.Pmi.ICamApiPmiThreadDesignation.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiThreadDesignationHelper_Pitch_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiThreadDesignation__"></a> Pitch\(ComWrapper<ICamApiPmiThreadDesignation\>\)

Pitch by the designation, in project units; 0 when not known

```csharp
public static double Pitch(this ComWrapper<ICamApiPmiThreadDesignation> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiThreadDesignation](CAMAPI.Pmi.ICamApiPmiThreadDesignation.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiThreadDesignationHelper_Series_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiThreadDesignation__"></a> Series\(ComWrapper<ICamApiPmiThreadDesignation\>\)

Series: M, UNC, UNF, NPT, G, Rc, Tr...; empty when not known

```csharp
public static string Series(this ComWrapper<ICamApiPmiThreadDesignation> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiThreadDesignation](CAMAPI.Pmi.ICamApiPmiThreadDesignation.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiThreadDesignationHelper_Standard_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiThreadDesignation__"></a> Standard\(ComWrapper<ICamApiPmiThreadDesignation\>\)

Standard of the designation

```csharp
public static TCamApiPmiThreadStandard Standard(this ComWrapper<ICamApiPmiThreadDesignation> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiThreadDesignation](CAMAPI.Pmi.ICamApiPmiThreadDesignation.md)\>

#### Returns

 [TCamApiPmiThreadStandard](CAMAPI.Pmi.TCamApiPmiThreadStandard.md)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiThreadDesignationHelper_ThreadsPerInch_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiThreadDesignation__"></a> ThreadsPerInch\(ComWrapper<ICamApiPmiThreadDesignation\>\)

Threads per inch of an inch thread; 0 when not known

```csharp
public static double ThreadsPerInch(this ComWrapper<ICamApiPmiThreadDesignation> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiThreadDesignation](CAMAPI.Pmi.ICamApiPmiThreadDesignation.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiThreadDesignationHelper_ToleranceClass_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiThreadDesignation__"></a> ToleranceClass\(ComWrapper<ICamApiPmiThreadDesignation\>\)

Tolerance class as written: 6H, 6g, 2B; empty when not written

```csharp
public static string ToleranceClass(this ComWrapper<ICamApiPmiThreadDesignation> threadCom)
```

#### Parameters

`threadCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiThreadDesignation](CAMAPI.Pmi.ICamApiPmiThreadDesignation.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

