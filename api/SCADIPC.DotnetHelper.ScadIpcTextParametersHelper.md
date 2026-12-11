# <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper"></a> Class ScadIpcTextParametersHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcTextParametersHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcTextParametersHelper](SCADIPC.DotnetHelper.ScadIpcTextParametersHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_GetAlignment_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__"></a> GetAlignment\(ComWrapper<IScadIpcTextParameters\>\)

Native horizontal text alignment.

```csharp
public static TScadApiTextAlignment GetAlignment(this ComWrapper<IScadIpcTextParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

#### Returns

 [TScadApiTextAlignment](SCADAPI.Model.TScadApiTextAlignment.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_GetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__"></a> GetAngle\(ComWrapper<IScadIpcTextParameters\>\)

Native angle in radians in the local plane.

```csharp
public static double GetAngle(this ComWrapper<IScadIpcTextParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_GetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__"></a> GetBold\(ComWrapper<IScadIpcTextParameters\>\)

Native bold font flag.

```csharp
public static bool GetBold(this ComWrapper<IScadIpcTextParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_GetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__"></a> GetFontFace\(ComWrapper<IScadIpcTextParameters\>\)

Font face, 1..255 characters without NUL.

```csharp
public static string GetFontFace(this ComWrapper<IScadIpcTextParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_GetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__"></a> GetFontSize\(ComWrapper<IScadIpcTextParameters\>\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static double GetFontSize(this ComWrapper<IScadIpcTextParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_GetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__"></a> GetItalic\(ComWrapper<IScadIpcTextParameters\>\)

Native italic font flag.

```csharp
public static bool GetItalic(this ComWrapper<IScadIpcTextParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_GetRenderMode_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__"></a> GetRenderMode\(ComWrapper<IScadIpcTextParameters\>\)

Filled or outline glyph rendering; the reserved stroked mode is read-only.

```csharp
public static TScadApiTextRenderMode GetRenderMode(this ComWrapper<IScadIpcTextParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

#### Returns

 [TScadApiTextRenderMode](SCADAPI.Model.TScadApiTextRenderMode.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_GetText_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__"></a> GetText\(ComWrapper<IScadIpcTextParameters\>\)

Native text content without NUL.

```csharp
public static string GetText(this ComWrapper<IScadIpcTextParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_GetX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__"></a> GetX\(ComWrapper<IScadIpcTextParameters\>\)

Native X coordinate in local plane model units.

```csharp
public static double GetX(this ComWrapper<IScadIpcTextParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_GetY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__"></a> GetY\(ComWrapper<IScadIpcTextParameters\>\)

Native Y coordinate in local plane model units.

```csharp
public static double GetY(this ComWrapper<IScadIpcTextParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_SetAlignment_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__SCADAPI_Model_TScadApiTextAlignment_"></a> SetAlignment\(ComWrapper<IScadIpcTextParameters\>, TScadApiTextAlignment\)

Native horizontal text alignment.

```csharp
public static void SetAlignment(this ComWrapper<IScadIpcTextParameters> source, TScadApiTextAlignment value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`value` [TScadApiTextAlignment](SCADAPI.Model.TScadApiTextAlignment.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_SetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__System_Double_"></a> SetAngle\(ComWrapper<IScadIpcTextParameters\>, double\)

Native angle in radians in the local plane.

```csharp
public static void SetAngle(this ComWrapper<IScadIpcTextParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_SetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__System_Boolean_"></a> SetBold\(ComWrapper<IScadIpcTextParameters\>, bool\)

Native bold font flag.

```csharp
public static void SetBold(this ComWrapper<IScadIpcTextParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_SetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__System_String_"></a> SetFontFace\(ComWrapper<IScadIpcTextParameters\>, string\)

Font face, 1..255 characters without NUL.

```csharp
public static void SetFontFace(this ComWrapper<IScadIpcTextParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_SetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__System_Double_"></a> SetFontSize\(ComWrapper<IScadIpcTextParameters\>, double\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static void SetFontSize(this ComWrapper<IScadIpcTextParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_SetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__System_Boolean_"></a> SetItalic\(ComWrapper<IScadIpcTextParameters\>, bool\)

Native italic font flag.

```csharp
public static void SetItalic(this ComWrapper<IScadIpcTextParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_SetRenderMode_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__SCADAPI_Model_TScadApiTextRenderMode_"></a> SetRenderMode\(ComWrapper<IScadIpcTextParameters\>, TScadApiTextRenderMode\)

Filled or outline glyph rendering; the reserved stroked mode is read-only.

```csharp
public static void SetRenderMode(this ComWrapper<IScadIpcTextParameters> source, TScadApiTextRenderMode value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`value` [TScadApiTextRenderMode](SCADAPI.Model.TScadApiTextRenderMode.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_SetText_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__System_String_"></a> SetText\(ComWrapper<IScadIpcTextParameters\>, string\)

Native text content without NUL.

```csharp
public static void SetText(this ComWrapper<IScadIpcTextParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_SetX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__System_Double_"></a> SetX\(ComWrapper<IScadIpcTextParameters\>, double\)

Native X coordinate in local plane model units.

```csharp
public static void SetX(this ComWrapper<IScadIpcTextParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_SetY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__System_Double_"></a> SetY\(ComWrapper<IScadIpcTextParameters\>, double\)

Native Y coordinate in local plane model units.

```csharp
public static void SetY(this ComWrapper<IScadIpcTextParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_TryGetAlignment_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetAlignment\(ComWrapper<IScadIpcTextParameters\>, out TResultStatus\)

```csharp
public static TScadApiTextAlignment TryGetAlignment(this ComWrapper<IScadIpcTextParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiTextAlignment](SCADAPI.Model.TScadApiTextAlignment.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_TryGetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetAngle\(ComWrapper<IScadIpcTextParameters\>, out TResultStatus\)

```csharp
public static double TryGetAngle(this ComWrapper<IScadIpcTextParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_TryGetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetBold\(ComWrapper<IScadIpcTextParameters\>, out TResultStatus\)

```csharp
public static bool TryGetBold(this ComWrapper<IScadIpcTextParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_TryGetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontFace\(ComWrapper<IScadIpcTextParameters\>, out TResultStatus\)

```csharp
public static string TryGetFontFace(this ComWrapper<IScadIpcTextParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_TryGetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontSize\(ComWrapper<IScadIpcTextParameters\>, out TResultStatus\)

```csharp
public static double TryGetFontSize(this ComWrapper<IScadIpcTextParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_TryGetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetItalic\(ComWrapper<IScadIpcTextParameters\>, out TResultStatus\)

```csharp
public static bool TryGetItalic(this ComWrapper<IScadIpcTextParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_TryGetRenderMode_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetRenderMode\(ComWrapper<IScadIpcTextParameters\>, out TResultStatus\)

```csharp
public static TScadApiTextRenderMode TryGetRenderMode(this ComWrapper<IScadIpcTextParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiTextRenderMode](SCADAPI.Model.TScadApiTextRenderMode.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_TryGetText_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetText\(ComWrapper<IScadIpcTextParameters\>, out TResultStatus\)

```csharp
public static string TryGetText(this ComWrapper<IScadIpcTextParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_TryGetX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetX\(ComWrapper<IScadIpcTextParameters\>, out TResultStatus\)

```csharp
public static double TryGetX(this ComWrapper<IScadIpcTextParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_TryGetY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetY\(ComWrapper<IScadIpcTextParameters\>, out TResultStatus\)

```csharp
public static double TryGetY(this ComWrapper<IScadIpcTextParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_TrySetAlignment_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__SCADAPI_Model_TScadApiTextAlignment_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetAlignment\(ComWrapper<IScadIpcTextParameters\>, TScadApiTextAlignment, out TResultStatus\)

```csharp
public static void TrySetAlignment(this ComWrapper<IScadIpcTextParameters> source, TScadApiTextAlignment value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`value` [TScadApiTextAlignment](SCADAPI.Model.TScadApiTextAlignment.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_TrySetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetAngle\(ComWrapper<IScadIpcTextParameters\>, double, out TResultStatus\)

```csharp
public static void TrySetAngle(this ComWrapper<IScadIpcTextParameters> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_TrySetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetBold\(ComWrapper<IScadIpcTextParameters\>, bool, out TResultStatus\)

```csharp
public static void TrySetBold(this ComWrapper<IScadIpcTextParameters> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_TrySetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontFace\(ComWrapper<IScadIpcTextParameters\>, string, out TResultStatus\)

```csharp
public static void TrySetFontFace(this ComWrapper<IScadIpcTextParameters> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_TrySetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontSize\(ComWrapper<IScadIpcTextParameters\>, double, out TResultStatus\)

```csharp
public static void TrySetFontSize(this ComWrapper<IScadIpcTextParameters> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_TrySetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetItalic\(ComWrapper<IScadIpcTextParameters\>, bool, out TResultStatus\)

```csharp
public static void TrySetItalic(this ComWrapper<IScadIpcTextParameters> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_TrySetRenderMode_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__SCADAPI_Model_TScadApiTextRenderMode_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetRenderMode\(ComWrapper<IScadIpcTextParameters\>, TScadApiTextRenderMode, out TResultStatus\)

```csharp
public static void TrySetRenderMode(this ComWrapper<IScadIpcTextParameters> source, TScadApiTextRenderMode value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`value` [TScadApiTextRenderMode](SCADAPI.Model.TScadApiTextRenderMode.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_TrySetText_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetText\(ComWrapper<IScadIpcTextParameters\>, string, out TResultStatus\)

```csharp
public static void TrySetText(this ComWrapper<IScadIpcTextParameters> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_TrySetX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetX\(ComWrapper<IScadIpcTextParameters\>, double, out TResultStatus\)

```csharp
public static void TrySetX(this ComWrapper<IScadIpcTextParameters> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextParametersHelper_TrySetY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcTextParameters__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetY\(ComWrapper<IScadIpcTextParameters\>, double, out TResultStatus\)

```csharp
public static void TrySetY(this ComWrapper<IScadIpcTextParameters> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcTextParameters](SCADIPC.Model.IScadIpcTextParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

