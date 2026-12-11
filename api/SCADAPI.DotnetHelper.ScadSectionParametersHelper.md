# <a id="SCADAPI_DotnetHelper_ScadSectionParametersHelper"></a> Class ScadSectionParametersHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Detached creation parameters; validation occurs at AddSection.

```csharp
public static class ScadSectionParametersHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadSectionParametersHelper](SCADAPI.DotnetHelper.ScadSectionParametersHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadSectionParametersHelper_GetBold_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__"></a> GetBold\(ComWrapper<IScadApiSectionParameters\>\)

Bold of the native annotation. Coordinates are local plane model units.

```csharp
public static bool GetBold(this ComWrapper<IScadApiSectionParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadSectionParametersHelper_GetDetailRadius_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__"></a> GetDetailRadius\(ComWrapper<IScadApiSectionParameters\>\)

Detail circle radius; must exceed 1e-6 for a detail callout.

```csharp
public static double GetDetailRadius(this ComWrapper<IScadApiSectionParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionParametersHelper_GetFlipped_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__"></a> GetFlipped\(ComWrapper<IScadApiSectionParameters\>\)

Flipped of the native annotation. Coordinates are local plane model units.

```csharp
public static bool GetFlipped(this ComWrapper<IScadApiSectionParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadSectionParametersHelper_GetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__"></a> GetFontFace\(ComWrapper<IScadApiSectionParameters\>\)

FontFace of the native annotation. Coordinates are local plane model units.

```csharp
public static string GetFontFace(this ComWrapper<IScadApiSectionParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionParametersHelper_GetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__"></a> GetFontSize\(ComWrapper<IScadApiSectionParameters\>\)

Font size in model units, 1e-4..1e4, stored at Single precision.

```csharp
public static double GetFontSize(this ComWrapper<IScadApiSectionParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionParametersHelper_GetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__"></a> GetItalic\(ComWrapper<IScadApiSectionParameters\>\)

Italic of the native annotation. Coordinates are local plane model units.

```csharp
public static bool GetItalic(this ComWrapper<IScadApiSectionParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadSectionParametersHelper_GetKind_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__"></a> GetKind\(ComWrapper<IScadApiSectionParameters\>\)

Native cut line, view arrow or detail callout kind. Use SetKind to change a live section.

```csharp
public static TScadApiSectionKind GetKind(this ComWrapper<IScadApiSectionParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

#### Returns

 [TScadApiSectionKind](SCADAPI.Model.TScadApiSectionKind.md)

### <a id="SCADAPI_DotnetHelper_ScadSectionParametersHelper_GetLetter_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__"></a> GetLetter\(ComWrapper<IScadApiSectionParameters\>\)

Letter of the native annotation. Coordinates are local plane model units.

```csharp
public static string GetLetter(this ComWrapper<IScadApiSectionParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionParametersHelper_GetX1_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__"></a> GetX1\(ComWrapper<IScadApiSectionParameters\>\)

X1 of the native annotation. Coordinates are local plane model units.

```csharp
public static double GetX1(this ComWrapper<IScadApiSectionParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionParametersHelper_GetX2_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__"></a> GetX2\(ComWrapper<IScadApiSectionParameters\>\)

X2 of the native annotation. Coordinates are local plane model units.

```csharp
public static double GetX2(this ComWrapper<IScadApiSectionParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionParametersHelper_GetY1_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__"></a> GetY1\(ComWrapper<IScadApiSectionParameters\>\)

Y1 of the native annotation. Coordinates are local plane model units.

```csharp
public static double GetY1(this ComWrapper<IScadApiSectionParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionParametersHelper_GetY2_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__"></a> GetY2\(ComWrapper<IScadApiSectionParameters\>\)

Y2 of the native annotation. Coordinates are local plane model units.

```csharp
public static double GetY2(this ComWrapper<IScadApiSectionParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionParametersHelper_SetBold_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__System_Boolean_"></a> SetBold\(ComWrapper<IScadApiSectionParameters\>, bool\)

Set Bold through its COM property; errors are COM exceptions.

```csharp
public static void SetBold(this ComWrapper<IScadApiSectionParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadSectionParametersHelper_SetDetailRadius_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__System_Double_"></a> SetDetailRadius\(ComWrapper<IScadApiSectionParameters\>, double\)

Set DetailRadius through its COM property; errors are COM exceptions.

```csharp
public static void SetDetailRadius(this ComWrapper<IScadApiSectionParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionParametersHelper_SetFlipped_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__System_Boolean_"></a> SetFlipped\(ComWrapper<IScadApiSectionParameters\>, bool\)

Set Flipped through its COM property; errors are COM exceptions.

```csharp
public static void SetFlipped(this ComWrapper<IScadApiSectionParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadSectionParametersHelper_SetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__System_String_"></a> SetFontFace\(ComWrapper<IScadApiSectionParameters\>, string\)

Set FontFace through its COM property; errors are COM exceptions.

```csharp
public static void SetFontFace(this ComWrapper<IScadApiSectionParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionParametersHelper_SetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__System_Double_"></a> SetFontSize\(ComWrapper<IScadApiSectionParameters\>, double\)

Set FontSize through its COM property; errors are COM exceptions.

```csharp
public static void SetFontSize(this ComWrapper<IScadApiSectionParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionParametersHelper_SetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__System_Boolean_"></a> SetItalic\(ComWrapper<IScadApiSectionParameters\>, bool\)

Set Italic through its COM property; errors are COM exceptions.

```csharp
public static void SetItalic(this ComWrapper<IScadApiSectionParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadSectionParametersHelper_SetKind_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__SCADAPI_Model_TScadApiSectionKind_"></a> SetKind\(ComWrapper<IScadApiSectionParameters\>, TScadApiSectionKind\)

Set Kind through its COM property; errors are COM exceptions.

```csharp
public static void SetKind(this ComWrapper<IScadApiSectionParameters> source, TScadApiSectionKind value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

`value` [TScadApiSectionKind](SCADAPI.Model.TScadApiSectionKind.md)

### <a id="SCADAPI_DotnetHelper_ScadSectionParametersHelper_SetLetter_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__System_String_"></a> SetLetter\(ComWrapper<IScadApiSectionParameters\>, string\)

Set Letter through its COM property; errors are COM exceptions.

```csharp
public static void SetLetter(this ComWrapper<IScadApiSectionParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionParametersHelper_SetX1_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__System_Double_"></a> SetX1\(ComWrapper<IScadApiSectionParameters\>, double\)

Set X1 through its COM property; errors are COM exceptions.

```csharp
public static void SetX1(this ComWrapper<IScadApiSectionParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionParametersHelper_SetX2_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__System_Double_"></a> SetX2\(ComWrapper<IScadApiSectionParameters\>, double\)

Set X2 through its COM property; errors are COM exceptions.

```csharp
public static void SetX2(this ComWrapper<IScadApiSectionParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionParametersHelper_SetY1_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__System_Double_"></a> SetY1\(ComWrapper<IScadApiSectionParameters\>, double\)

Set Y1 through its COM property; errors are COM exceptions.

```csharp
public static void SetY1(this ComWrapper<IScadApiSectionParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionParametersHelper_SetY2_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSectionParameters__System_Double_"></a> SetY2\(ComWrapper<IScadApiSectionParameters\>, double\)

Set Y2 through its COM property; errors are COM exceptions.

```csharp
public static void SetY2(this ComWrapper<IScadApiSectionParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSectionParameters](SCADAPI.Model.IScadApiSectionParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

