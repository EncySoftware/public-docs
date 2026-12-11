# <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper"></a> Class ScadIpcLinearDimensionHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcLinearDimensionHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcLinearDimensionHelper](SCADIPC.DotnetHelper.ScadIpcLinearDimensionHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_GetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__"></a> GetBold\(ComWrapper<IScadIpcLinearDimension\>\)

Native bold font flag.

```csharp
public static bool GetBold(this ComWrapper<IScadIpcLinearDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_GetDecimals_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__"></a> GetDecimals\(ComWrapper<IScadIpcLinearDimension\>\)

Decimal places: -1 for automatic or 0..6 fixed. Angular Minutes/Seconds take precedence.

```csharp
public static int GetDecimals(this ComWrapper<IScadIpcLinearDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_GetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__"></a> GetFontFace\(ComWrapper<IScadIpcLinearDimension\>\)

Font face, 1..255 characters without NUL.

```csharp
public static string GetFontFace(this ComWrapper<IScadIpcLinearDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_GetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__"></a> GetFontSize\(ComWrapper<IScadIpcLinearDimension\>\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static double GetFontSize(this ComWrapper<IScadIpcLinearDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_GetHideValue_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__"></a> GetHideValue\(ComWrapper<IScadIpcLinearDimension\>\)

Hide the numeric label only; prefix, suffix, tolerances and measured value remain unchanged.

```csharp
public static bool GetHideValue(this ComWrapper<IScadIpcLinearDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__"></a> GetInfo\(ComWrapper<IScadIpcLinearDimension\>\)

Read measured geometry, value and source IDs. Angular values are radians.

```csharp
public static TScadApiLinearDimensionInfo GetInfo(this ComWrapper<IScadIpcLinearDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

#### Returns

 [TScadApiLinearDimensionInfo](SCADAPI.Model.TScadApiLinearDimensionInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_GetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__"></a> GetItalic\(ComWrapper<IScadIpcLinearDimension\>\)

Native italic font flag.

```csharp
public static bool GetItalic(this ComWrapper<IScadIpcLinearDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_GetLowerTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__"></a> GetLowerTolerance\(ComWrapper<IScadIpcLinearDimension\>\)

Native lower tolerance value.

```csharp
public static double GetLowerTolerance(this ComWrapper<IScadIpcLinearDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_GetPrefix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__"></a> GetPrefix\(ComWrapper<IScadIpcLinearDimension\>\)

Text before the numeric value; at most 4096 characters, without NUL.

```csharp
public static string GetPrefix(this ComWrapper<IScadIpcLinearDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_GetSuffix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__"></a> GetSuffix\(ComWrapper<IScadIpcLinearDimension\>\)

Text after the numeric value; at most 4096 characters, without NUL.

```csharp
public static string GetSuffix(this ComWrapper<IScadIpcLinearDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_GetUpperTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__"></a> GetUpperTolerance\(ComWrapper<IScadIpcLinearDimension\>\)

Native upper tolerance value.

```csharp
public static double GetUpperTolerance(this ComWrapper<IScadIpcLinearDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_SetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__System_Boolean_"></a> SetBold\(ComWrapper<IScadIpcLinearDimension\>, bool\)

Native bold font flag.

```csharp
public static void SetBold(this ComWrapper<IScadIpcLinearDimension> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_SetDecimals_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__System_Int32_"></a> SetDecimals\(ComWrapper<IScadIpcLinearDimension\>, int\)

Decimal places: -1 for automatic or 0..6 fixed. Angular Minutes/Seconds take precedence.

```csharp
public static void SetDecimals(this ComWrapper<IScadIpcLinearDimension> source, int value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_SetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__System_String_"></a> SetFontFace\(ComWrapper<IScadIpcLinearDimension\>, string\)

Font face, 1..255 characters without NUL.

```csharp
public static void SetFontFace(this ComWrapper<IScadIpcLinearDimension> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_SetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__System_Double_"></a> SetFontSize\(ComWrapper<IScadIpcLinearDimension\>, double\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static void SetFontSize(this ComWrapper<IScadIpcLinearDimension> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_SetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__SCADAPI_Model_TScadApiLinearDimensionGeometry_"></a> SetGeometry\(ComWrapper<IScadIpcLinearDimension\>, TScadApiLinearDimensionGeometry\)

Change geometry/placement in one Undo step; linked anchors are read-only. Exact no-op preserves Redo.

```csharp
public static void SetGeometry(this ComWrapper<IScadIpcLinearDimension> source, TScadApiLinearDimensionGeometry value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`value` [TScadApiLinearDimensionGeometry](SCADAPI.Model.TScadApiLinearDimensionGeometry.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_SetHideValue_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__System_Boolean_"></a> SetHideValue\(ComWrapper<IScadIpcLinearDimension\>, bool\)

Hide the numeric label only; prefix, suffix, tolerances and measured value remain unchanged.

```csharp
public static void SetHideValue(this ComWrapper<IScadIpcLinearDimension> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_SetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__System_Boolean_"></a> SetItalic\(ComWrapper<IScadIpcLinearDimension\>, bool\)

Native italic font flag.

```csharp
public static void SetItalic(this ComWrapper<IScadIpcLinearDimension> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_SetLowerTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__System_Double_"></a> SetLowerTolerance\(ComWrapper<IScadIpcLinearDimension\>, double\)

Native lower tolerance value.

```csharp
public static void SetLowerTolerance(this ComWrapper<IScadIpcLinearDimension> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_SetPrefix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__System_String_"></a> SetPrefix\(ComWrapper<IScadIpcLinearDimension\>, string\)

Text before the numeric value; at most 4096 characters, without NUL.

```csharp
public static void SetPrefix(this ComWrapper<IScadIpcLinearDimension> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_SetSource_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__System_Int64_"></a> SetSource\(ComWrapper<IScadIpcLinearDimension\>, long\)

Bind native sources in the same plane, or detach with -1. The source must be an independent line; binding adopts its endpoints and direction. No solver constraints are added.

```csharp
public static void SetSource(this ComWrapper<IScadIpcLinearDimension> source, long id)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_SetSuffix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__System_String_"></a> SetSuffix\(ComWrapper<IScadIpcLinearDimension\>, string\)

Text after the numeric value; at most 4096 characters, without NUL.

```csharp
public static void SetSuffix(this ComWrapper<IScadIpcLinearDimension> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_SetUpperTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__System_Double_"></a> SetUpperTolerance\(ComWrapper<IScadIpcLinearDimension\>, double\)

Native upper tolerance value.

```csharp
public static void SetUpperTolerance(this ComWrapper<IScadIpcLinearDimension> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_TryGetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetBold\(ComWrapper<IScadIpcLinearDimension\>, out TResultStatus\)

```csharp
public static bool TryGetBold(this ComWrapper<IScadIpcLinearDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_TryGetDecimals_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetDecimals\(ComWrapper<IScadIpcLinearDimension\>, out TResultStatus\)

```csharp
public static int TryGetDecimals(this ComWrapper<IScadIpcLinearDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_TryGetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontFace\(ComWrapper<IScadIpcLinearDimension\>, out TResultStatus\)

```csharp
public static string TryGetFontFace(this ComWrapper<IScadIpcLinearDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_TryGetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontSize\(ComWrapper<IScadIpcLinearDimension\>, out TResultStatus\)

```csharp
public static double TryGetFontSize(this ComWrapper<IScadIpcLinearDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_TryGetHideValue_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetHideValue\(ComWrapper<IScadIpcLinearDimension\>, out TResultStatus\)

```csharp
public static bool TryGetHideValue(this ComWrapper<IScadIpcLinearDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadIpcLinearDimension\>, out TResultStatus\)

```csharp
public static TScadApiLinearDimensionInfo TryGetInfo(this ComWrapper<IScadIpcLinearDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiLinearDimensionInfo](SCADAPI.Model.TScadApiLinearDimensionInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_TryGetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetItalic\(ComWrapper<IScadIpcLinearDimension\>, out TResultStatus\)

```csharp
public static bool TryGetItalic(this ComWrapper<IScadIpcLinearDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_TryGetLowerTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetLowerTolerance\(ComWrapper<IScadIpcLinearDimension\>, out TResultStatus\)

```csharp
public static double TryGetLowerTolerance(this ComWrapper<IScadIpcLinearDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_TryGetPrefix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetPrefix\(ComWrapper<IScadIpcLinearDimension\>, out TResultStatus\)

```csharp
public static string TryGetPrefix(this ComWrapper<IScadIpcLinearDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_TryGetSuffix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSuffix\(ComWrapper<IScadIpcLinearDimension\>, out TResultStatus\)

```csharp
public static string TryGetSuffix(this ComWrapper<IScadIpcLinearDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_TryGetUpperTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetUpperTolerance\(ComWrapper<IScadIpcLinearDimension\>, out TResultStatus\)

```csharp
public static double TryGetUpperTolerance(this ComWrapper<IScadIpcLinearDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_TrySetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetBold\(ComWrapper<IScadIpcLinearDimension\>, bool, out TResultStatus\)

```csharp
public static void TrySetBold(this ComWrapper<IScadIpcLinearDimension> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_TrySetDecimals_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetDecimals\(ComWrapper<IScadIpcLinearDimension\>, int, out TResultStatus\)

```csharp
public static void TrySetDecimals(this ComWrapper<IScadIpcLinearDimension> source, int value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_TrySetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontFace\(ComWrapper<IScadIpcLinearDimension\>, string, out TResultStatus\)

```csharp
public static void TrySetFontFace(this ComWrapper<IScadIpcLinearDimension> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_TrySetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontSize\(ComWrapper<IScadIpcLinearDimension\>, double, out TResultStatus\)

```csharp
public static void TrySetFontSize(this ComWrapper<IScadIpcLinearDimension> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_TrySetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__SCADAPI_Model_TScadApiLinearDimensionGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetGeometry\(ComWrapper<IScadIpcLinearDimension\>, TScadApiLinearDimensionGeometry, out TResultStatus\)

```csharp
public static void TrySetGeometry(this ComWrapper<IScadIpcLinearDimension> source, TScadApiLinearDimensionGeometry value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`value` [TScadApiLinearDimensionGeometry](SCADAPI.Model.TScadApiLinearDimensionGeometry.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_TrySetHideValue_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetHideValue\(ComWrapper<IScadIpcLinearDimension\>, bool, out TResultStatus\)

```csharp
public static void TrySetHideValue(this ComWrapper<IScadIpcLinearDimension> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_TrySetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetItalic\(ComWrapper<IScadIpcLinearDimension\>, bool, out TResultStatus\)

```csharp
public static void TrySetItalic(this ComWrapper<IScadIpcLinearDimension> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_TrySetLowerTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetLowerTolerance\(ComWrapper<IScadIpcLinearDimension\>, double, out TResultStatus\)

```csharp
public static void TrySetLowerTolerance(this ComWrapper<IScadIpcLinearDimension> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_TrySetPrefix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetPrefix\(ComWrapper<IScadIpcLinearDimension\>, string, out TResultStatus\)

```csharp
public static void TrySetPrefix(this ComWrapper<IScadIpcLinearDimension> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_TrySetSource_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetSource\(ComWrapper<IScadIpcLinearDimension\>, long, out TResultStatus\)

```csharp
public static void TrySetSource(this ComWrapper<IScadIpcLinearDimension> source, long id, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_TrySetSuffix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetSuffix\(ComWrapper<IScadIpcLinearDimension\>, string, out TResultStatus\)

```csharp
public static void TrySetSuffix(this ComWrapper<IScadIpcLinearDimension> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcLinearDimensionHelper_TrySetUpperTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcLinearDimension__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetUpperTolerance\(ComWrapper<IScadIpcLinearDimension\>, double, out TResultStatus\)

```csharp
public static void TrySetUpperTolerance(this ComWrapper<IScadIpcLinearDimension> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcLinearDimension](SCADIPC.Model.IScadIpcLinearDimension.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

