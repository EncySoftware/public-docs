# <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper"></a> Class ScadIpcToleranceFrameParametersHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcToleranceFrameParametersHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcToleranceFrameParametersHelper](SCADIPC.DotnetHelper.ScadIpcToleranceFrameParametersHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_GetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__"></a> GetBold\(ComWrapper<IScadIpcToleranceFrameParameters\>\)

Native bold font flag.

```csharp
public static bool GetBold(this ComWrapper<IScadIpcToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_GetCharacteristic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__"></a> GetCharacteristic\(ComWrapper<IScadIpcToleranceFrameParameters\>\)

Native Characteristic setting.

```csharp
public static TScadApiToleranceCharacteristic GetCharacteristic(this ComWrapper<IScadIpcToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

#### Returns

 [TScadApiToleranceCharacteristic](SCADAPI.Model.TScadApiToleranceCharacteristic.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_GetDatum1_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__"></a> GetDatum1\(ComWrapper<IScadIpcToleranceFrameParameters\>\)

Native Datum1 setting.

```csharp
public static string GetDatum1(this ComWrapper<IScadIpcToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_GetDatum2_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__"></a> GetDatum2\(ComWrapper<IScadIpcToleranceFrameParameters\>\)

Native Datum2 setting.

```csharp
public static string GetDatum2(this ComWrapper<IScadIpcToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_GetDatum3_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__"></a> GetDatum3\(ComWrapper<IScadIpcToleranceFrameParameters\>\)

Native Datum3 setting.

```csharp
public static string GetDatum3(this ComWrapper<IScadIpcToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_GetDiameterZone_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__"></a> GetDiameterZone\(ComWrapper<IScadIpcToleranceFrameParameters\>\)

Native DiameterZone setting.

```csharp
public static bool GetDiameterZone(this ComWrapper<IScadIpcToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_GetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__"></a> GetFontFace\(ComWrapper<IScadIpcToleranceFrameParameters\>\)

Font face, 1..255 characters without NUL.

```csharp
public static string GetFontFace(this ComWrapper<IScadIpcToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_GetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__"></a> GetFontSize\(ComWrapper<IScadIpcToleranceFrameParameters\>\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static double GetFontSize(this ComWrapper<IScadIpcToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_GetFrameX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__"></a> GetFrameX\(ComWrapper<IScadIpcToleranceFrameParameters\>\)

Native FrameX coordinate in local plane model units.

```csharp
public static double GetFrameX(this ComWrapper<IScadIpcToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_GetFrameY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__"></a> GetFrameY\(ComWrapper<IScadIpcToleranceFrameParameters\>\)

Native FrameY coordinate in local plane model units.

```csharp
public static double GetFrameY(this ComWrapper<IScadIpcToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_GetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__"></a> GetItalic\(ComWrapper<IScadIpcToleranceFrameParameters\>\)

Native italic font flag.

```csharp
public static bool GetItalic(this ComWrapper<IScadIpcToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_GetModifier_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__"></a> GetModifier\(ComWrapper<IScadIpcToleranceFrameParameters\>\)

Native Modifier setting.

```csharp
public static TScadApiToleranceModifier GetModifier(this ComWrapper<IScadIpcToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

#### Returns

 [TScadApiToleranceModifier](SCADAPI.Model.TScadApiToleranceModifier.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_GetTipX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__"></a> GetTipX\(ComWrapper<IScadIpcToleranceFrameParameters\>\)

Native TipX coordinate in local plane model units.

```csharp
public static double GetTipX(this ComWrapper<IScadIpcToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_GetTipY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__"></a> GetTipY\(ComWrapper<IScadIpcToleranceFrameParameters\>\)

Native TipY coordinate in local plane model units.

```csharp
public static double GetTipY(this ComWrapper<IScadIpcToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_GetTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__"></a> GetTolerance\(ComWrapper<IScadIpcToleranceFrameParameters\>\)

Native Tolerance setting.

```csharp
public static string GetTolerance(this ComWrapper<IScadIpcToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_SetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_Boolean_"></a> SetBold\(ComWrapper<IScadIpcToleranceFrameParameters\>, bool\)

Native bold font flag.

```csharp
public static void SetBold(this ComWrapper<IScadIpcToleranceFrameParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_SetCharacteristic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__SCADAPI_Model_TScadApiToleranceCharacteristic_"></a> SetCharacteristic\(ComWrapper<IScadIpcToleranceFrameParameters\>, TScadApiToleranceCharacteristic\)

Native Characteristic setting.

```csharp
public static void SetCharacteristic(this ComWrapper<IScadIpcToleranceFrameParameters> source, TScadApiToleranceCharacteristic value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [TScadApiToleranceCharacteristic](SCADAPI.Model.TScadApiToleranceCharacteristic.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_SetDatum1_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_String_"></a> SetDatum1\(ComWrapper<IScadIpcToleranceFrameParameters\>, string\)

Native Datum1 setting.

```csharp
public static void SetDatum1(this ComWrapper<IScadIpcToleranceFrameParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_SetDatum2_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_String_"></a> SetDatum2\(ComWrapper<IScadIpcToleranceFrameParameters\>, string\)

Native Datum2 setting.

```csharp
public static void SetDatum2(this ComWrapper<IScadIpcToleranceFrameParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_SetDatum3_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_String_"></a> SetDatum3\(ComWrapper<IScadIpcToleranceFrameParameters\>, string\)

Native Datum3 setting.

```csharp
public static void SetDatum3(this ComWrapper<IScadIpcToleranceFrameParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_SetDiameterZone_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_Boolean_"></a> SetDiameterZone\(ComWrapper<IScadIpcToleranceFrameParameters\>, bool\)

Native DiameterZone setting.

```csharp
public static void SetDiameterZone(this ComWrapper<IScadIpcToleranceFrameParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_SetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_String_"></a> SetFontFace\(ComWrapper<IScadIpcToleranceFrameParameters\>, string\)

Font face, 1..255 characters without NUL.

```csharp
public static void SetFontFace(this ComWrapper<IScadIpcToleranceFrameParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_SetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_Double_"></a> SetFontSize\(ComWrapper<IScadIpcToleranceFrameParameters\>, double\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static void SetFontSize(this ComWrapper<IScadIpcToleranceFrameParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_SetFrameX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_Double_"></a> SetFrameX\(ComWrapper<IScadIpcToleranceFrameParameters\>, double\)

Native FrameX coordinate in local plane model units.

```csharp
public static void SetFrameX(this ComWrapper<IScadIpcToleranceFrameParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_SetFrameY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_Double_"></a> SetFrameY\(ComWrapper<IScadIpcToleranceFrameParameters\>, double\)

Native FrameY coordinate in local plane model units.

```csharp
public static void SetFrameY(this ComWrapper<IScadIpcToleranceFrameParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_SetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_Boolean_"></a> SetItalic\(ComWrapper<IScadIpcToleranceFrameParameters\>, bool\)

Native italic font flag.

```csharp
public static void SetItalic(this ComWrapper<IScadIpcToleranceFrameParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_SetModifier_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__SCADAPI_Model_TScadApiToleranceModifier_"></a> SetModifier\(ComWrapper<IScadIpcToleranceFrameParameters\>, TScadApiToleranceModifier\)

Native Modifier setting.

```csharp
public static void SetModifier(this ComWrapper<IScadIpcToleranceFrameParameters> source, TScadApiToleranceModifier value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [TScadApiToleranceModifier](SCADAPI.Model.TScadApiToleranceModifier.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_SetTipX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_Double_"></a> SetTipX\(ComWrapper<IScadIpcToleranceFrameParameters\>, double\)

Native TipX coordinate in local plane model units.

```csharp
public static void SetTipX(this ComWrapper<IScadIpcToleranceFrameParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_SetTipY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_Double_"></a> SetTipY\(ComWrapper<IScadIpcToleranceFrameParameters\>, double\)

Native TipY coordinate in local plane model units.

```csharp
public static void SetTipY(this ComWrapper<IScadIpcToleranceFrameParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_SetTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_String_"></a> SetTolerance\(ComWrapper<IScadIpcToleranceFrameParameters\>, string\)

Native Tolerance setting.

```csharp
public static void SetTolerance(this ComWrapper<IScadIpcToleranceFrameParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TryGetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetBold\(ComWrapper<IScadIpcToleranceFrameParameters\>, out TResultStatus\)

```csharp
public static bool TryGetBold(this ComWrapper<IScadIpcToleranceFrameParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TryGetCharacteristic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetCharacteristic\(ComWrapper<IScadIpcToleranceFrameParameters\>, out TResultStatus\)

```csharp
public static TScadApiToleranceCharacteristic TryGetCharacteristic(this ComWrapper<IScadIpcToleranceFrameParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiToleranceCharacteristic](SCADAPI.Model.TScadApiToleranceCharacteristic.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TryGetDatum1_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetDatum1\(ComWrapper<IScadIpcToleranceFrameParameters\>, out TResultStatus\)

```csharp
public static string TryGetDatum1(this ComWrapper<IScadIpcToleranceFrameParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TryGetDatum2_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetDatum2\(ComWrapper<IScadIpcToleranceFrameParameters\>, out TResultStatus\)

```csharp
public static string TryGetDatum2(this ComWrapper<IScadIpcToleranceFrameParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TryGetDatum3_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetDatum3\(ComWrapper<IScadIpcToleranceFrameParameters\>, out TResultStatus\)

```csharp
public static string TryGetDatum3(this ComWrapper<IScadIpcToleranceFrameParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TryGetDiameterZone_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetDiameterZone\(ComWrapper<IScadIpcToleranceFrameParameters\>, out TResultStatus\)

```csharp
public static bool TryGetDiameterZone(this ComWrapper<IScadIpcToleranceFrameParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TryGetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontFace\(ComWrapper<IScadIpcToleranceFrameParameters\>, out TResultStatus\)

```csharp
public static string TryGetFontFace(this ComWrapper<IScadIpcToleranceFrameParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TryGetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontSize\(ComWrapper<IScadIpcToleranceFrameParameters\>, out TResultStatus\)

```csharp
public static double TryGetFontSize(this ComWrapper<IScadIpcToleranceFrameParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TryGetFrameX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFrameX\(ComWrapper<IScadIpcToleranceFrameParameters\>, out TResultStatus\)

```csharp
public static double TryGetFrameX(this ComWrapper<IScadIpcToleranceFrameParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TryGetFrameY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFrameY\(ComWrapper<IScadIpcToleranceFrameParameters\>, out TResultStatus\)

```csharp
public static double TryGetFrameY(this ComWrapper<IScadIpcToleranceFrameParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TryGetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetItalic\(ComWrapper<IScadIpcToleranceFrameParameters\>, out TResultStatus\)

```csharp
public static bool TryGetItalic(this ComWrapper<IScadIpcToleranceFrameParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TryGetModifier_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetModifier\(ComWrapper<IScadIpcToleranceFrameParameters\>, out TResultStatus\)

```csharp
public static TScadApiToleranceModifier TryGetModifier(this ComWrapper<IScadIpcToleranceFrameParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiToleranceModifier](SCADAPI.Model.TScadApiToleranceModifier.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TryGetTipX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetTipX\(ComWrapper<IScadIpcToleranceFrameParameters\>, out TResultStatus\)

```csharp
public static double TryGetTipX(this ComWrapper<IScadIpcToleranceFrameParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TryGetTipY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetTipY\(ComWrapper<IScadIpcToleranceFrameParameters\>, out TResultStatus\)

```csharp
public static double TryGetTipY(this ComWrapper<IScadIpcToleranceFrameParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TryGetTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetTolerance\(ComWrapper<IScadIpcToleranceFrameParameters\>, out TResultStatus\)

```csharp
public static string TryGetTolerance(this ComWrapper<IScadIpcToleranceFrameParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TrySetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetBold\(ComWrapper<IScadIpcToleranceFrameParameters\>, bool, out TResultStatus\)

```csharp
public static void TrySetBold(this ComWrapper<IScadIpcToleranceFrameParameters> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TrySetCharacteristic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__SCADAPI_Model_TScadApiToleranceCharacteristic_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetCharacteristic\(ComWrapper<IScadIpcToleranceFrameParameters\>, TScadApiToleranceCharacteristic, out TResultStatus\)

```csharp
public static void TrySetCharacteristic(this ComWrapper<IScadIpcToleranceFrameParameters> source, TScadApiToleranceCharacteristic value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [TScadApiToleranceCharacteristic](SCADAPI.Model.TScadApiToleranceCharacteristic.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TrySetDatum1_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetDatum1\(ComWrapper<IScadIpcToleranceFrameParameters\>, string, out TResultStatus\)

```csharp
public static void TrySetDatum1(this ComWrapper<IScadIpcToleranceFrameParameters> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TrySetDatum2_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetDatum2\(ComWrapper<IScadIpcToleranceFrameParameters\>, string, out TResultStatus\)

```csharp
public static void TrySetDatum2(this ComWrapper<IScadIpcToleranceFrameParameters> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TrySetDatum3_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetDatum3\(ComWrapper<IScadIpcToleranceFrameParameters\>, string, out TResultStatus\)

```csharp
public static void TrySetDatum3(this ComWrapper<IScadIpcToleranceFrameParameters> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TrySetDiameterZone_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetDiameterZone\(ComWrapper<IScadIpcToleranceFrameParameters\>, bool, out TResultStatus\)

```csharp
public static void TrySetDiameterZone(this ComWrapper<IScadIpcToleranceFrameParameters> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TrySetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontFace\(ComWrapper<IScadIpcToleranceFrameParameters\>, string, out TResultStatus\)

```csharp
public static void TrySetFontFace(this ComWrapper<IScadIpcToleranceFrameParameters> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TrySetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontSize\(ComWrapper<IScadIpcToleranceFrameParameters\>, double, out TResultStatus\)

```csharp
public static void TrySetFontSize(this ComWrapper<IScadIpcToleranceFrameParameters> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TrySetFrameX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFrameX\(ComWrapper<IScadIpcToleranceFrameParameters\>, double, out TResultStatus\)

```csharp
public static void TrySetFrameX(this ComWrapper<IScadIpcToleranceFrameParameters> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TrySetFrameY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFrameY\(ComWrapper<IScadIpcToleranceFrameParameters\>, double, out TResultStatus\)

```csharp
public static void TrySetFrameY(this ComWrapper<IScadIpcToleranceFrameParameters> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TrySetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetItalic\(ComWrapper<IScadIpcToleranceFrameParameters\>, bool, out TResultStatus\)

```csharp
public static void TrySetItalic(this ComWrapper<IScadIpcToleranceFrameParameters> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TrySetModifier_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__SCADAPI_Model_TScadApiToleranceModifier_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetModifier\(ComWrapper<IScadIpcToleranceFrameParameters\>, TScadApiToleranceModifier, out TResultStatus\)

```csharp
public static void TrySetModifier(this ComWrapper<IScadIpcToleranceFrameParameters> source, TScadApiToleranceModifier value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [TScadApiToleranceModifier](SCADAPI.Model.TScadApiToleranceModifier.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TrySetTipX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetTipX\(ComWrapper<IScadIpcToleranceFrameParameters\>, double, out TResultStatus\)

```csharp
public static void TrySetTipX(this ComWrapper<IScadIpcToleranceFrameParameters> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TrySetTipY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetTipY\(ComWrapper<IScadIpcToleranceFrameParameters\>, double, out TResultStatus\)

```csharp
public static void TrySetTipY(this ComWrapper<IScadIpcToleranceFrameParameters> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameParametersHelper_TrySetTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrameParameters__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetTolerance\(ComWrapper<IScadIpcToleranceFrameParameters\>, string, out TResultStatus\)

```csharp
public static void TrySetTolerance(this ComWrapper<IScadIpcToleranceFrameParameters> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrameParameters](SCADIPC.Model.IScadIpcToleranceFrameParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

