# <a id="SCADAPI_DotnetHelper_ScadLeaderParametersHelper"></a> Class ScadLeaderParametersHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Detached Leader creation data; changes never edit a drawing or create Undo steps.

```csharp
public static class ScadLeaderParametersHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadLeaderParametersHelper](SCADAPI.DotnetHelper.ScadLeaderParametersHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadLeaderParametersHelper_GetBold_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__"></a> GetBold\(ComWrapper<IScadApiLeaderParameters\>\)

Native bold font flag.

```csharp
public static bool GetBold(this ComWrapper<IScadApiLeaderParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadLeaderParametersHelper_GetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__"></a> GetFontFace\(ComWrapper<IScadApiLeaderParameters\>\)

Font face, 1..255 characters without NUL.

```csharp
public static string GetFontFace(this ComWrapper<IScadApiLeaderParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadLeaderParametersHelper_GetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__"></a> GetFontSize\(ComWrapper<IScadApiLeaderParameters\>\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static double GetFontSize(this ComWrapper<IScadApiLeaderParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadLeaderParametersHelper_GetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__"></a> GetItalic\(ComWrapper<IScadApiLeaderParameters\>\)

Native italic font flag.

```csharp
public static bool GetItalic(this ComWrapper<IScadApiLeaderParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadLeaderParametersHelper_GetKneeX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__"></a> GetKneeX\(ComWrapper<IScadApiLeaderParameters\>\)

Native KneeX coordinate in local plane model units.

```csharp
public static double GetKneeX(this ComWrapper<IScadApiLeaderParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadLeaderParametersHelper_GetKneeY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__"></a> GetKneeY\(ComWrapper<IScadApiLeaderParameters\>\)

Native KneeY coordinate in local plane model units.

```csharp
public static double GetKneeY(this ComWrapper<IScadApiLeaderParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadLeaderParametersHelper_GetPosition_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__"></a> GetPosition\(ComWrapper<IScadApiLeaderParameters\>\)

Native Position setting.

```csharp
public static TScadApiLeaderPosition GetPosition(this ComWrapper<IScadApiLeaderParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

#### Returns

 [TScadApiLeaderPosition](SCADAPI.Model.TScadApiLeaderPosition.md)

### <a id="SCADAPI_DotnetHelper_ScadLeaderParametersHelper_GetTermination_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__"></a> GetTermination\(ComWrapper<IScadApiLeaderParameters\>\)

Native Termination setting.

```csharp
public static TScadApiLeaderTermination GetTermination(this ComWrapper<IScadApiLeaderParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

#### Returns

 [TScadApiLeaderTermination](SCADAPI.Model.TScadApiLeaderTermination.md)

### <a id="SCADAPI_DotnetHelper_ScadLeaderParametersHelper_GetTextAbove_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__"></a> GetTextAbove\(ComWrapper<IScadApiLeaderParameters\>\)

Native TextAbove setting.

```csharp
public static string GetTextAbove(this ComWrapper<IScadApiLeaderParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadLeaderParametersHelper_GetTextBelow_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__"></a> GetTextBelow\(ComWrapper<IScadApiLeaderParameters\>\)

Native TextBelow setting.

```csharp
public static string GetTextBelow(this ComWrapper<IScadApiLeaderParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadLeaderParametersHelper_GetTipX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__"></a> GetTipX\(ComWrapper<IScadApiLeaderParameters\>\)

Native TipX coordinate in local plane model units.

```csharp
public static double GetTipX(this ComWrapper<IScadApiLeaderParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadLeaderParametersHelper_GetTipY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__"></a> GetTipY\(ComWrapper<IScadApiLeaderParameters\>\)

Native TipY coordinate in local plane model units.

```csharp
public static double GetTipY(this ComWrapper<IScadApiLeaderParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadLeaderParametersHelper_SetBold_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__System_Boolean_"></a> SetBold\(ComWrapper<IScadApiLeaderParameters\>, bool\)

Set Bold in the detached buffer. Native validation occurs at AddLeader.

```csharp
public static void SetBold(this ComWrapper<IScadApiLeaderParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadLeaderParametersHelper_SetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__System_String_"></a> SetFontFace\(ComWrapper<IScadApiLeaderParameters\>, string\)

Set FontFace in the detached buffer. Native validation occurs at AddLeader.

```csharp
public static void SetFontFace(this ComWrapper<IScadApiLeaderParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadLeaderParametersHelper_SetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__System_Double_"></a> SetFontSize\(ComWrapper<IScadApiLeaderParameters\>, double\)

Set FontSize in the detached buffer. Native validation occurs at AddLeader.

```csharp
public static void SetFontSize(this ComWrapper<IScadApiLeaderParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadLeaderParametersHelper_SetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__System_Boolean_"></a> SetItalic\(ComWrapper<IScadApiLeaderParameters\>, bool\)

Set Italic in the detached buffer. Native validation occurs at AddLeader.

```csharp
public static void SetItalic(this ComWrapper<IScadApiLeaderParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadLeaderParametersHelper_SetKneeX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__System_Double_"></a> SetKneeX\(ComWrapper<IScadApiLeaderParameters\>, double\)

Set KneeX in the detached buffer. Native validation occurs at AddLeader.

```csharp
public static void SetKneeX(this ComWrapper<IScadApiLeaderParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadLeaderParametersHelper_SetKneeY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__System_Double_"></a> SetKneeY\(ComWrapper<IScadApiLeaderParameters\>, double\)

Set KneeY in the detached buffer. Native validation occurs at AddLeader.

```csharp
public static void SetKneeY(this ComWrapper<IScadApiLeaderParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadLeaderParametersHelper_SetPosition_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__SCADAPI_Model_TScadApiLeaderPosition_"></a> SetPosition\(ComWrapper<IScadApiLeaderParameters\>, TScadApiLeaderPosition\)

Set Position in the detached buffer. Native validation occurs at AddLeader.

```csharp
public static void SetPosition(this ComWrapper<IScadApiLeaderParameters> source, TScadApiLeaderPosition value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

`value` [TScadApiLeaderPosition](SCADAPI.Model.TScadApiLeaderPosition.md)

### <a id="SCADAPI_DotnetHelper_ScadLeaderParametersHelper_SetTermination_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__SCADAPI_Model_TScadApiLeaderTermination_"></a> SetTermination\(ComWrapper<IScadApiLeaderParameters\>, TScadApiLeaderTermination\)

Set Termination in the detached buffer. Native validation occurs at AddLeader.

```csharp
public static void SetTermination(this ComWrapper<IScadApiLeaderParameters> source, TScadApiLeaderTermination value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

`value` [TScadApiLeaderTermination](SCADAPI.Model.TScadApiLeaderTermination.md)

### <a id="SCADAPI_DotnetHelper_ScadLeaderParametersHelper_SetTextAbove_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__System_String_"></a> SetTextAbove\(ComWrapper<IScadApiLeaderParameters\>, string\)

Set TextAbove in the detached buffer. Native validation occurs at AddLeader.

```csharp
public static void SetTextAbove(this ComWrapper<IScadApiLeaderParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadLeaderParametersHelper_SetTextBelow_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__System_String_"></a> SetTextBelow\(ComWrapper<IScadApiLeaderParameters\>, string\)

Set TextBelow in the detached buffer. Native validation occurs at AddLeader.

```csharp
public static void SetTextBelow(this ComWrapper<IScadApiLeaderParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadLeaderParametersHelper_SetTipX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__System_Double_"></a> SetTipX\(ComWrapper<IScadApiLeaderParameters\>, double\)

Set TipX in the detached buffer. Native validation occurs at AddLeader.

```csharp
public static void SetTipX(this ComWrapper<IScadApiLeaderParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadLeaderParametersHelper_SetTipY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiLeaderParameters__System_Double_"></a> SetTipY\(ComWrapper<IScadApiLeaderParameters\>, double\)

Set TipY in the detached buffer. Native validation occurs at AddLeader.

```csharp
public static void SetTipY(this ComWrapper<IScadApiLeaderParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiLeaderParameters](SCADAPI.Model.IScadApiLeaderParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

