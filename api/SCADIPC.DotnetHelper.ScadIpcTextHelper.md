# <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper"></a> Class ScadIpcTextHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcText](SCADIPC.Model.IScadIpcText.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcTextHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcTextHelper](SCADIPC.DotnetHelper.ScadIpcTextHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_GetAlignment_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__"></a> GetAlignment\(ComWrapper<IScadIpcText\>\)

Native horizontal text alignment.

```csharp
public static TScadApiTextAlignment GetAlignment(this ComWrapper<IScadIpcText> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

#### Returns

 [TScadApiTextAlignment](SCADAPI.Model.TScadApiTextAlignment.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_GetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__"></a> GetAngle\(ComWrapper<IScadIpcText\>\)

Native angle in radians in the local plane.

```csharp
public static double GetAngle(this ComWrapper<IScadIpcText> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_GetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__"></a> GetBold\(ComWrapper<IScadIpcText\>\)

Native bold font flag.

```csharp
public static bool GetBold(this ComWrapper<IScadIpcText> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_GetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__"></a> GetFontFace\(ComWrapper<IScadIpcText\>\)

Font face, 1..255 characters without NUL.

```csharp
public static string GetFontFace(this ComWrapper<IScadIpcText> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_GetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__"></a> GetFontSize\(ComWrapper<IScadIpcText\>\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static double GetFontSize(this ComWrapper<IScadIpcText> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_GetId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__"></a> GetId\(ComWrapper<IScadIpcText\>\)

Read text parameters and line source ID (-1 means detached).

```csharp
public static long GetId(this ComWrapper<IScadIpcText> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_GetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__"></a> GetItalic\(ComWrapper<IScadIpcText\>\)

Native italic font flag.

```csharp
public static bool GetItalic(this ComWrapper<IScadIpcText> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_GetRenderMode_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__"></a> GetRenderMode\(ComWrapper<IScadIpcText\>\)

Filled or outline glyph rendering; the reserved stroked mode is read-only.

```csharp
public static TScadApiTextRenderMode GetRenderMode(this ComWrapper<IScadIpcText> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

#### Returns

 [TScadApiTextRenderMode](SCADAPI.Model.TScadApiTextRenderMode.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_GetSourceId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__"></a> GetSourceId\(ComWrapper<IScadIpcText\>\)

Linked native source ID; -1 means detached.

```csharp
public static long GetSourceId(this ComWrapper<IScadIpcText> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_GetText_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__"></a> GetText\(ComWrapper<IScadIpcText\>\)

Native text content without NUL.

```csharp
public static string GetText(this ComWrapper<IScadIpcText> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_GetX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__"></a> GetX\(ComWrapper<IScadIpcText\>\)

Native X coordinate in local plane model units.

```csharp
public static double GetX(this ComWrapper<IScadIpcText> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_GetY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__"></a> GetY\(ComWrapper<IScadIpcText\>\)

Native Y coordinate in local plane model units.

```csharp
public static double GetY(this ComWrapper<IScadIpcText> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_SetAlignment_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__SCADAPI_Model_TScadApiTextAlignment_"></a> SetAlignment\(ComWrapper<IScadIpcText\>, TScadApiTextAlignment\)

Native horizontal text alignment.

```csharp
public static void SetAlignment(this ComWrapper<IScadIpcText> source, TScadApiTextAlignment value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`value` [TScadApiTextAlignment](SCADAPI.Model.TScadApiTextAlignment.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_SetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__System_Double_"></a> SetAngle\(ComWrapper<IScadIpcText\>, double\)

Native angle in radians in the local plane.

```csharp
public static void SetAngle(this ComWrapper<IScadIpcText> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_SetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__System_Boolean_"></a> SetBold\(ComWrapper<IScadIpcText\>, bool\)

Native bold font flag.

```csharp
public static void SetBold(this ComWrapper<IScadIpcText> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_SetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__System_String_"></a> SetFontFace\(ComWrapper<IScadIpcText\>, string\)

Font face, 1..255 characters without NUL.

```csharp
public static void SetFontFace(this ComWrapper<IScadIpcText> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_SetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__System_Double_"></a> SetFontSize\(ComWrapper<IScadIpcText\>, double\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static void SetFontSize(this ComWrapper<IScadIpcText> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_SetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__System_Boolean_"></a> SetItalic\(ComWrapper<IScadIpcText\>, bool\)

Native italic font flag.

```csharp
public static void SetItalic(this ComWrapper<IScadIpcText> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_SetRenderMode_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__SCADAPI_Model_TScadApiTextRenderMode_"></a> SetRenderMode\(ComWrapper<IScadIpcText\>, TScadApiTextRenderMode\)

Filled or outline glyph rendering; the reserved stroked mode is read-only.

```csharp
public static void SetRenderMode(this ComWrapper<IScadIpcText> source, TScadApiTextRenderMode value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`value` [TScadApiTextRenderMode](SCADAPI.Model.TScadApiTextRenderMode.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_SetSource_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__System_Int64_"></a> SetSource\(ComWrapper<IScadIpcText\>, long\)

Bind an independent line in the same plane, preserving placement and relative angle; -1 detaches. Native dependency callbacks follow edits to the source.

```csharp
public static void SetSource(this ComWrapper<IScadIpcText> source, long id)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_SetText_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__System_String_"></a> SetText\(ComWrapper<IScadIpcText\>, string\)

Native text content without NUL.

```csharp
public static void SetText(this ComWrapper<IScadIpcText> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_SetX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__System_Double_"></a> SetX\(ComWrapper<IScadIpcText\>, double\)

Native X coordinate in local plane model units.

```csharp
public static void SetX(this ComWrapper<IScadIpcText> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_SetY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__System_Double_"></a> SetY\(ComWrapper<IScadIpcText\>, double\)

Native Y coordinate in local plane model units.

```csharp
public static void SetY(this ComWrapper<IScadIpcText> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_TryGetAlignment_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetAlignment\(ComWrapper<IScadIpcText\>, out TResultStatus\)

```csharp
public static TScadApiTextAlignment TryGetAlignment(this ComWrapper<IScadIpcText> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiTextAlignment](SCADAPI.Model.TScadApiTextAlignment.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_TryGetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetAngle\(ComWrapper<IScadIpcText\>, out TResultStatus\)

```csharp
public static double TryGetAngle(this ComWrapper<IScadIpcText> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_TryGetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetBold\(ComWrapper<IScadIpcText\>, out TResultStatus\)

```csharp
public static bool TryGetBold(this ComWrapper<IScadIpcText> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_TryGetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontFace\(ComWrapper<IScadIpcText\>, out TResultStatus\)

```csharp
public static string TryGetFontFace(this ComWrapper<IScadIpcText> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_TryGetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontSize\(ComWrapper<IScadIpcText\>, out TResultStatus\)

```csharp
public static double TryGetFontSize(this ComWrapper<IScadIpcText> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_TryGetId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetId\(ComWrapper<IScadIpcText\>, out TResultStatus\)

```csharp
public static long TryGetId(this ComWrapper<IScadIpcText> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_TryGetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetItalic\(ComWrapper<IScadIpcText\>, out TResultStatus\)

```csharp
public static bool TryGetItalic(this ComWrapper<IScadIpcText> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_TryGetRenderMode_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetRenderMode\(ComWrapper<IScadIpcText\>, out TResultStatus\)

```csharp
public static TScadApiTextRenderMode TryGetRenderMode(this ComWrapper<IScadIpcText> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiTextRenderMode](SCADAPI.Model.TScadApiTextRenderMode.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_TryGetSourceId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSourceId\(ComWrapper<IScadIpcText\>, out TResultStatus\)

```csharp
public static long TryGetSourceId(this ComWrapper<IScadIpcText> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_TryGetText_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetText\(ComWrapper<IScadIpcText\>, out TResultStatus\)

```csharp
public static string TryGetText(this ComWrapper<IScadIpcText> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_TryGetX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetX\(ComWrapper<IScadIpcText\>, out TResultStatus\)

```csharp
public static double TryGetX(this ComWrapper<IScadIpcText> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_TryGetY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetY\(ComWrapper<IScadIpcText\>, out TResultStatus\)

```csharp
public static double TryGetY(this ComWrapper<IScadIpcText> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_TrySetAlignment_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__SCADAPI_Model_TScadApiTextAlignment_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetAlignment\(ComWrapper<IScadIpcText\>, TScadApiTextAlignment, out TResultStatus\)

```csharp
public static void TrySetAlignment(this ComWrapper<IScadIpcText> source, TScadApiTextAlignment value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`value` [TScadApiTextAlignment](SCADAPI.Model.TScadApiTextAlignment.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_TrySetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetAngle\(ComWrapper<IScadIpcText\>, double, out TResultStatus\)

```csharp
public static void TrySetAngle(this ComWrapper<IScadIpcText> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_TrySetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetBold\(ComWrapper<IScadIpcText\>, bool, out TResultStatus\)

```csharp
public static void TrySetBold(this ComWrapper<IScadIpcText> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_TrySetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontFace\(ComWrapper<IScadIpcText\>, string, out TResultStatus\)

```csharp
public static void TrySetFontFace(this ComWrapper<IScadIpcText> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_TrySetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontSize\(ComWrapper<IScadIpcText\>, double, out TResultStatus\)

```csharp
public static void TrySetFontSize(this ComWrapper<IScadIpcText> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_TrySetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetItalic\(ComWrapper<IScadIpcText\>, bool, out TResultStatus\)

```csharp
public static void TrySetItalic(this ComWrapper<IScadIpcText> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_TrySetRenderMode_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__SCADAPI_Model_TScadApiTextRenderMode_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetRenderMode\(ComWrapper<IScadIpcText\>, TScadApiTextRenderMode, out TResultStatus\)

```csharp
public static void TrySetRenderMode(this ComWrapper<IScadIpcText> source, TScadApiTextRenderMode value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`value` [TScadApiTextRenderMode](SCADAPI.Model.TScadApiTextRenderMode.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_TrySetSource_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetSource\(ComWrapper<IScadIpcText\>, long, out TResultStatus\)

```csharp
public static void TrySetSource(this ComWrapper<IScadIpcText> source, long id, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_TrySetText_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetText\(ComWrapper<IScadIpcText\>, string, out TResultStatus\)

```csharp
public static void TrySetText(this ComWrapper<IScadIpcText> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_TrySetX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetX\(ComWrapper<IScadIpcText\>, double, out TResultStatus\)

```csharp
public static void TrySetX(this ComWrapper<IScadIpcText> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcTextHelper_TrySetY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcText__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetY\(ComWrapper<IScadIpcText\>, double, out TResultStatus\)

```csharp
public static void TrySetY(this ComWrapper<IScadIpcText> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcText](SCADIPC.Model.IScadIpcText.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

