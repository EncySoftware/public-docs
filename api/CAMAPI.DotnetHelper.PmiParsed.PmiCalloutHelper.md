# <a id="CAMAPI_DotnetHelper_PmiParsed_PmiCalloutHelper"></a> Class PmiCalloutHelper

Namespace: [CAMAPI.DotnetHelper.PmiParsed](CAMAPI.DotnetHelper.PmiParsed.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiPmiCallout](CAMAPI.Pmi.ICamApiPmiCallout.md) (namespace of its own: the names of the methods are those of other helpers of [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md))

```csharp
public static class PmiCalloutHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PmiCalloutHelper](CAMAPI.DotnetHelper.PmiParsed.PmiCalloutHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiCalloutHelper_AsPmiCallout_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmi__"></a> AsPmiCallout\(ComWrapper<ICamApiPmi\>\)

Parsed callout of a dimension, a leader or a note; null wrapper when the source gives none

```csharp
public static ComWrapper<ICamApiPmiCallout> AsPmiCallout(this ComWrapper<ICamApiPmi> pmiCom)
```

#### Parameters

`pmiCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmi](CAMAPI.Pmi.ICamApiPmi.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiCallout](CAMAPI.Pmi.ICamApiPmiCallout.md)\>

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiCalloutHelper_CalloutKind_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiCallout__"></a> CalloutKind\(ComWrapper<ICamApiPmiCallout\>\)

Feature the callout names

```csharp
public static TCamApiPmiCalloutKind CalloutKind(this ComWrapper<ICamApiPmiCallout> calloutCom)
```

#### Parameters

`calloutCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiCallout](CAMAPI.Pmi.ICamApiPmiCallout.md)\>

#### Returns

 [TCamApiPmiCalloutKind](CAMAPI.Pmi.TCamApiPmiCalloutKind.md)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiCalloutHelper_CenterHoleForm_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiCallout__"></a> CenterHoleForm\(ComWrapper<ICamApiPmiCallout\>\)

Form of a centre hole (GOST 14034: A, B, R, T); empty when the callout names no centre hole

```csharp
public static string CenterHoleForm(this ComWrapper<ICamApiPmiCallout> calloutCom)
```

#### Parameters

`calloutCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiCallout](CAMAPI.Pmi.ICamApiPmiCallout.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiCalloutHelper_GetScrewThread_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiCallout__"></a> GetScrewThread\(ComWrapper<ICamApiPmiCallout\>\)

Screw the hole is for ("countersunk for M3 screw"); nil when none

```csharp
public static ComWrapper<ICamApiPmiThreadDesignation> GetScrewThread(this ComWrapper<ICamApiPmiCallout> calloutCom)
```

#### Parameters

`calloutCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiCallout](CAMAPI.Pmi.ICamApiPmiCallout.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiThreadDesignation](CAMAPI.Pmi.ICamApiPmiThreadDesignation.md)\>

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiCalloutHelper_GetValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiCallout__CAMAPI_Pmi_TCamApiPmiCalloutValue_"></a> GetValue\(ComWrapper<ICamApiPmiCallout\>, TCamApiPmiCalloutValue\)

Value Which as written; nil when it is not written or the source does not know Which

```csharp
public static ComWrapper<ICamApiPmiValue> GetValue(this ComWrapper<ICamApiPmiCallout> calloutCom, TCamApiPmiCalloutValue which)
```

#### Parameters

`calloutCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiCallout](CAMAPI.Pmi.ICamApiPmiCallout.md)\>

`which` [TCamApiPmiCalloutValue](CAMAPI.Pmi.TCamApiPmiCalloutValue.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiValue](CAMAPI.Pmi.ICamApiPmiValue.md)\>

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiCalloutHelper_HasCounterbore_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiCallout__"></a> HasCounterbore\(ComWrapper<ICamApiPmiCallout\>\)

Counterbore

```csharp
public static bool HasCounterbore(this ComWrapper<ICamApiPmiCallout> calloutCom)
```

#### Parameters

`calloutCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiCallout](CAMAPI.Pmi.ICamApiPmiCallout.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiCalloutHelper_HasCountersink_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiCallout__"></a> HasCountersink\(ComWrapper<ICamApiPmiCallout\>\)

Countersink

```csharp
public static bool HasCountersink(this ComWrapper<ICamApiPmiCallout> calloutCom)
```

#### Parameters

`calloutCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiCallout](CAMAPI.Pmi.ICamApiPmiCallout.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiCalloutHelper_IsBlind_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiCallout__"></a> IsBlind\(ComWrapper<ICamApiPmiCallout\>\)

Blind

```csharp
public static bool IsBlind(this ComWrapper<ICamApiPmiCallout> calloutCom)
```

#### Parameters

`calloutCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiCallout](CAMAPI.Pmi.ICamApiPmiCallout.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiCalloutHelper_IsEquallySpaced_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiCallout__"></a> IsEquallySpaced\(ComWrapper<ICamApiPmiCallout\>\)

EQ SP: equally spaced

```csharp
public static bool IsEquallySpaced(this ComWrapper<ICamApiPmiCallout> calloutCom)
```

#### Parameters

`calloutCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiCallout](CAMAPI.Pmi.ICamApiPmiCallout.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiCalloutHelper_IsGeneralNote_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiCallout__"></a> IsGeneralNote\(ComWrapper<ICamApiPmiCallout\>\)

General note: "unspecified radii R5", "break sharp edges", UNLESS OTHERWISE SPECIFIED

```csharp
public static bool IsGeneralNote(this ComWrapper<ICamApiPmiCallout> calloutCom)
```

#### Parameters

`calloutCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiCallout](CAMAPI.Pmi.ICamApiPmiCallout.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiCalloutHelper_IsRequirement_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiCallout__"></a> IsRequirement\(ComWrapper<ICamApiPmiCallout\>\)

Item of the technical requirements ("4. ...") or a text of more words than signs

```csharp
public static bool IsRequirement(this ComWrapper<ICamApiPmiCallout> calloutCom)
```

#### Parameters

`calloutCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiCallout](CAMAPI.Pmi.ICamApiPmiCallout.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiCalloutHelper_IsSpotFace_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiCallout__"></a> IsSpotFace\(ComWrapper<ICamApiPmiCallout\>\)

Spot face (SF): a shallow counterbore

```csharp
public static bool IsSpotFace(this ComWrapper<ICamApiPmiCallout> calloutCom)
```

#### Parameters

`calloutCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiCallout](CAMAPI.Pmi.ICamApiPmiCallout.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiCalloutHelper_IsThrough_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiCallout__"></a> IsThrough\(ComWrapper<ICamApiPmiCallout\>\)

Through

```csharp
public static bool IsThrough(this ComWrapper<ICamApiPmiCallout> calloutCom)
```

#### Parameters

`calloutCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiCallout](CAMAPI.Pmi.ICamApiPmiCallout.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiCalloutHelper_IsTypical_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiCallout__"></a> IsTypical\(ComWrapper<ICamApiPmiCallout\>\)

TYP: the same for all such features

```csharp
public static bool IsTypical(this ComWrapper<ICamApiPmiCallout> calloutCom)
```

#### Parameters

`calloutCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiCallout](CAMAPI.Pmi.ICamApiPmiCallout.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiCalloutHelper_Quantity_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiCallout__"></a> Quantity\(ComWrapper<ICamApiPmiCallout\>\)

Quantity: 4X, 4-, "6 holes"; 0 when not written

```csharp
public static int Quantity(this ComWrapper<ICamApiPmiCallout> calloutCom)
```

#### Parameters

`calloutCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiCallout](CAMAPI.Pmi.ICamApiPmiCallout.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiCalloutHelper_UnparsedWord_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiCallout__System_Int32_"></a> UnparsedWord\(ComWrapper<ICamApiPmiCallout\>, int\)

Word Index that is not parsed

```csharp
public static string UnparsedWord(this ComWrapper<ICamApiPmiCallout> calloutCom, int index)
```

#### Parameters

`calloutCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiCallout](CAMAPI.Pmi.ICamApiPmiCallout.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_PmiParsed_PmiCalloutHelper_UnparsedWordCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Pmi_ICamApiPmiCallout__"></a> UnparsedWordCount\(ComWrapper<ICamApiPmiCallout\>\)

Number of words that are not parsed

```csharp
public static int UnparsedWordCount(this ComWrapper<ICamApiPmiCallout> calloutCom)
```

#### Parameters

`calloutCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiCallout](CAMAPI.Pmi.ICamApiPmiCallout.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

