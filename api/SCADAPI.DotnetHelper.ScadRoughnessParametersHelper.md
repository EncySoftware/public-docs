# <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper"></a> Class ScadRoughnessParametersHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Detached Roughness creation data; changes never edit a drawing or create Undo steps.

```csharp
public static class ScadRoughnessParametersHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadRoughnessParametersHelper](SCADAPI.DotnetHelper.ScadRoughnessParametersHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_GetAllAround_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__"></a> GetAllAround\(ComWrapper<IScadApiRoughnessParameters\>\)

Native AllAround setting.

```csharp
public static bool GetAllAround(this ComWrapper<IScadApiRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_GetAllowance_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__"></a> GetAllowance\(ComWrapper<IScadApiRoughnessParameters\>\)

Native Allowance setting.

```csharp
public static string GetAllowance(this ComWrapper<IScadApiRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_GetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__"></a> GetAngle\(ComWrapper<IScadApiRoughnessParameters\>\)

Native angle in radians in the local plane.

```csharp
public static double GetAngle(this ComWrapper<IScadApiRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_GetBold_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__"></a> GetBold\(ComWrapper<IScadApiRoughnessParameters\>\)

Native bold font flag.

```csharp
public static bool GetBold(this ComWrapper<IScadApiRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_GetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__"></a> GetFontFace\(ComWrapper<IScadApiRoughnessParameters\>\)

Font face, 1..255 characters without NUL.

```csharp
public static string GetFontFace(this ComWrapper<IScadApiRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_GetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__"></a> GetFontSize\(ComWrapper<IScadApiRoughnessParameters\>\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static double GetFontSize(this ComWrapper<IScadApiRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_GetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__"></a> GetItalic\(ComWrapper<IScadApiRoughnessParameters\>\)

Native italic font flag.

```csharp
public static bool GetItalic(this ComWrapper<IScadApiRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_GetKind_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__"></a> GetKind\(ComWrapper<IScadApiRoughnessParameters\>\)

Native Kind setting.

```csharp
public static TScadApiRoughnessKind GetKind(this ComWrapper<IScadApiRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

#### Returns

 [TScadApiRoughnessKind](SCADAPI.Model.TScadApiRoughnessKind.md)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_GetLay_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__"></a> GetLay\(ComWrapper<IScadApiRoughnessParameters\>\)

Native Lay setting.

```csharp
public static TScadApiRoughnessLay GetLay(this ComWrapper<IScadApiRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

#### Returns

 [TScadApiRoughnessLay](SCADAPI.Model.TScadApiRoughnessLay.md)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_GetMethod_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__"></a> GetMethod\(ComWrapper<IScadApiRoughnessParameters\>\)

Native Method setting.

```csharp
public static string GetMethod(this ComWrapper<IScadApiRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_GetOtherSide_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__"></a> GetOtherSide\(ComWrapper<IScadApiRoughnessParameters\>\)

Native opposite-side toggle.

```csharp
public static bool GetOtherSide(this ComWrapper<IScadApiRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_GetRequirement1_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__"></a> GetRequirement1\(ComWrapper<IScadApiRoughnessParameters\>\)

Native Requirement1 setting.

```csharp
public static string GetRequirement1(this ComWrapper<IScadApiRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_GetRequirement2_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__"></a> GetRequirement2\(ComWrapper<IScadApiRoughnessParameters\>\)

Native Requirement2 setting.

```csharp
public static string GetRequirement2(this ComWrapper<IScadApiRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_GetX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__"></a> GetX\(ComWrapper<IScadApiRoughnessParameters\>\)

Native X coordinate in local plane model units.

```csharp
public static double GetX(this ComWrapper<IScadApiRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_GetY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__"></a> GetY\(ComWrapper<IScadApiRoughnessParameters\>\)

Native Y coordinate in local plane model units.

```csharp
public static double GetY(this ComWrapper<IScadApiRoughnessParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_SetAllAround_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__System_Boolean_"></a> SetAllAround\(ComWrapper<IScadApiRoughnessParameters\>, bool\)

Set AllAround in the detached buffer. Native validation occurs at AddRoughness.

```csharp
public static void SetAllAround(this ComWrapper<IScadApiRoughnessParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_SetAllowance_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__System_String_"></a> SetAllowance\(ComWrapper<IScadApiRoughnessParameters\>, string\)

Set Allowance in the detached buffer. Native validation occurs at AddRoughness.

```csharp
public static void SetAllowance(this ComWrapper<IScadApiRoughnessParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_SetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__System_Double_"></a> SetAngle\(ComWrapper<IScadApiRoughnessParameters\>, double\)

Set Angle in the detached buffer. Native validation occurs at AddRoughness.

```csharp
public static void SetAngle(this ComWrapper<IScadApiRoughnessParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_SetBold_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__System_Boolean_"></a> SetBold\(ComWrapper<IScadApiRoughnessParameters\>, bool\)

Set Bold in the detached buffer. Native validation occurs at AddRoughness.

```csharp
public static void SetBold(this ComWrapper<IScadApiRoughnessParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_SetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__System_String_"></a> SetFontFace\(ComWrapper<IScadApiRoughnessParameters\>, string\)

Set FontFace in the detached buffer. Native validation occurs at AddRoughness.

```csharp
public static void SetFontFace(this ComWrapper<IScadApiRoughnessParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_SetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__System_Double_"></a> SetFontSize\(ComWrapper<IScadApiRoughnessParameters\>, double\)

Set FontSize in the detached buffer. Native validation occurs at AddRoughness.

```csharp
public static void SetFontSize(this ComWrapper<IScadApiRoughnessParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_SetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__System_Boolean_"></a> SetItalic\(ComWrapper<IScadApiRoughnessParameters\>, bool\)

Set Italic in the detached buffer. Native validation occurs at AddRoughness.

```csharp
public static void SetItalic(this ComWrapper<IScadApiRoughnessParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_SetKind_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__SCADAPI_Model_TScadApiRoughnessKind_"></a> SetKind\(ComWrapper<IScadApiRoughnessParameters\>, TScadApiRoughnessKind\)

Set Kind in the detached buffer. Native validation occurs at AddRoughness.

```csharp
public static void SetKind(this ComWrapper<IScadApiRoughnessParameters> source, TScadApiRoughnessKind value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

`value` [TScadApiRoughnessKind](SCADAPI.Model.TScadApiRoughnessKind.md)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_SetLay_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__SCADAPI_Model_TScadApiRoughnessLay_"></a> SetLay\(ComWrapper<IScadApiRoughnessParameters\>, TScadApiRoughnessLay\)

Set Lay in the detached buffer. Native validation occurs at AddRoughness.

```csharp
public static void SetLay(this ComWrapper<IScadApiRoughnessParameters> source, TScadApiRoughnessLay value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

`value` [TScadApiRoughnessLay](SCADAPI.Model.TScadApiRoughnessLay.md)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_SetMethod_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__System_String_"></a> SetMethod\(ComWrapper<IScadApiRoughnessParameters\>, string\)

Set Method in the detached buffer. Native validation occurs at AddRoughness.

```csharp
public static void SetMethod(this ComWrapper<IScadApiRoughnessParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_SetOtherSide_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__System_Boolean_"></a> SetOtherSide\(ComWrapper<IScadApiRoughnessParameters\>, bool\)

Set OtherSide in the detached buffer. Native validation occurs at AddRoughness.

```csharp
public static void SetOtherSide(this ComWrapper<IScadApiRoughnessParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_SetRequirement1_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__System_String_"></a> SetRequirement1\(ComWrapper<IScadApiRoughnessParameters\>, string\)

Set Requirement1 in the detached buffer. Native validation occurs at AddRoughness.

```csharp
public static void SetRequirement1(this ComWrapper<IScadApiRoughnessParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_SetRequirement2_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__System_String_"></a> SetRequirement2\(ComWrapper<IScadApiRoughnessParameters\>, string\)

Set Requirement2 in the detached buffer. Native validation occurs at AddRoughness.

```csharp
public static void SetRequirement2(this ComWrapper<IScadApiRoughnessParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_SetX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__System_Double_"></a> SetX\(ComWrapper<IScadApiRoughnessParameters\>, double\)

Set X in the detached buffer. Native validation occurs at AddRoughness.

```csharp
public static void SetX(this ComWrapper<IScadApiRoughnessParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadRoughnessParametersHelper_SetY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiRoughnessParameters__System_Double_"></a> SetY\(ComWrapper<IScadApiRoughnessParameters\>, double\)

Set Y in the detached buffer. Native validation occurs at AddRoughness.

```csharp
public static void SetY(this ComWrapper<IScadApiRoughnessParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiRoughnessParameters](SCADAPI.Model.IScadApiRoughnessParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

