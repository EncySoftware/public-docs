# <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper"></a> Class ScadSectionLabelHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Native SectionLabel annotation; call on the main thread and dispose object wrappers.

```csharp
public static class ScadSectionLabelHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadSectionLabelHelper](SCADAPI.DotnetHelper.ScadSectionLabelHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_GetBold_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__"></a> GetBold\(ComWrapper<IScadApiSectionLabel\>\)

Bold of the native annotation. Coordinates are local plane model units.

```csharp
public static bool GetBold(this ComWrapper<IScadApiSectionLabel> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_GetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__"></a> GetFontFace\(ComWrapper<IScadApiSectionLabel\>\)

FontFace of the native annotation. Coordinates are local plane model units.

```csharp
public static string GetFontFace(this ComWrapper<IScadApiSectionLabel> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_GetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__"></a> GetFontSize\(ComWrapper<IScadApiSectionLabel\>\)

Font size in model units, 1e-4..1e4, stored at Single precision.

```csharp
public static double GetFontSize(this ComWrapper<IScadApiSectionLabel> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_GetId_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__"></a> GetId\(ComWrapper<IScadApiSectionLabel\>\)

Id of the native annotation. Coordinates are local plane model units.

```csharp
public static long GetId(this ComWrapper<IScadApiSectionLabel> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_GetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__"></a> GetItalic\(ComWrapper<IScadApiSectionLabel\>\)

Italic of the native annotation. Coordinates are local plane model units.

```csharp
public static bool GetItalic(this ComWrapper<IScadApiSectionLabel> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_GetKind_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__"></a> GetKind\(ComWrapper<IScadApiSectionLabel\>\)

Native cut line, view arrow or detail callout kind. Use SetKind to change a live section.

```csharp
public static TScadApiSectionKind GetKind(this ComWrapper<IScadApiSectionLabel> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

#### Returns

 [TScadApiSectionKind](SCADAPI.Model.TScadApiSectionKind.md)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_GetLetter_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__"></a> GetLetter\(ComWrapper<IScadApiSectionLabel\>\)

Letter of the native annotation. Coordinates are local plane model units.

```csharp
public static string GetLetter(this ComWrapper<IScadApiSectionLabel> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_GetPrefix_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__"></a> GetPrefix\(ComWrapper<IScadApiSectionLabel\>\)

Prefix of the native annotation. Coordinates are local plane model units.

```csharp
public static string GetPrefix(this ComWrapper<IScadApiSectionLabel> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_GetRotation_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__"></a> GetRotation\(ComWrapper<IScadApiSectionLabel\>\)

Rotation of the native annotation. Coordinates are local plane model units.

```csharp
public static TScadApiSectionRotation GetRotation(this ComWrapper<IScadApiSectionLabel> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

#### Returns

 [TScadApiSectionRotation](SCADAPI.Model.TScadApiSectionRotation.md)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_GetRotationAngle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__"></a> GetRotationAngle\(ComWrapper<IScadApiSectionLabel\>\)

Native displayed rotation-angle text; this is a label, not a geometric rotation.

```csharp
public static string GetRotationAngle(this ComWrapper<IScadApiSectionLabel> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_GetScale_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__"></a> GetScale\(ComWrapper<IScadApiSectionLabel\>\)

Native displayed scale text such as 2:1; does not scale drawing geometry.

```csharp
public static string GetScale(this ComWrapper<IScadApiSectionLabel> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_GetSuffix_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__"></a> GetSuffix\(ComWrapper<IScadApiSectionLabel\>\)

Suffix of the native annotation. Coordinates are local plane model units.

```csharp
public static string GetSuffix(this ComWrapper<IScadApiSectionLabel> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_GetX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__"></a> GetX\(ComWrapper<IScadApiSectionLabel\>\)

X of the native annotation. Coordinates are local plane model units.

```csharp
public static double GetX(this ComWrapper<IScadApiSectionLabel> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_GetY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__"></a> GetY\(ComWrapper<IScadApiSectionLabel\>\)

Y of the native annotation. Coordinates are local plane model units.

```csharp
public static double GetY(this ComWrapper<IScadApiSectionLabel> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_SetBold_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__System_Boolean_"></a> SetBold\(ComWrapper<IScadApiSectionLabel\>, bool\)

Set Bold through its COM property; errors are COM exceptions.

```csharp
public static void SetBold(this ComWrapper<IScadApiSectionLabel> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_SetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__System_String_"></a> SetFontFace\(ComWrapper<IScadApiSectionLabel\>, string\)

Set FontFace through its COM property; errors are COM exceptions.

```csharp
public static void SetFontFace(this ComWrapper<IScadApiSectionLabel> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_SetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__System_Double_"></a> SetFontSize\(ComWrapper<IScadApiSectionLabel\>, double\)

Set FontSize through its COM property; errors are COM exceptions.

```csharp
public static void SetFontSize(this ComWrapper<IScadApiSectionLabel> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_SetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__System_Boolean_"></a> SetItalic\(ComWrapper<IScadApiSectionLabel\>, bool\)

Set Italic through its COM property; errors are COM exceptions.

```csharp
public static void SetItalic(this ComWrapper<IScadApiSectionLabel> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_SetKind_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__SCADAPI_Model_TScadApiSectionKind_"></a> SetKind\(ComWrapper<IScadApiSectionLabel\>, TScadApiSectionKind\)

Set Kind through its COM property; errors are COM exceptions.

```csharp
public static void SetKind(this ComWrapper<IScadApiSectionLabel> source, TScadApiSectionKind value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

`value` [TScadApiSectionKind](SCADAPI.Model.TScadApiSectionKind.md)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_SetLetter_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__System_String_"></a> SetLetter\(ComWrapper<IScadApiSectionLabel\>, string\)

Set Letter through its COM property; errors are COM exceptions.

```csharp
public static void SetLetter(this ComWrapper<IScadApiSectionLabel> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_SetPrefix_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__System_String_"></a> SetPrefix\(ComWrapper<IScadApiSectionLabel\>, string\)

Set Prefix through its COM property; errors are COM exceptions.

```csharp
public static void SetPrefix(this ComWrapper<IScadApiSectionLabel> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_SetRotation_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__SCADAPI_Model_TScadApiSectionRotation_"></a> SetRotation\(ComWrapper<IScadApiSectionLabel\>, TScadApiSectionRotation\)

Set Rotation through its COM property; errors are COM exceptions.

```csharp
public static void SetRotation(this ComWrapper<IScadApiSectionLabel> source, TScadApiSectionRotation value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

`value` [TScadApiSectionRotation](SCADAPI.Model.TScadApiSectionRotation.md)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_SetRotationAngle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__System_String_"></a> SetRotationAngle\(ComWrapper<IScadApiSectionLabel\>, string\)

Set RotationAngle through its COM property; errors are COM exceptions.

```csharp
public static void SetRotationAngle(this ComWrapper<IScadApiSectionLabel> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_SetScale_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__System_String_"></a> SetScale\(ComWrapper<IScadApiSectionLabel\>, string\)

Set Scale through its COM property; errors are COM exceptions.

```csharp
public static void SetScale(this ComWrapper<IScadApiSectionLabel> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_SetSuffix_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__System_String_"></a> SetSuffix\(ComWrapper<IScadApiSectionLabel\>, string\)

Set Suffix through its COM property; errors are COM exceptions.

```csharp
public static void SetSuffix(this ComWrapper<IScadApiSectionLabel> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_SetX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__System_Double_"></a> SetX\(ComWrapper<IScadApiSectionLabel\>, double\)

Set X through its COM property; errors are COM exceptions.

```csharp
public static void SetX(this ComWrapper<IScadApiSectionLabel> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionLabelHelper_SetY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionLabel__System_Double_"></a> SetY\(ComWrapper<IScadApiSectionLabel\>, double\)

Set Y through its COM property; errors are COM exceptions.

```csharp
public static void SetY(this ComWrapper<IScadApiSectionLabel> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionLabel](SCADAPI.Model.IScadApiSectionLabel.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

