# <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper"></a> Class ScadIpcAngularDimensionHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcAngularDimensionHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcAngularDimensionHelper](SCADIPC.DotnetHelper.ScadIpcAngularDimensionHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_GetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__"></a> GetBold\(ComWrapper<IScadIpcAngularDimension\>\)

Native bold font flag.

```csharp
public static bool GetBold(this ComWrapper<IScadIpcAngularDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_GetDecimals_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__"></a> GetDecimals\(ComWrapper<IScadIpcAngularDimension\>\)

Decimal places: -1 for automatic or 0..6 fixed. Angular Minutes/Seconds take precedence.

```csharp
public static int GetDecimals(this ComWrapper<IScadIpcAngularDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_GetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__"></a> GetFontFace\(ComWrapper<IScadIpcAngularDimension\>\)

Font face, 1..255 characters without NUL.

```csharp
public static string GetFontFace(this ComWrapper<IScadIpcAngularDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_GetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__"></a> GetFontSize\(ComWrapper<IScadIpcAngularDimension\>\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static double GetFontSize(this ComWrapper<IScadIpcAngularDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_GetHideValue_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__"></a> GetHideValue\(ComWrapper<IScadIpcAngularDimension\>\)

Hide the numeric label only; prefix, suffix, tolerances and measured value remain unchanged.

```csharp
public static bool GetHideValue(this ComWrapper<IScadIpcAngularDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_GetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__"></a> GetInfo\(ComWrapper<IScadIpcAngularDimension\>\)

Read measured geometry, value and source IDs. Angular values are radians.

```csharp
public static TScadApiAngularDimensionInfo GetInfo(this ComWrapper<IScadIpcAngularDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

#### Returns

 [TScadApiAngularDimensionInfo](SCADAPI.Model.TScadApiAngularDimensionInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_GetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__"></a> GetItalic\(ComWrapper<IScadIpcAngularDimension\>\)

Native italic font flag.

```csharp
public static bool GetItalic(this ComWrapper<IScadIpcAngularDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_GetLowerTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__"></a> GetLowerTolerance\(ComWrapper<IScadIpcAngularDimension\>\)

Native lower tolerance value.

```csharp
public static double GetLowerTolerance(this ComWrapper<IScadIpcAngularDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_GetPrefix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__"></a> GetPrefix\(ComWrapper<IScadIpcAngularDimension\>\)

Text before the numeric value; at most 4096 characters, without NUL.

```csharp
public static string GetPrefix(this ComWrapper<IScadIpcAngularDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_GetSuffix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__"></a> GetSuffix\(ComWrapper<IScadIpcAngularDimension\>\)

Text after the numeric value; at most 4096 characters, without NUL.

```csharp
public static string GetSuffix(this ComWrapper<IScadIpcAngularDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_GetUpperTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__"></a> GetUpperTolerance\(ComWrapper<IScadIpcAngularDimension\>\)

Native upper tolerance value.

```csharp
public static double GetUpperTolerance(this ComWrapper<IScadIpcAngularDimension> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_SetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__System_Boolean_"></a> SetBold\(ComWrapper<IScadIpcAngularDimension\>, bool\)

Native bold font flag.

```csharp
public static void SetBold(this ComWrapper<IScadIpcAngularDimension> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_SetDecimals_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__System_Int32_"></a> SetDecimals\(ComWrapper<IScadIpcAngularDimension\>, int\)

Decimal places: -1 for automatic or 0..6 fixed. Angular Minutes/Seconds take precedence.

```csharp
public static void SetDecimals(this ComWrapper<IScadIpcAngularDimension> source, int value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_SetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__System_String_"></a> SetFontFace\(ComWrapper<IScadIpcAngularDimension\>, string\)

Font face, 1..255 characters without NUL.

```csharp
public static void SetFontFace(this ComWrapper<IScadIpcAngularDimension> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_SetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__System_Double_"></a> SetFontSize\(ComWrapper<IScadIpcAngularDimension\>, double\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static void SetFontSize(this ComWrapper<IScadIpcAngularDimension> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_SetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__SCADAPI_Model_TScadApiAngularDimensionGeometry_"></a> SetGeometry\(ComWrapper<IScadIpcAngularDimension\>, TScadApiAngularDimensionGeometry\)

Change geometry/placement in one Undo step; linked anchors are read-only. Exact no-op preserves Redo.

```csharp
public static void SetGeometry(this ComWrapper<IScadIpcAngularDimension> source, TScadApiAngularDimensionGeometry value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`value` [TScadApiAngularDimensionGeometry](SCADAPI.Model.TScadApiAngularDimensionGeometry.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_SetHideValue_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__System_Boolean_"></a> SetHideValue\(ComWrapper<IScadIpcAngularDimension\>, bool\)

Hide the numeric label only; prefix, suffix, tolerances and measured value remain unchanged.

```csharp
public static void SetHideValue(this ComWrapper<IScadIpcAngularDimension> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_SetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__System_Boolean_"></a> SetItalic\(ComWrapper<IScadIpcAngularDimension\>, bool\)

Native italic font flag.

```csharp
public static void SetItalic(this ComWrapper<IScadIpcAngularDimension> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_SetLowerTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__System_Double_"></a> SetLowerTolerance\(ComWrapper<IScadIpcAngularDimension\>, double\)

Native lower tolerance value.

```csharp
public static void SetLowerTolerance(this ComWrapper<IScadIpcAngularDimension> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_SetPrefix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__System_String_"></a> SetPrefix\(ComWrapper<IScadIpcAngularDimension\>, string\)

Text before the numeric value; at most 4096 characters, without NUL.

```csharp
public static void SetPrefix(this ComWrapper<IScadIpcAngularDimension> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_SetSources_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__System_Int64_System_Int64_"></a> SetSources\(ComWrapper<IScadIpcAngularDimension\>, long, long\)

Bind native sources in the same plane, or detach with -1. Sources must be independent intersecting lines. Rays follow their directed endpoints; the current first-ray radius and sweep direction are retained. No solver constraints are added.

```csharp
public static void SetSources(this ComWrapper<IScadIpcAngularDimension> source, long firstId, long secondId)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`firstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`secondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_SetSuffix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__System_String_"></a> SetSuffix\(ComWrapper<IScadIpcAngularDimension\>, string\)

Text after the numeric value; at most 4096 characters, without NUL.

```csharp
public static void SetSuffix(this ComWrapper<IScadIpcAngularDimension> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_SetUpperTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__System_Double_"></a> SetUpperTolerance\(ComWrapper<IScadIpcAngularDimension\>, double\)

Native upper tolerance value.

```csharp
public static void SetUpperTolerance(this ComWrapper<IScadIpcAngularDimension> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_TryGetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetBold\(ComWrapper<IScadIpcAngularDimension\>, out TResultStatus\)

```csharp
public static bool TryGetBold(this ComWrapper<IScadIpcAngularDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_TryGetDecimals_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetDecimals\(ComWrapper<IScadIpcAngularDimension\>, out TResultStatus\)

```csharp
public static int TryGetDecimals(this ComWrapper<IScadIpcAngularDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_TryGetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontFace\(ComWrapper<IScadIpcAngularDimension\>, out TResultStatus\)

```csharp
public static string TryGetFontFace(this ComWrapper<IScadIpcAngularDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_TryGetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontSize\(ComWrapper<IScadIpcAngularDimension\>, out TResultStatus\)

```csharp
public static double TryGetFontSize(this ComWrapper<IScadIpcAngularDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_TryGetHideValue_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetHideValue\(ComWrapper<IScadIpcAngularDimension\>, out TResultStatus\)

```csharp
public static bool TryGetHideValue(this ComWrapper<IScadIpcAngularDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_TryGetInfo_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetInfo\(ComWrapper<IScadIpcAngularDimension\>, out TResultStatus\)

```csharp
public static TScadApiAngularDimensionInfo TryGetInfo(this ComWrapper<IScadIpcAngularDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiAngularDimensionInfo](SCADAPI.Model.TScadApiAngularDimensionInfo.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_TryGetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetItalic\(ComWrapper<IScadIpcAngularDimension\>, out TResultStatus\)

```csharp
public static bool TryGetItalic(this ComWrapper<IScadIpcAngularDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_TryGetLowerTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetLowerTolerance\(ComWrapper<IScadIpcAngularDimension\>, out TResultStatus\)

```csharp
public static double TryGetLowerTolerance(this ComWrapper<IScadIpcAngularDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_TryGetPrefix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetPrefix\(ComWrapper<IScadIpcAngularDimension\>, out TResultStatus\)

```csharp
public static string TryGetPrefix(this ComWrapper<IScadIpcAngularDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_TryGetSuffix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSuffix\(ComWrapper<IScadIpcAngularDimension\>, out TResultStatus\)

```csharp
public static string TryGetSuffix(this ComWrapper<IScadIpcAngularDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_TryGetUpperTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetUpperTolerance\(ComWrapper<IScadIpcAngularDimension\>, out TResultStatus\)

```csharp
public static double TryGetUpperTolerance(this ComWrapper<IScadIpcAngularDimension> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_TrySetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetBold\(ComWrapper<IScadIpcAngularDimension\>, bool, out TResultStatus\)

```csharp
public static void TrySetBold(this ComWrapper<IScadIpcAngularDimension> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_TrySetDecimals_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetDecimals\(ComWrapper<IScadIpcAngularDimension\>, int, out TResultStatus\)

```csharp
public static void TrySetDecimals(this ComWrapper<IScadIpcAngularDimension> source, int value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_TrySetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontFace\(ComWrapper<IScadIpcAngularDimension\>, string, out TResultStatus\)

```csharp
public static void TrySetFontFace(this ComWrapper<IScadIpcAngularDimension> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_TrySetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontSize\(ComWrapper<IScadIpcAngularDimension\>, double, out TResultStatus\)

```csharp
public static void TrySetFontSize(this ComWrapper<IScadIpcAngularDimension> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_TrySetGeometry_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__SCADAPI_Model_TScadApiAngularDimensionGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetGeometry\(ComWrapper<IScadIpcAngularDimension\>, TScadApiAngularDimensionGeometry, out TResultStatus\)

```csharp
public static void TrySetGeometry(this ComWrapper<IScadIpcAngularDimension> source, TScadApiAngularDimensionGeometry value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`value` [TScadApiAngularDimensionGeometry](SCADAPI.Model.TScadApiAngularDimensionGeometry.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_TrySetHideValue_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetHideValue\(ComWrapper<IScadIpcAngularDimension\>, bool, out TResultStatus\)

```csharp
public static void TrySetHideValue(this ComWrapper<IScadIpcAngularDimension> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_TrySetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetItalic\(ComWrapper<IScadIpcAngularDimension\>, bool, out TResultStatus\)

```csharp
public static void TrySetItalic(this ComWrapper<IScadIpcAngularDimension> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_TrySetLowerTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetLowerTolerance\(ComWrapper<IScadIpcAngularDimension\>, double, out TResultStatus\)

```csharp
public static void TrySetLowerTolerance(this ComWrapper<IScadIpcAngularDimension> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_TrySetPrefix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetPrefix\(ComWrapper<IScadIpcAngularDimension\>, string, out TResultStatus\)

```csharp
public static void TrySetPrefix(this ComWrapper<IScadIpcAngularDimension> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_TrySetSources_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__System_Int64_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetSources\(ComWrapper<IScadIpcAngularDimension\>, long, long, out TResultStatus\)

```csharp
public static void TrySetSources(this ComWrapper<IScadIpcAngularDimension> source, long firstId, long secondId, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`firstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`secondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_TrySetSuffix_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetSuffix\(ComWrapper<IScadIpcAngularDimension\>, string, out TResultStatus\)

```csharp
public static void TrySetSuffix(this ComWrapper<IScadIpcAngularDimension> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcAngularDimensionHelper_TrySetUpperTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcAngularDimension__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetUpperTolerance\(ComWrapper<IScadIpcAngularDimension\>, double, out TResultStatus\)

```csharp
public static void TrySetUpperTolerance(this ComWrapper<IScadIpcAngularDimension> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcAngularDimension](SCADIPC.Model.IScadIpcAngularDimension.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

