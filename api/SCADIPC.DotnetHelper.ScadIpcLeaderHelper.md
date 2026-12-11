# <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper"></a> Class ScadIpcLeaderHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcLeaderHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcLeaderHelper](SCADIPC.DotnetHelper.ScadIpcLeaderHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_GetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__"></a> GetBold\(ComWrapper<IScadIpcLeader\>\)

Native bold font flag.

```csharp
public static bool GetBold(this ComWrapper<IScadIpcLeader> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_GetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__"></a> GetFontFace\(ComWrapper<IScadIpcLeader\>\)

Font face, 1..255 characters without NUL.

```csharp
public static string GetFontFace(this ComWrapper<IScadIpcLeader> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_GetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__"></a> GetFontSize\(ComWrapper<IScadIpcLeader\>\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static double GetFontSize(this ComWrapper<IScadIpcLeader> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_GetId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__"></a> GetId\(ComWrapper<IScadIpcLeader\>\)

Drawing-local identity of this live object.

```csharp
public static long GetId(this ComWrapper<IScadIpcLeader> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_GetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__"></a> GetItalic\(ComWrapper<IScadIpcLeader\>\)

Native italic font flag.

```csharp
public static bool GetItalic(this ComWrapper<IScadIpcLeader> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_GetKneeX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__"></a> GetKneeX\(ComWrapper<IScadIpcLeader\>\)

Native KneeX coordinate in local plane model units.

```csharp
public static double GetKneeX(this ComWrapper<IScadIpcLeader> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_GetKneeY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__"></a> GetKneeY\(ComWrapper<IScadIpcLeader\>\)

Native KneeY coordinate in local plane model units.

```csharp
public static double GetKneeY(this ComWrapper<IScadIpcLeader> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_GetSourceId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__"></a> GetSourceId\(ComWrapper<IScadIpcLeader\>\)

Linked native source ID; -1 means detached.

```csharp
public static long GetSourceId(this ComWrapper<IScadIpcLeader> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_GetTermination_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__"></a> GetTermination\(ComWrapper<IScadIpcLeader\>\)

Native Termination setting.

```csharp
public static TScadApiLeaderTermination GetTermination(this ComWrapper<IScadIpcLeader> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

#### Returns

 [TScadApiLeaderTermination](SCADAPI.Model.TScadApiLeaderTermination.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_GetTextAbove_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__"></a> GetTextAbove\(ComWrapper<IScadIpcLeader\>\)

Native TextAbove setting.

```csharp
public static string GetTextAbove(this ComWrapper<IScadIpcLeader> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_GetTextBelow_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__"></a> GetTextBelow\(ComWrapper<IScadIpcLeader\>\)

Native TextBelow setting.

```csharp
public static string GetTextBelow(this ComWrapper<IScadIpcLeader> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_GetTipX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__"></a> GetTipX\(ComWrapper<IScadIpcLeader\>\)

Native TipX coordinate in local plane model units.

```csharp
public static double GetTipX(this ComWrapper<IScadIpcLeader> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_GetTipY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__"></a> GetTipY\(ComWrapper<IScadIpcLeader\>\)

Native TipY coordinate in local plane model units.

```csharp
public static double GetTipY(this ComWrapper<IScadIpcLeader> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_SetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__System_Boolean_"></a> SetBold\(ComWrapper<IScadIpcLeader\>, bool\)

Native bold font flag.

```csharp
public static void SetBold(this ComWrapper<IScadIpcLeader> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_SetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__System_String_"></a> SetFontFace\(ComWrapper<IScadIpcLeader\>, string\)

Font face, 1..255 characters without NUL.

```csharp
public static void SetFontFace(this ComWrapper<IScadIpcLeader> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_SetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__System_Double_"></a> SetFontSize\(ComWrapper<IScadIpcLeader\>, double\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static void SetFontSize(this ComWrapper<IScadIpcLeader> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_SetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__System_Boolean_"></a> SetItalic\(ComWrapper<IScadIpcLeader\>, bool\)

Native italic font flag.

```csharp
public static void SetItalic(this ComWrapper<IScadIpcLeader> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_SetKneeX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__System_Double_"></a> SetKneeX\(ComWrapper<IScadIpcLeader\>, double\)

Native KneeX coordinate in local plane model units.

```csharp
public static void SetKneeX(this ComWrapper<IScadIpcLeader> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_SetKneeY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__System_Double_"></a> SetKneeY\(ComWrapper<IScadIpcLeader\>, double\)

Native KneeY coordinate in local plane model units.

```csharp
public static void SetKneeY(this ComWrapper<IScadIpcLeader> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_SetSource_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__System_Int64_"></a> SetSource\(ComWrapper<IScadIpcLeader\>, long\)

```csharp
public static void SetSource(this ComWrapper<IScadIpcLeader> source, long id)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_SetTermination_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__SCADAPI_Model_TScadApiLeaderTermination_"></a> SetTermination\(ComWrapper<IScadIpcLeader\>, TScadApiLeaderTermination\)

Native Termination setting.

```csharp
public static void SetTermination(this ComWrapper<IScadIpcLeader> source, TScadApiLeaderTermination value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`value` [TScadApiLeaderTermination](SCADAPI.Model.TScadApiLeaderTermination.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_SetTextAbove_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__System_String_"></a> SetTextAbove\(ComWrapper<IScadIpcLeader\>, string\)

Native TextAbove setting.

```csharp
public static void SetTextAbove(this ComWrapper<IScadIpcLeader> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_SetTextBelow_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__System_String_"></a> SetTextBelow\(ComWrapper<IScadIpcLeader\>, string\)

Native TextBelow setting.

```csharp
public static void SetTextBelow(this ComWrapper<IScadIpcLeader> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_SetTipX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__System_Double_"></a> SetTipX\(ComWrapper<IScadIpcLeader\>, double\)

Native TipX coordinate in local plane model units.

```csharp
public static void SetTipX(this ComWrapper<IScadIpcLeader> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_SetTipY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__System_Double_"></a> SetTipY\(ComWrapper<IScadIpcLeader\>, double\)

Native TipY coordinate in local plane model units.

```csharp
public static void SetTipY(this ComWrapper<IScadIpcLeader> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_TryGetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetBold\(ComWrapper<IScadIpcLeader\>, out TResultStatus\)

```csharp
public static bool TryGetBold(this ComWrapper<IScadIpcLeader> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_TryGetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontFace\(ComWrapper<IScadIpcLeader\>, out TResultStatus\)

```csharp
public static string TryGetFontFace(this ComWrapper<IScadIpcLeader> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_TryGetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontSize\(ComWrapper<IScadIpcLeader\>, out TResultStatus\)

```csharp
public static double TryGetFontSize(this ComWrapper<IScadIpcLeader> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_TryGetId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetId\(ComWrapper<IScadIpcLeader\>, out TResultStatus\)

```csharp
public static long TryGetId(this ComWrapper<IScadIpcLeader> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_TryGetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetItalic\(ComWrapper<IScadIpcLeader\>, out TResultStatus\)

```csharp
public static bool TryGetItalic(this ComWrapper<IScadIpcLeader> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_TryGetKneeX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetKneeX\(ComWrapper<IScadIpcLeader\>, out TResultStatus\)

```csharp
public static double TryGetKneeX(this ComWrapper<IScadIpcLeader> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_TryGetKneeY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetKneeY\(ComWrapper<IScadIpcLeader\>, out TResultStatus\)

```csharp
public static double TryGetKneeY(this ComWrapper<IScadIpcLeader> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_TryGetSourceId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSourceId\(ComWrapper<IScadIpcLeader\>, out TResultStatus\)

```csharp
public static long TryGetSourceId(this ComWrapper<IScadIpcLeader> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_TryGetTermination_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetTermination\(ComWrapper<IScadIpcLeader\>, out TResultStatus\)

```csharp
public static TScadApiLeaderTermination TryGetTermination(this ComWrapper<IScadIpcLeader> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiLeaderTermination](SCADAPI.Model.TScadApiLeaderTermination.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_TryGetTextAbove_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetTextAbove\(ComWrapper<IScadIpcLeader\>, out TResultStatus\)

```csharp
public static string TryGetTextAbove(this ComWrapper<IScadIpcLeader> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_TryGetTextBelow_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetTextBelow\(ComWrapper<IScadIpcLeader\>, out TResultStatus\)

```csharp
public static string TryGetTextBelow(this ComWrapper<IScadIpcLeader> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_TryGetTipX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetTipX\(ComWrapper<IScadIpcLeader\>, out TResultStatus\)

```csharp
public static double TryGetTipX(this ComWrapper<IScadIpcLeader> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_TryGetTipY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetTipY\(ComWrapper<IScadIpcLeader\>, out TResultStatus\)

```csharp
public static double TryGetTipY(this ComWrapper<IScadIpcLeader> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_TrySetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetBold\(ComWrapper<IScadIpcLeader\>, bool, out TResultStatus\)

```csharp
public static void TrySetBold(this ComWrapper<IScadIpcLeader> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_TrySetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontFace\(ComWrapper<IScadIpcLeader\>, string, out TResultStatus\)

```csharp
public static void TrySetFontFace(this ComWrapper<IScadIpcLeader> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_TrySetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontSize\(ComWrapper<IScadIpcLeader\>, double, out TResultStatus\)

```csharp
public static void TrySetFontSize(this ComWrapper<IScadIpcLeader> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_TrySetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetItalic\(ComWrapper<IScadIpcLeader\>, bool, out TResultStatus\)

```csharp
public static void TrySetItalic(this ComWrapper<IScadIpcLeader> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_TrySetKneeX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetKneeX\(ComWrapper<IScadIpcLeader\>, double, out TResultStatus\)

```csharp
public static void TrySetKneeX(this ComWrapper<IScadIpcLeader> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_TrySetKneeY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetKneeY\(ComWrapper<IScadIpcLeader\>, double, out TResultStatus\)

```csharp
public static void TrySetKneeY(this ComWrapper<IScadIpcLeader> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_TrySetSource_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetSource\(ComWrapper<IScadIpcLeader\>, long, out TResultStatus\)

```csharp
public static void TrySetSource(this ComWrapper<IScadIpcLeader> source, long id, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_TrySetTermination_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__SCADAPI_Model_TScadApiLeaderTermination_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetTermination\(ComWrapper<IScadIpcLeader\>, TScadApiLeaderTermination, out TResultStatus\)

```csharp
public static void TrySetTermination(this ComWrapper<IScadIpcLeader> source, TScadApiLeaderTermination value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`value` [TScadApiLeaderTermination](SCADAPI.Model.TScadApiLeaderTermination.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_TrySetTextAbove_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetTextAbove\(ComWrapper<IScadIpcLeader\>, string, out TResultStatus\)

```csharp
public static void TrySetTextAbove(this ComWrapper<IScadIpcLeader> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_TrySetTextBelow_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetTextBelow\(ComWrapper<IScadIpcLeader\>, string, out TResultStatus\)

```csharp
public static void TrySetTextBelow(this ComWrapper<IScadIpcLeader> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_TrySetTipX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetTipX\(ComWrapper<IScadIpcLeader\>, double, out TResultStatus\)

```csharp
public static void TrySetTipX(this ComWrapper<IScadIpcLeader> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderHelper_TrySetTipY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeader__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetTipY\(ComWrapper<IScadIpcLeader\>, double, out TResultStatus\)

```csharp
public static void TrySetTipY(this ComWrapper<IScadIpcLeader> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeader](SCADIPC.Model.IScadIpcLeader.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

