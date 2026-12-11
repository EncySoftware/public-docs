# <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper"></a> Class ScadToleranceFrameParametersHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Detached ToleranceFrame creation data; changes never edit a drawing or create Undo steps.

```csharp
public static class ScadToleranceFrameParametersHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadToleranceFrameParametersHelper](SCADAPI.DotnetHelper.ScadToleranceFrameParametersHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_GetBold_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__"></a> GetBold\(ComWrapper<IScadApiToleranceFrameParameters\>\)

Native bold font flag.

```csharp
public static bool GetBold(this ComWrapper<IScadApiToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_GetCharacteristic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__"></a> GetCharacteristic\(ComWrapper<IScadApiToleranceFrameParameters\>\)

Native Characteristic setting.

```csharp
public static TScadApiToleranceCharacteristic GetCharacteristic(this ComWrapper<IScadApiToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

#### Returns

 [TScadApiToleranceCharacteristic](SCADAPI.Model.TScadApiToleranceCharacteristic.md)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_GetDatum1_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__"></a> GetDatum1\(ComWrapper<IScadApiToleranceFrameParameters\>\)

Native Datum1 setting.

```csharp
public static string GetDatum1(this ComWrapper<IScadApiToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_GetDatum2_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__"></a> GetDatum2\(ComWrapper<IScadApiToleranceFrameParameters\>\)

Native Datum2 setting.

```csharp
public static string GetDatum2(this ComWrapper<IScadApiToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_GetDatum3_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__"></a> GetDatum3\(ComWrapper<IScadApiToleranceFrameParameters\>\)

Native Datum3 setting.

```csharp
public static string GetDatum3(this ComWrapper<IScadApiToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_GetDiameterZone_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__"></a> GetDiameterZone\(ComWrapper<IScadApiToleranceFrameParameters\>\)

Native DiameterZone setting.

```csharp
public static bool GetDiameterZone(this ComWrapper<IScadApiToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_GetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__"></a> GetFontFace\(ComWrapper<IScadApiToleranceFrameParameters\>\)

Font face, 1..255 characters without NUL.

```csharp
public static string GetFontFace(this ComWrapper<IScadApiToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_GetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__"></a> GetFontSize\(ComWrapper<IScadApiToleranceFrameParameters\>\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static double GetFontSize(this ComWrapper<IScadApiToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_GetFrameX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__"></a> GetFrameX\(ComWrapper<IScadApiToleranceFrameParameters\>\)

Native FrameX coordinate in local plane model units.

```csharp
public static double GetFrameX(this ComWrapper<IScadApiToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_GetFrameY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__"></a> GetFrameY\(ComWrapper<IScadApiToleranceFrameParameters\>\)

Native FrameY coordinate in local plane model units.

```csharp
public static double GetFrameY(this ComWrapper<IScadApiToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_GetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__"></a> GetItalic\(ComWrapper<IScadApiToleranceFrameParameters\>\)

Native italic font flag.

```csharp
public static bool GetItalic(this ComWrapper<IScadApiToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_GetModifier_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__"></a> GetModifier\(ComWrapper<IScadApiToleranceFrameParameters\>\)

Native Modifier setting.

```csharp
public static TScadApiToleranceModifier GetModifier(this ComWrapper<IScadApiToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

#### Returns

 [TScadApiToleranceModifier](SCADAPI.Model.TScadApiToleranceModifier.md)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_GetTipX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__"></a> GetTipX\(ComWrapper<IScadApiToleranceFrameParameters\>\)

Native TipX coordinate in local plane model units.

```csharp
public static double GetTipX(this ComWrapper<IScadApiToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_GetTipY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__"></a> GetTipY\(ComWrapper<IScadApiToleranceFrameParameters\>\)

Native TipY coordinate in local plane model units.

```csharp
public static double GetTipY(this ComWrapper<IScadApiToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_GetTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__"></a> GetTolerance\(ComWrapper<IScadApiToleranceFrameParameters\>\)

Native Tolerance setting.

```csharp
public static string GetTolerance(this ComWrapper<IScadApiToleranceFrameParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_SetBold_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__System_Boolean_"></a> SetBold\(ComWrapper<IScadApiToleranceFrameParameters\>, bool\)

Set Bold in the detached buffer. Native validation occurs at AddToleranceFrame.

```csharp
public static void SetBold(this ComWrapper<IScadApiToleranceFrameParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_SetCharacteristic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__SCADAPI_Model_TScadApiToleranceCharacteristic_"></a> SetCharacteristic\(ComWrapper<IScadApiToleranceFrameParameters\>, TScadApiToleranceCharacteristic\)

Set Characteristic in the detached buffer. Native validation occurs at AddToleranceFrame.

```csharp
public static void SetCharacteristic(this ComWrapper<IScadApiToleranceFrameParameters> source, TScadApiToleranceCharacteristic value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

`value` [TScadApiToleranceCharacteristic](SCADAPI.Model.TScadApiToleranceCharacteristic.md)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_SetDatum1_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__System_String_"></a> SetDatum1\(ComWrapper<IScadApiToleranceFrameParameters\>, string\)

Set Datum1 in the detached buffer. Native validation occurs at AddToleranceFrame.

```csharp
public static void SetDatum1(this ComWrapper<IScadApiToleranceFrameParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_SetDatum2_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__System_String_"></a> SetDatum2\(ComWrapper<IScadApiToleranceFrameParameters\>, string\)

Set Datum2 in the detached buffer. Native validation occurs at AddToleranceFrame.

```csharp
public static void SetDatum2(this ComWrapper<IScadApiToleranceFrameParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_SetDatum3_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__System_String_"></a> SetDatum3\(ComWrapper<IScadApiToleranceFrameParameters\>, string\)

Set Datum3 in the detached buffer. Native validation occurs at AddToleranceFrame.

```csharp
public static void SetDatum3(this ComWrapper<IScadApiToleranceFrameParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_SetDiameterZone_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__System_Boolean_"></a> SetDiameterZone\(ComWrapper<IScadApiToleranceFrameParameters\>, bool\)

Set DiameterZone in the detached buffer. Native validation occurs at AddToleranceFrame.

```csharp
public static void SetDiameterZone(this ComWrapper<IScadApiToleranceFrameParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_SetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__System_String_"></a> SetFontFace\(ComWrapper<IScadApiToleranceFrameParameters\>, string\)

Set FontFace in the detached buffer. Native validation occurs at AddToleranceFrame.

```csharp
public static void SetFontFace(this ComWrapper<IScadApiToleranceFrameParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_SetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__System_Double_"></a> SetFontSize\(ComWrapper<IScadApiToleranceFrameParameters\>, double\)

Set FontSize in the detached buffer. Native validation occurs at AddToleranceFrame.

```csharp
public static void SetFontSize(this ComWrapper<IScadApiToleranceFrameParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_SetFrameX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__System_Double_"></a> SetFrameX\(ComWrapper<IScadApiToleranceFrameParameters\>, double\)

Set FrameX in the detached buffer. Native validation occurs at AddToleranceFrame.

```csharp
public static void SetFrameX(this ComWrapper<IScadApiToleranceFrameParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_SetFrameY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__System_Double_"></a> SetFrameY\(ComWrapper<IScadApiToleranceFrameParameters\>, double\)

Set FrameY in the detached buffer. Native validation occurs at AddToleranceFrame.

```csharp
public static void SetFrameY(this ComWrapper<IScadApiToleranceFrameParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_SetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__System_Boolean_"></a> SetItalic\(ComWrapper<IScadApiToleranceFrameParameters\>, bool\)

Set Italic in the detached buffer. Native validation occurs at AddToleranceFrame.

```csharp
public static void SetItalic(this ComWrapper<IScadApiToleranceFrameParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_SetModifier_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__SCADAPI_Model_TScadApiToleranceModifier_"></a> SetModifier\(ComWrapper<IScadApiToleranceFrameParameters\>, TScadApiToleranceModifier\)

Set Modifier in the detached buffer. Native validation occurs at AddToleranceFrame.

```csharp
public static void SetModifier(this ComWrapper<IScadApiToleranceFrameParameters> source, TScadApiToleranceModifier value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

`value` [TScadApiToleranceModifier](SCADAPI.Model.TScadApiToleranceModifier.md)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_SetTipX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__System_Double_"></a> SetTipX\(ComWrapper<IScadApiToleranceFrameParameters\>, double\)

Set TipX in the detached buffer. Native validation occurs at AddToleranceFrame.

```csharp
public static void SetTipX(this ComWrapper<IScadApiToleranceFrameParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_SetTipY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__System_Double_"></a> SetTipY\(ComWrapper<IScadApiToleranceFrameParameters\>, double\)

Set TipY in the detached buffer. Native validation occurs at AddToleranceFrame.

```csharp
public static void SetTipY(this ComWrapper<IScadApiToleranceFrameParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadToleranceFrameParametersHelper_SetTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiToleranceFrameParameters__System_String_"></a> SetTolerance\(ComWrapper<IScadApiToleranceFrameParameters\>, string\)

Set Tolerance in the detached buffer. Native validation occurs at AddToleranceFrame.

```csharp
public static void SetTolerance(this ComWrapper<IScadApiToleranceFrameParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiToleranceFrameParameters](SCADAPI.Model.IScadApiToleranceFrameParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

