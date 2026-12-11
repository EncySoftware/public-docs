# <a id="SCADAPI_DotnetHelper_ScadDatumParametersHelper"></a> Class ScadDatumParametersHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Detached Datum creation data; changes never edit a drawing or create Undo steps.

```csharp
public static class ScadDatumParametersHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadDatumParametersHelper](SCADAPI.DotnetHelper.ScadDatumParametersHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadDatumParametersHelper_GetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatumParameters__"></a> GetAngle\(ComWrapper<IScadApiDatumParameters\>\)

Native angle in radians in the local plane.

```csharp
public static double GetAngle(this ComWrapper<IScadApiDatumParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadDatumParametersHelper_GetBaseX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatumParameters__"></a> GetBaseX\(ComWrapper<IScadApiDatumParameters\>\)

Native BaseX coordinate in local plane model units.

```csharp
public static double GetBaseX(this ComWrapper<IScadApiDatumParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadDatumParametersHelper_GetBaseY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatumParameters__"></a> GetBaseY\(ComWrapper<IScadApiDatumParameters\>\)

Native BaseY coordinate in local plane model units.

```csharp
public static double GetBaseY(this ComWrapper<IScadApiDatumParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadDatumParametersHelper_GetBold_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatumParameters__"></a> GetBold\(ComWrapper<IScadApiDatumParameters\>\)

Native bold font flag.

```csharp
public static bool GetBold(this ComWrapper<IScadApiDatumParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadDatumParametersHelper_GetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatumParameters__"></a> GetFontFace\(ComWrapper<IScadApiDatumParameters\>\)

Font face, 1..255 characters without NUL.

```csharp
public static string GetFontFace(this ComWrapper<IScadApiDatumParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadDatumParametersHelper_GetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatumParameters__"></a> GetFontSize\(ComWrapper<IScadApiDatumParameters\>\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static double GetFontSize(this ComWrapper<IScadApiDatumParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadDatumParametersHelper_GetFrameX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatumParameters__"></a> GetFrameX\(ComWrapper<IScadApiDatumParameters\>\)

Native FrameX coordinate in local plane model units.

```csharp
public static double GetFrameX(this ComWrapper<IScadApiDatumParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadDatumParametersHelper_GetFrameY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatumParameters__"></a> GetFrameY\(ComWrapper<IScadApiDatumParameters\>\)

Native FrameY coordinate in local plane model units.

```csharp
public static double GetFrameY(this ComWrapper<IScadApiDatumParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadDatumParametersHelper_GetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatumParameters__"></a> GetItalic\(ComWrapper<IScadApiDatumParameters\>\)

Native italic font flag.

```csharp
public static bool GetItalic(this ComWrapper<IScadApiDatumParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadDatumParametersHelper_GetLetter_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatumParameters__"></a> GetLetter\(ComWrapper<IScadApiDatumParameters\>\)

Native Letter setting.

```csharp
public static string GetLetter(this ComWrapper<IScadApiDatumParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadDatumParametersHelper_GetOtherSide_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatumParameters__"></a> GetOtherSide\(ComWrapper<IScadApiDatumParameters\>\)

Native opposite-side toggle.

```csharp
public static bool GetOtherSide(this ComWrapper<IScadApiDatumParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadDatumParametersHelper_SetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatumParameters__System_Double_"></a> SetAngle\(ComWrapper<IScadApiDatumParameters\>, double\)

Set Angle in the detached buffer. Native validation occurs at AddDatum.

```csharp
public static void SetAngle(this ComWrapper<IScadApiDatumParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadDatumParametersHelper_SetBaseX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatumParameters__System_Double_"></a> SetBaseX\(ComWrapper<IScadApiDatumParameters\>, double\)

Set BaseX in the detached buffer. Native validation occurs at AddDatum.

```csharp
public static void SetBaseX(this ComWrapper<IScadApiDatumParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadDatumParametersHelper_SetBaseY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatumParameters__System_Double_"></a> SetBaseY\(ComWrapper<IScadApiDatumParameters\>, double\)

Set BaseY in the detached buffer. Native validation occurs at AddDatum.

```csharp
public static void SetBaseY(this ComWrapper<IScadApiDatumParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadDatumParametersHelper_SetBold_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatumParameters__System_Boolean_"></a> SetBold\(ComWrapper<IScadApiDatumParameters\>, bool\)

Set Bold in the detached buffer. Native validation occurs at AddDatum.

```csharp
public static void SetBold(this ComWrapper<IScadApiDatumParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadDatumParametersHelper_SetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatumParameters__System_String_"></a> SetFontFace\(ComWrapper<IScadApiDatumParameters\>, string\)

Set FontFace in the detached buffer. Native validation occurs at AddDatum.

```csharp
public static void SetFontFace(this ComWrapper<IScadApiDatumParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadDatumParametersHelper_SetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatumParameters__System_Double_"></a> SetFontSize\(ComWrapper<IScadApiDatumParameters\>, double\)

Set FontSize in the detached buffer. Native validation occurs at AddDatum.

```csharp
public static void SetFontSize(this ComWrapper<IScadApiDatumParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadDatumParametersHelper_SetFrameX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatumParameters__System_Double_"></a> SetFrameX\(ComWrapper<IScadApiDatumParameters\>, double\)

Set FrameX in the detached buffer. Native validation occurs at AddDatum.

```csharp
public static void SetFrameX(this ComWrapper<IScadApiDatumParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadDatumParametersHelper_SetFrameY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatumParameters__System_Double_"></a> SetFrameY\(ComWrapper<IScadApiDatumParameters\>, double\)

Set FrameY in the detached buffer. Native validation occurs at AddDatum.

```csharp
public static void SetFrameY(this ComWrapper<IScadApiDatumParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadDatumParametersHelper_SetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatumParameters__System_Boolean_"></a> SetItalic\(ComWrapper<IScadApiDatumParameters\>, bool\)

Set Italic in the detached buffer. Native validation occurs at AddDatum.

```csharp
public static void SetItalic(this ComWrapper<IScadApiDatumParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadDatumParametersHelper_SetLetter_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatumParameters__System_String_"></a> SetLetter\(ComWrapper<IScadApiDatumParameters\>, string\)

Set Letter in the detached buffer. Native validation occurs at AddDatum.

```csharp
public static void SetLetter(this ComWrapper<IScadApiDatumParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadDatumParametersHelper_SetOtherSide_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatumParameters__System_Boolean_"></a> SetOtherSide\(ComWrapper<IScadApiDatumParameters\>, bool\)

Set OtherSide in the detached buffer. Native validation occurs at AddDatum.

```csharp
public static void SetOtherSide(this ComWrapper<IScadApiDatumParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatumParameters](SCADAPI.Model.IScadApiDatumParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

