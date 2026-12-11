# <a id="SCADAPI_DotnetHelper_ScadTextParametersHelper"></a> Class ScadTextParametersHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Detached Text creation data; changes never edit a drawing or create Undo steps.

```csharp
public static class ScadTextParametersHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadTextParametersHelper](SCADAPI.DotnetHelper.ScadTextParametersHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadTextParametersHelper_GetAlignment_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTextParameters__"></a> GetAlignment\(ComWrapper<IScadApiTextParameters\>\)

Native horizontal text alignment.

```csharp
public static TScadApiTextAlignment GetAlignment(this ComWrapper<IScadApiTextParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)\>

#### Returns

 [TScadApiTextAlignment](SCADAPI.Model.TScadApiTextAlignment.md)

### <a id="SCADAPI_DotnetHelper_ScadTextParametersHelper_GetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTextParameters__"></a> GetAngle\(ComWrapper<IScadApiTextParameters\>\)

Native angle in radians in the local plane.

```csharp
public static double GetAngle(this ComWrapper<IScadApiTextParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTextParametersHelper_GetBold_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTextParameters__"></a> GetBold\(ComWrapper<IScadApiTextParameters\>\)

Native bold font flag.

```csharp
public static bool GetBold(this ComWrapper<IScadApiTextParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadTextParametersHelper_GetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTextParameters__"></a> GetFontFace\(ComWrapper<IScadApiTextParameters\>\)

Font face, 1..255 characters without NUL.

```csharp
public static string GetFontFace(this ComWrapper<IScadApiTextParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadTextParametersHelper_GetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTextParameters__"></a> GetFontSize\(ComWrapper<IScadApiTextParameters\>\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static double GetFontSize(this ComWrapper<IScadApiTextParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTextParametersHelper_GetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTextParameters__"></a> GetItalic\(ComWrapper<IScadApiTextParameters\>\)

Native italic font flag.

```csharp
public static bool GetItalic(this ComWrapper<IScadApiTextParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadTextParametersHelper_GetRenderMode_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTextParameters__"></a> GetRenderMode\(ComWrapper<IScadApiTextParameters\>\)

Filled or outline glyph rendering; the reserved stroked mode is read-only.

```csharp
public static TScadApiTextRenderMode GetRenderMode(this ComWrapper<IScadApiTextParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)\>

#### Returns

 [TScadApiTextRenderMode](SCADAPI.Model.TScadApiTextRenderMode.md)

### <a id="SCADAPI_DotnetHelper_ScadTextParametersHelper_GetText_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTextParameters__"></a> GetText\(ComWrapper<IScadApiTextParameters\>\)

Native text content without NUL.

```csharp
public static string GetText(this ComWrapper<IScadApiTextParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadTextParametersHelper_GetX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTextParameters__"></a> GetX\(ComWrapper<IScadApiTextParameters\>\)

Native X coordinate in local plane model units.

```csharp
public static double GetX(this ComWrapper<IScadApiTextParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTextParametersHelper_GetY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTextParameters__"></a> GetY\(ComWrapper<IScadApiTextParameters\>\)

Native Y coordinate in local plane model units.

```csharp
public static double GetY(this ComWrapper<IScadApiTextParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTextParametersHelper_SetAlignment_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTextParameters__SCADAPI_Model_TScadApiTextAlignment_"></a> SetAlignment\(ComWrapper<IScadApiTextParameters\>, TScadApiTextAlignment\)

Set Alignment in the detached buffer. Native validation occurs at AddText.

```csharp
public static void SetAlignment(this ComWrapper<IScadApiTextParameters> source, TScadApiTextAlignment value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)\>

`value` [TScadApiTextAlignment](SCADAPI.Model.TScadApiTextAlignment.md)

### <a id="SCADAPI_DotnetHelper_ScadTextParametersHelper_SetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTextParameters__System_Double_"></a> SetAngle\(ComWrapper<IScadApiTextParameters\>, double\)

Set Angle in the detached buffer. Native validation occurs at AddText.

```csharp
public static void SetAngle(this ComWrapper<IScadApiTextParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTextParametersHelper_SetBold_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTextParameters__System_Boolean_"></a> SetBold\(ComWrapper<IScadApiTextParameters\>, bool\)

Set Bold in the detached buffer. Native validation occurs at AddText.

```csharp
public static void SetBold(this ComWrapper<IScadApiTextParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadTextParametersHelper_SetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTextParameters__System_String_"></a> SetFontFace\(ComWrapper<IScadApiTextParameters\>, string\)

Set FontFace in the detached buffer. Native validation occurs at AddText.

```csharp
public static void SetFontFace(this ComWrapper<IScadApiTextParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadTextParametersHelper_SetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTextParameters__System_Double_"></a> SetFontSize\(ComWrapper<IScadApiTextParameters\>, double\)

Set FontSize in the detached buffer. Native validation occurs at AddText.

```csharp
public static void SetFontSize(this ComWrapper<IScadApiTextParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTextParametersHelper_SetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTextParameters__System_Boolean_"></a> SetItalic\(ComWrapper<IScadApiTextParameters\>, bool\)

Set Italic in the detached buffer. Native validation occurs at AddText.

```csharp
public static void SetItalic(this ComWrapper<IScadApiTextParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadTextParametersHelper_SetRenderMode_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTextParameters__SCADAPI_Model_TScadApiTextRenderMode_"></a> SetRenderMode\(ComWrapper<IScadApiTextParameters\>, TScadApiTextRenderMode\)

Set RenderMode in the detached buffer. Native validation occurs at AddText.

```csharp
public static void SetRenderMode(this ComWrapper<IScadApiTextParameters> source, TScadApiTextRenderMode value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)\>

`value` [TScadApiTextRenderMode](SCADAPI.Model.TScadApiTextRenderMode.md)

### <a id="SCADAPI_DotnetHelper_ScadTextParametersHelper_SetText_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTextParameters__System_String_"></a> SetText\(ComWrapper<IScadApiTextParameters\>, string\)

Set Text in the detached buffer. Native validation occurs at AddText.

```csharp
public static void SetText(this ComWrapper<IScadApiTextParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadTextParametersHelper_SetX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTextParameters__System_Double_"></a> SetX\(ComWrapper<IScadApiTextParameters\>, double\)

Set X in the detached buffer. Native validation occurs at AddText.

```csharp
public static void SetX(this ComWrapper<IScadApiTextParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTextParametersHelper_SetY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTextParameters__System_Double_"></a> SetY\(ComWrapper<IScadApiTextParameters\>, double\)

Set Y in the detached buffer. Native validation occurs at AddText.

```csharp
public static void SetY(this ComWrapper<IScadApiTextParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTextParameters](SCADAPI.Model.IScadApiTextParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

