# <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper"></a> Class ScadIpcLeaderParametersHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcLeaderParametersHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcLeaderParametersHelper](SCADIPC.DotnetHelper.ScadIpcLeaderParametersHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_GetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__"></a> GetBold\(ComWrapper<IScadIpcLeaderParameters\>\)

Native bold font flag.

```csharp
public static bool GetBold(this ComWrapper<IScadIpcLeaderParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_GetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__"></a> GetFontFace\(ComWrapper<IScadIpcLeaderParameters\>\)

Font face, 1..255 characters without NUL.

```csharp
public static string GetFontFace(this ComWrapper<IScadIpcLeaderParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_GetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__"></a> GetFontSize\(ComWrapper<IScadIpcLeaderParameters\>\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static double GetFontSize(this ComWrapper<IScadIpcLeaderParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_GetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__"></a> GetItalic\(ComWrapper<IScadIpcLeaderParameters\>\)

Native italic font flag.

```csharp
public static bool GetItalic(this ComWrapper<IScadIpcLeaderParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_GetKneeX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__"></a> GetKneeX\(ComWrapper<IScadIpcLeaderParameters\>\)

Native KneeX coordinate in local plane model units.

```csharp
public static double GetKneeX(this ComWrapper<IScadIpcLeaderParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_GetKneeY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__"></a> GetKneeY\(ComWrapper<IScadIpcLeaderParameters\>\)

Native KneeY coordinate in local plane model units.

```csharp
public static double GetKneeY(this ComWrapper<IScadIpcLeaderParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_GetTermination_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__"></a> GetTermination\(ComWrapper<IScadIpcLeaderParameters\>\)

Native Termination setting.

```csharp
public static TScadApiLeaderTermination GetTermination(this ComWrapper<IScadIpcLeaderParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

#### Returns

 [TScadApiLeaderTermination](SCADAPI.Model.TScadApiLeaderTermination.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_GetTextAbove_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__"></a> GetTextAbove\(ComWrapper<IScadIpcLeaderParameters\>\)

Native TextAbove setting.

```csharp
public static string GetTextAbove(this ComWrapper<IScadIpcLeaderParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_GetTextBelow_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__"></a> GetTextBelow\(ComWrapper<IScadIpcLeaderParameters\>\)

Native TextBelow setting.

```csharp
public static string GetTextBelow(this ComWrapper<IScadIpcLeaderParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_GetTipX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__"></a> GetTipX\(ComWrapper<IScadIpcLeaderParameters\>\)

Native TipX coordinate in local plane model units.

```csharp
public static double GetTipX(this ComWrapper<IScadIpcLeaderParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_GetTipY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__"></a> GetTipY\(ComWrapper<IScadIpcLeaderParameters\>\)

Native TipY coordinate in local plane model units.

```csharp
public static double GetTipY(this ComWrapper<IScadIpcLeaderParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_SetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__System_Boolean_"></a> SetBold\(ComWrapper<IScadIpcLeaderParameters\>, bool\)

Native bold font flag.

```csharp
public static void SetBold(this ComWrapper<IScadIpcLeaderParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_SetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__System_String_"></a> SetFontFace\(ComWrapper<IScadIpcLeaderParameters\>, string\)

Font face, 1..255 characters without NUL.

```csharp
public static void SetFontFace(this ComWrapper<IScadIpcLeaderParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_SetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__System_Double_"></a> SetFontSize\(ComWrapper<IScadIpcLeaderParameters\>, double\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static void SetFontSize(this ComWrapper<IScadIpcLeaderParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_SetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__System_Boolean_"></a> SetItalic\(ComWrapper<IScadIpcLeaderParameters\>, bool\)

Native italic font flag.

```csharp
public static void SetItalic(this ComWrapper<IScadIpcLeaderParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_SetKneeX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__System_Double_"></a> SetKneeX\(ComWrapper<IScadIpcLeaderParameters\>, double\)

Native KneeX coordinate in local plane model units.

```csharp
public static void SetKneeX(this ComWrapper<IScadIpcLeaderParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_SetKneeY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__System_Double_"></a> SetKneeY\(ComWrapper<IScadIpcLeaderParameters\>, double\)

Native KneeY coordinate in local plane model units.

```csharp
public static void SetKneeY(this ComWrapper<IScadIpcLeaderParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_SetTermination_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__SCADAPI_Model_TScadApiLeaderTermination_"></a> SetTermination\(ComWrapper<IScadIpcLeaderParameters\>, TScadApiLeaderTermination\)

Native Termination setting.

```csharp
public static void SetTermination(this ComWrapper<IScadIpcLeaderParameters> source, TScadApiLeaderTermination value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`value` [TScadApiLeaderTermination](SCADAPI.Model.TScadApiLeaderTermination.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_SetTextAbove_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__System_String_"></a> SetTextAbove\(ComWrapper<IScadIpcLeaderParameters\>, string\)

Native TextAbove setting.

```csharp
public static void SetTextAbove(this ComWrapper<IScadIpcLeaderParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_SetTextBelow_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__System_String_"></a> SetTextBelow\(ComWrapper<IScadIpcLeaderParameters\>, string\)

Native TextBelow setting.

```csharp
public static void SetTextBelow(this ComWrapper<IScadIpcLeaderParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_SetTipX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__System_Double_"></a> SetTipX\(ComWrapper<IScadIpcLeaderParameters\>, double\)

Native TipX coordinate in local plane model units.

```csharp
public static void SetTipX(this ComWrapper<IScadIpcLeaderParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_SetTipY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__System_Double_"></a> SetTipY\(ComWrapper<IScadIpcLeaderParameters\>, double\)

Native TipY coordinate in local plane model units.

```csharp
public static void SetTipY(this ComWrapper<IScadIpcLeaderParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_TryGetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetBold\(ComWrapper<IScadIpcLeaderParameters\>, out TResultStatus\)

```csharp
public static bool TryGetBold(this ComWrapper<IScadIpcLeaderParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_TryGetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontFace\(ComWrapper<IScadIpcLeaderParameters\>, out TResultStatus\)

```csharp
public static string TryGetFontFace(this ComWrapper<IScadIpcLeaderParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_TryGetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontSize\(ComWrapper<IScadIpcLeaderParameters\>, out TResultStatus\)

```csharp
public static double TryGetFontSize(this ComWrapper<IScadIpcLeaderParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_TryGetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetItalic\(ComWrapper<IScadIpcLeaderParameters\>, out TResultStatus\)

```csharp
public static bool TryGetItalic(this ComWrapper<IScadIpcLeaderParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_TryGetKneeX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetKneeX\(ComWrapper<IScadIpcLeaderParameters\>, out TResultStatus\)

```csharp
public static double TryGetKneeX(this ComWrapper<IScadIpcLeaderParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_TryGetKneeY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetKneeY\(ComWrapper<IScadIpcLeaderParameters\>, out TResultStatus\)

```csharp
public static double TryGetKneeY(this ComWrapper<IScadIpcLeaderParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_TryGetTermination_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetTermination\(ComWrapper<IScadIpcLeaderParameters\>, out TResultStatus\)

```csharp
public static TScadApiLeaderTermination TryGetTermination(this ComWrapper<IScadIpcLeaderParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiLeaderTermination](SCADAPI.Model.TScadApiLeaderTermination.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_TryGetTextAbove_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetTextAbove\(ComWrapper<IScadIpcLeaderParameters\>, out TResultStatus\)

```csharp
public static string TryGetTextAbove(this ComWrapper<IScadIpcLeaderParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_TryGetTextBelow_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetTextBelow\(ComWrapper<IScadIpcLeaderParameters\>, out TResultStatus\)

```csharp
public static string TryGetTextBelow(this ComWrapper<IScadIpcLeaderParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_TryGetTipX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetTipX\(ComWrapper<IScadIpcLeaderParameters\>, out TResultStatus\)

```csharp
public static double TryGetTipX(this ComWrapper<IScadIpcLeaderParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_TryGetTipY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetTipY\(ComWrapper<IScadIpcLeaderParameters\>, out TResultStatus\)

```csharp
public static double TryGetTipY(this ComWrapper<IScadIpcLeaderParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_TrySetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetBold\(ComWrapper<IScadIpcLeaderParameters\>, bool, out TResultStatus\)

```csharp
public static void TrySetBold(this ComWrapper<IScadIpcLeaderParameters> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_TrySetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontFace\(ComWrapper<IScadIpcLeaderParameters\>, string, out TResultStatus\)

```csharp
public static void TrySetFontFace(this ComWrapper<IScadIpcLeaderParameters> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_TrySetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontSize\(ComWrapper<IScadIpcLeaderParameters\>, double, out TResultStatus\)

```csharp
public static void TrySetFontSize(this ComWrapper<IScadIpcLeaderParameters> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_TrySetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetItalic\(ComWrapper<IScadIpcLeaderParameters\>, bool, out TResultStatus\)

```csharp
public static void TrySetItalic(this ComWrapper<IScadIpcLeaderParameters> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_TrySetKneeX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetKneeX\(ComWrapper<IScadIpcLeaderParameters\>, double, out TResultStatus\)

```csharp
public static void TrySetKneeX(this ComWrapper<IScadIpcLeaderParameters> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_TrySetKneeY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetKneeY\(ComWrapper<IScadIpcLeaderParameters\>, double, out TResultStatus\)

```csharp
public static void TrySetKneeY(this ComWrapper<IScadIpcLeaderParameters> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_TrySetTermination_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__SCADAPI_Model_TScadApiLeaderTermination_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetTermination\(ComWrapper<IScadIpcLeaderParameters\>, TScadApiLeaderTermination, out TResultStatus\)

```csharp
public static void TrySetTermination(this ComWrapper<IScadIpcLeaderParameters> source, TScadApiLeaderTermination value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`value` [TScadApiLeaderTermination](SCADAPI.Model.TScadApiLeaderTermination.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_TrySetTextAbove_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetTextAbove\(ComWrapper<IScadIpcLeaderParameters\>, string, out TResultStatus\)

```csharp
public static void TrySetTextAbove(this ComWrapper<IScadIpcLeaderParameters> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_TrySetTextBelow_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetTextBelow\(ComWrapper<IScadIpcLeaderParameters\>, string, out TResultStatus\)

```csharp
public static void TrySetTextBelow(this ComWrapper<IScadIpcLeaderParameters> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_TrySetTipX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetTipX\(ComWrapper<IScadIpcLeaderParameters\>, double, out TResultStatus\)

```csharp
public static void TrySetTipX(this ComWrapper<IScadIpcLeaderParameters> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLeaderParametersHelper_TrySetTipY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLeaderParameters__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetTipY\(ComWrapper<IScadIpcLeaderParameters\>, double, out TResultStatus\)

```csharp
public static void TrySetTipY(this ComWrapper<IScadIpcLeaderParameters> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLeaderParameters](SCADIPC.Model.IScadIpcLeaderParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

