# <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper"></a> Class ScadIpcRadialDimensionHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcRadialDimensionHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcRadialDimensionHelper](SCADIPC.DotnetHelper.ScadIpcRadialDimensionHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_GetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__"></a> GetBold\(ComWrapper<IScadIpcRadialDimension\>\)

Native bold font flag.

```csharp
public static bool GetBold(this ComWrapper<IScadIpcRadialDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_GetDecimals_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__"></a> GetDecimals\(ComWrapper<IScadIpcRadialDimension\>\)

Decimal places: -1 for automatic or 0..6 fixed. Angular Minutes/Seconds take precedence.

```csharp
public static int GetDecimals(this ComWrapper<IScadIpcRadialDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_GetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__"></a> GetFontFace\(ComWrapper<IScadIpcRadialDimension\>\)

Font face, 1..255 characters without NUL.

```csharp
public static string GetFontFace(this ComWrapper<IScadIpcRadialDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_GetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__"></a> GetFontSize\(ComWrapper<IScadIpcRadialDimension\>\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static double GetFontSize(this ComWrapper<IScadIpcRadialDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_GetHideValue_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__"></a> GetHideValue\(ComWrapper<IScadIpcRadialDimension\>\)

Hide the numeric label only; prefix, suffix, tolerances and measured value remain unchanged.

```csharp
public static bool GetHideValue(this ComWrapper<IScadIpcRadialDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__"></a> GetInfo\(ComWrapper<IScadIpcRadialDimension\>\)

Read measured geometry, value and source IDs. Angular values are radians.

```csharp
public static TScadApiRadialDimensionInfo GetInfo(this ComWrapper<IScadIpcRadialDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

#### Returns

 [TScadApiRadialDimensionInfo](SCADAPI.Model.TScadApiRadialDimensionInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_GetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__"></a> GetItalic\(ComWrapper<IScadIpcRadialDimension\>\)

Native italic font flag.

```csharp
public static bool GetItalic(this ComWrapper<IScadIpcRadialDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_GetLowerTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__"></a> GetLowerTolerance\(ComWrapper<IScadIpcRadialDimension\>\)

Native lower tolerance value.

```csharp
public static double GetLowerTolerance(this ComWrapper<IScadIpcRadialDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_GetPrefix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__"></a> GetPrefix\(ComWrapper<IScadIpcRadialDimension\>\)

Text before the numeric value; at most 4096 characters, without NUL.

```csharp
public static string GetPrefix(this ComWrapper<IScadIpcRadialDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_GetSuffix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__"></a> GetSuffix\(ComWrapper<IScadIpcRadialDimension\>\)

Text after the numeric value; at most 4096 characters, without NUL.

```csharp
public static string GetSuffix(this ComWrapper<IScadIpcRadialDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_GetUpperTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__"></a> GetUpperTolerance\(ComWrapper<IScadIpcRadialDimension\>\)

Native upper tolerance value.

```csharp
public static double GetUpperTolerance(this ComWrapper<IScadIpcRadialDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_SetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__System_Boolean_"></a> SetBold\(ComWrapper<IScadIpcRadialDimension\>, bool\)

Native bold font flag.

```csharp
public static void SetBold(this ComWrapper<IScadIpcRadialDimension> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_SetDecimals_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__System_Int32_"></a> SetDecimals\(ComWrapper<IScadIpcRadialDimension\>, int\)

Decimal places: -1 for automatic or 0..6 fixed. Angular Minutes/Seconds take precedence.

```csharp
public static void SetDecimals(this ComWrapper<IScadIpcRadialDimension> source, int value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_SetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__System_String_"></a> SetFontFace\(ComWrapper<IScadIpcRadialDimension\>, string\)

Font face, 1..255 characters without NUL.

```csharp
public static void SetFontFace(this ComWrapper<IScadIpcRadialDimension> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_SetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__System_Double_"></a> SetFontSize\(ComWrapper<IScadIpcRadialDimension\>, double\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static void SetFontSize(this ComWrapper<IScadIpcRadialDimension> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_SetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__SCADAPI_Model_TScadApiRadialDimensionGeometry_"></a> SetGeometry\(ComWrapper<IScadIpcRadialDimension\>, TScadApiRadialDimensionGeometry\)

Change geometry/placement in one Undo step; linked anchors are read-only. Exact no-op preserves Redo.

```csharp
public static void SetGeometry(this ComWrapper<IScadIpcRadialDimension> source, TScadApiRadialDimensionGeometry value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`value` [TScadApiRadialDimensionGeometry](SCADAPI.Model.TScadApiRadialDimensionGeometry.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_SetHideValue_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__System_Boolean_"></a> SetHideValue\(ComWrapper<IScadIpcRadialDimension\>, bool\)

Hide the numeric label only; prefix, suffix, tolerances and measured value remain unchanged.

```csharp
public static void SetHideValue(this ComWrapper<IScadIpcRadialDimension> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_SetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__System_Boolean_"></a> SetItalic\(ComWrapper<IScadIpcRadialDimension\>, bool\)

Native italic font flag.

```csharp
public static void SetItalic(this ComWrapper<IScadIpcRadialDimension> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_SetLowerTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__System_Double_"></a> SetLowerTolerance\(ComWrapper<IScadIpcRadialDimension\>, double\)

Native lower tolerance value.

```csharp
public static void SetLowerTolerance(this ComWrapper<IScadIpcRadialDimension> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_SetPrefix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__System_String_"></a> SetPrefix\(ComWrapper<IScadIpcRadialDimension\>, string\)

Text before the numeric value; at most 4096 characters, without NUL.

```csharp
public static void SetPrefix(this ComWrapper<IScadIpcRadialDimension> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_SetSource_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__System_Int64_"></a> SetSource\(ComWrapper<IScadIpcRadialDimension\>, long\)

Bind native sources in the same plane, or detach with -1. The source must be an independent circle or arc; binding adopts its center/radius and preserves Radius/Diameter/Fillet mode. No solver constraints are added.

```csharp
public static void SetSource(this ComWrapper<IScadIpcRadialDimension> source, long id)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_SetSuffix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__System_String_"></a> SetSuffix\(ComWrapper<IScadIpcRadialDimension\>, string\)

Text after the numeric value; at most 4096 characters, without NUL.

```csharp
public static void SetSuffix(this ComWrapper<IScadIpcRadialDimension> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_SetUpperTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__System_Double_"></a> SetUpperTolerance\(ComWrapper<IScadIpcRadialDimension\>, double\)

Native upper tolerance value.

```csharp
public static void SetUpperTolerance(this ComWrapper<IScadIpcRadialDimension> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_TryGetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetBold\(ComWrapper<IScadIpcRadialDimension\>, out TResultStatus\)

```csharp
public static bool TryGetBold(this ComWrapper<IScadIpcRadialDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_TryGetDecimals_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetDecimals\(ComWrapper<IScadIpcRadialDimension\>, out TResultStatus\)

```csharp
public static int TryGetDecimals(this ComWrapper<IScadIpcRadialDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_TryGetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontFace\(ComWrapper<IScadIpcRadialDimension\>, out TResultStatus\)

```csharp
public static string TryGetFontFace(this ComWrapper<IScadIpcRadialDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_TryGetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontSize\(ComWrapper<IScadIpcRadialDimension\>, out TResultStatus\)

```csharp
public static double TryGetFontSize(this ComWrapper<IScadIpcRadialDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_TryGetHideValue_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetHideValue\(ComWrapper<IScadIpcRadialDimension\>, out TResultStatus\)

```csharp
public static bool TryGetHideValue(this ComWrapper<IScadIpcRadialDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadIpcRadialDimension\>, out TResultStatus\)

```csharp
public static TScadApiRadialDimensionInfo TryGetInfo(this ComWrapper<IScadIpcRadialDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiRadialDimensionInfo](SCADAPI.Model.TScadApiRadialDimensionInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_TryGetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetItalic\(ComWrapper<IScadIpcRadialDimension\>, out TResultStatus\)

```csharp
public static bool TryGetItalic(this ComWrapper<IScadIpcRadialDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_TryGetLowerTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetLowerTolerance\(ComWrapper<IScadIpcRadialDimension\>, out TResultStatus\)

```csharp
public static double TryGetLowerTolerance(this ComWrapper<IScadIpcRadialDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_TryGetPrefix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetPrefix\(ComWrapper<IScadIpcRadialDimension\>, out TResultStatus\)

```csharp
public static string TryGetPrefix(this ComWrapper<IScadIpcRadialDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_TryGetSuffix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSuffix\(ComWrapper<IScadIpcRadialDimension\>, out TResultStatus\)

```csharp
public static string TryGetSuffix(this ComWrapper<IScadIpcRadialDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_TryGetUpperTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetUpperTolerance\(ComWrapper<IScadIpcRadialDimension\>, out TResultStatus\)

```csharp
public static double TryGetUpperTolerance(this ComWrapper<IScadIpcRadialDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_TrySetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetBold\(ComWrapper<IScadIpcRadialDimension\>, bool, out TResultStatus\)

```csharp
public static void TrySetBold(this ComWrapper<IScadIpcRadialDimension> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_TrySetDecimals_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetDecimals\(ComWrapper<IScadIpcRadialDimension\>, int, out TResultStatus\)

```csharp
public static void TrySetDecimals(this ComWrapper<IScadIpcRadialDimension> source, int value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_TrySetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontFace\(ComWrapper<IScadIpcRadialDimension\>, string, out TResultStatus\)

```csharp
public static void TrySetFontFace(this ComWrapper<IScadIpcRadialDimension> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_TrySetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontSize\(ComWrapper<IScadIpcRadialDimension\>, double, out TResultStatus\)

```csharp
public static void TrySetFontSize(this ComWrapper<IScadIpcRadialDimension> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_TrySetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__SCADAPI_Model_TScadApiRadialDimensionGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetGeometry\(ComWrapper<IScadIpcRadialDimension\>, TScadApiRadialDimensionGeometry, out TResultStatus\)

```csharp
public static void TrySetGeometry(this ComWrapper<IScadIpcRadialDimension> source, TScadApiRadialDimensionGeometry value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`value` [TScadApiRadialDimensionGeometry](SCADAPI.Model.TScadApiRadialDimensionGeometry.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_TrySetHideValue_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetHideValue\(ComWrapper<IScadIpcRadialDimension\>, bool, out TResultStatus\)

```csharp
public static void TrySetHideValue(this ComWrapper<IScadIpcRadialDimension> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_TrySetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetItalic\(ComWrapper<IScadIpcRadialDimension\>, bool, out TResultStatus\)

```csharp
public static void TrySetItalic(this ComWrapper<IScadIpcRadialDimension> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_TrySetLowerTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetLowerTolerance\(ComWrapper<IScadIpcRadialDimension\>, double, out TResultStatus\)

```csharp
public static void TrySetLowerTolerance(this ComWrapper<IScadIpcRadialDimension> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_TrySetPrefix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetPrefix\(ComWrapper<IScadIpcRadialDimension\>, string, out TResultStatus\)

```csharp
public static void TrySetPrefix(this ComWrapper<IScadIpcRadialDimension> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_TrySetSource_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetSource\(ComWrapper<IScadIpcRadialDimension\>, long, out TResultStatus\)

```csharp
public static void TrySetSource(this ComWrapper<IScadIpcRadialDimension> source, long id, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_TrySetSuffix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetSuffix\(ComWrapper<IScadIpcRadialDimension\>, string, out TResultStatus\)

```csharp
public static void TrySetSuffix(this ComWrapper<IScadIpcRadialDimension> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcRadialDimensionHelper_TrySetUpperTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcRadialDimension__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetUpperTolerance\(ComWrapper<IScadIpcRadialDimension\>, double, out TResultStatus\)

```csharp
public static void TrySetUpperTolerance(this ComWrapper<IScadIpcRadialDimension> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcRadialDimension](SCADIPC.Model.IScadIpcRadialDimension.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

