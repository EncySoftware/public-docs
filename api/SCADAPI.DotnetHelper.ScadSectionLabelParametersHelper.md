# <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper"></a> Class ScadSectionLabelParametersHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Detached creation parameters; validation occurs at AddSectionLabel.

```csharp
public static class ScadSectionLabelParametersHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadSectionLabelParametersHelper](SCADAPI.DotnetHelper.ScadSectionLabelParametersHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_GetBold_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__"></a> GetBold\(ComWrapper<IScadApiSectionLabelParameters\>\)

Bold of the native annotation. Coordinates are local plane model units.

```csharp
public static bool GetBold(this ComWrapper<IScadApiSectionLabelParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_GetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__"></a> GetFontFace\(ComWrapper<IScadApiSectionLabelParameters\>\)

FontFace of the native annotation. Coordinates are local plane model units.

```csharp
public static string GetFontFace(this ComWrapper<IScadApiSectionLabelParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_GetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__"></a> GetFontSize\(ComWrapper<IScadApiSectionLabelParameters\>\)

Font size in model units, 1e-4..1e4, stored at Single precision.

```csharp
public static double GetFontSize(this ComWrapper<IScadApiSectionLabelParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_GetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__"></a> GetItalic\(ComWrapper<IScadApiSectionLabelParameters\>\)

Italic of the native annotation. Coordinates are local plane model units.

```csharp
public static bool GetItalic(this ComWrapper<IScadApiSectionLabelParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_GetKind_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__"></a> GetKind\(ComWrapper<IScadApiSectionLabelParameters\>\)

Native cut line, view arrow or detail callout kind. Use SetKind to change a live section.

```csharp
public static TScadApiSectionKind GetKind(this ComWrapper<IScadApiSectionLabelParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

#### Returns

 [TScadApiSectionKind](SCADAPI.Model.TScadApiSectionKind.md)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_GetLetter_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__"></a> GetLetter\(ComWrapper<IScadApiSectionLabelParameters\>\)

Letter of the native annotation. Coordinates are local plane model units.

```csharp
public static string GetLetter(this ComWrapper<IScadApiSectionLabelParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_GetPrefix_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__"></a> GetPrefix\(ComWrapper<IScadApiSectionLabelParameters\>\)

Prefix of the native annotation. Coordinates are local plane model units.

```csharp
public static string GetPrefix(this ComWrapper<IScadApiSectionLabelParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_GetRotation_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__"></a> GetRotation\(ComWrapper<IScadApiSectionLabelParameters\>\)

Rotation of the native annotation. Coordinates are local plane model units.

```csharp
public static TScadApiSectionRotation GetRotation(this ComWrapper<IScadApiSectionLabelParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

#### Returns

 [TScadApiSectionRotation](SCADAPI.Model.TScadApiSectionRotation.md)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_GetRotationAngle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__"></a> GetRotationAngle\(ComWrapper<IScadApiSectionLabelParameters\>\)

Native displayed rotation-angle text; this is a label, not a geometric rotation.

```csharp
public static string GetRotationAngle(this ComWrapper<IScadApiSectionLabelParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_GetScale_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__"></a> GetScale\(ComWrapper<IScadApiSectionLabelParameters\>\)

Native displayed scale text such as 2:1; does not scale drawing geometry.

```csharp
public static string GetScale(this ComWrapper<IScadApiSectionLabelParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_GetSuffix_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__"></a> GetSuffix\(ComWrapper<IScadApiSectionLabelParameters\>\)

Suffix of the native annotation. Coordinates are local plane model units.

```csharp
public static string GetSuffix(this ComWrapper<IScadApiSectionLabelParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_GetX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__"></a> GetX\(ComWrapper<IScadApiSectionLabelParameters\>\)

X of the native annotation. Coordinates are local plane model units.

```csharp
public static double GetX(this ComWrapper<IScadApiSectionLabelParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_GetY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__"></a> GetY\(ComWrapper<IScadApiSectionLabelParameters\>\)

Y of the native annotation. Coordinates are local plane model units.

```csharp
public static double GetY(this ComWrapper<IScadApiSectionLabelParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_SetBold_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__System_Boolean_"></a> SetBold\(ComWrapper<IScadApiSectionLabelParameters\>, bool\)

Set Bold through its COM property; errors are COM exceptions.

```csharp
public static void SetBold(this ComWrapper<IScadApiSectionLabelParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_SetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__System_String_"></a> SetFontFace\(ComWrapper<IScadApiSectionLabelParameters\>, string\)

Set FontFace through its COM property; errors are COM exceptions.

```csharp
public static void SetFontFace(this ComWrapper<IScadApiSectionLabelParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_SetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__System_Double_"></a> SetFontSize\(ComWrapper<IScadApiSectionLabelParameters\>, double\)

Set FontSize through its COM property; errors are COM exceptions.

```csharp
public static void SetFontSize(this ComWrapper<IScadApiSectionLabelParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_SetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__System_Boolean_"></a> SetItalic\(ComWrapper<IScadApiSectionLabelParameters\>, bool\)

Set Italic through its COM property; errors are COM exceptions.

```csharp
public static void SetItalic(this ComWrapper<IScadApiSectionLabelParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_SetKind_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__SCADAPI_Model_TScadApiSectionKind_"></a> SetKind\(ComWrapper<IScadApiSectionLabelParameters\>, TScadApiSectionKind\)

Set Kind through its COM property; errors are COM exceptions.

```csharp
public static void SetKind(this ComWrapper<IScadApiSectionLabelParameters> source, TScadApiSectionKind value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

`value` [TScadApiSectionKind](SCADAPI.Model.TScadApiSectionKind.md)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_SetLetter_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__System_String_"></a> SetLetter\(ComWrapper<IScadApiSectionLabelParameters\>, string\)

Set Letter through its COM property; errors are COM exceptions.

```csharp
public static void SetLetter(this ComWrapper<IScadApiSectionLabelParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_SetPrefix_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__System_String_"></a> SetPrefix\(ComWrapper<IScadApiSectionLabelParameters\>, string\)

Set Prefix through its COM property; errors are COM exceptions.

```csharp
public static void SetPrefix(this ComWrapper<IScadApiSectionLabelParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_SetRotation_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__SCADAPI_Model_TScadApiSectionRotation_"></a> SetRotation\(ComWrapper<IScadApiSectionLabelParameters\>, TScadApiSectionRotation\)

Set Rotation through its COM property; errors are COM exceptions.

```csharp
public static void SetRotation(this ComWrapper<IScadApiSectionLabelParameters> source, TScadApiSectionRotation value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

`value` [TScadApiSectionRotation](SCADAPI.Model.TScadApiSectionRotation.md)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_SetRotationAngle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__System_String_"></a> SetRotationAngle\(ComWrapper<IScadApiSectionLabelParameters\>, string\)

Set RotationAngle through its COM property; errors are COM exceptions.

```csharp
public static void SetRotationAngle(this ComWrapper<IScadApiSectionLabelParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_SetScale_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__System_String_"></a> SetScale\(ComWrapper<IScadApiSectionLabelParameters\>, string\)

Set Scale through its COM property; errors are COM exceptions.

```csharp
public static void SetScale(this ComWrapper<IScadApiSectionLabelParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_SetSuffix_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__System_String_"></a> SetSuffix\(ComWrapper<IScadApiSectionLabelParameters\>, string\)

Set Suffix through its COM property; errors are COM exceptions.

```csharp
public static void SetSuffix(this ComWrapper<IScadApiSectionLabelParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_SetX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__System_Double_"></a> SetX\(ComWrapper<IScadApiSectionLabelParameters\>, double\)

Set X through its COM property; errors are COM exceptions.

```csharp
public static void SetX(this ComWrapper<IScadApiSectionLabelParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelParametersHelper_SetY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabelParameters__System_Double_"></a> SetY\(ComWrapper<IScadApiSectionLabelParameters\>, double\)

Set Y through its COM property; errors are COM exceptions.

```csharp
public static void SetY(this ComWrapper<IScadApiSectionLabelParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabelParameters](SCADAPI.Model.IScadApiSectionLabelParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

