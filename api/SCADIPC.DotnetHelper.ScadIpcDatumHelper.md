# <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper"></a> Class ScadIpcDatumHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcDatumHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcDatumHelper](SCADIPC.DotnetHelper.ScadIpcDatumHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_GetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__"></a> GetAngle\(ComWrapper<IScadIpcDatum\>\)

Native angle in radians in the local plane.

```csharp
public static double GetAngle(this ComWrapper<IScadIpcDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_GetBaseX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__"></a> GetBaseX\(ComWrapper<IScadIpcDatum\>\)

Native BaseX coordinate in local plane model units.

```csharp
public static double GetBaseX(this ComWrapper<IScadIpcDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_GetBaseY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__"></a> GetBaseY\(ComWrapper<IScadIpcDatum\>\)

Native BaseY coordinate in local plane model units.

```csharp
public static double GetBaseY(this ComWrapper<IScadIpcDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_GetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__"></a> GetBold\(ComWrapper<IScadIpcDatum\>\)

Native bold font flag.

```csharp
public static bool GetBold(this ComWrapper<IScadIpcDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_GetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__"></a> GetFontFace\(ComWrapper<IScadIpcDatum\>\)

Font face, 1..255 characters without NUL.

```csharp
public static string GetFontFace(this ComWrapper<IScadIpcDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_GetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__"></a> GetFontSize\(ComWrapper<IScadIpcDatum\>\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static double GetFontSize(this ComWrapper<IScadIpcDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_GetFrameX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__"></a> GetFrameX\(ComWrapper<IScadIpcDatum\>\)

Native FrameX coordinate in local plane model units.

```csharp
public static double GetFrameX(this ComWrapper<IScadIpcDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_GetFrameY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__"></a> GetFrameY\(ComWrapper<IScadIpcDatum\>\)

Native FrameY coordinate in local plane model units.

```csharp
public static double GetFrameY(this ComWrapper<IScadIpcDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_GetId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__"></a> GetId\(ComWrapper<IScadIpcDatum\>\)

Drawing-local identity of this live object.

```csharp
public static long GetId(this ComWrapper<IScadIpcDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_GetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__"></a> GetItalic\(ComWrapper<IScadIpcDatum\>\)

Native italic font flag.

```csharp
public static bool GetItalic(this ComWrapper<IScadIpcDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_GetLetter_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__"></a> GetLetter\(ComWrapper<IScadIpcDatum\>\)

Native Letter setting.

```csharp
public static string GetLetter(this ComWrapper<IScadIpcDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_GetOtherSide_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__"></a> GetOtherSide\(ComWrapper<IScadIpcDatum\>\)

Native opposite-side toggle.

```csharp
public static bool GetOtherSide(this ComWrapper<IScadIpcDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_GetSourceId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__"></a> GetSourceId\(ComWrapper<IScadIpcDatum\>\)

Linked native source ID; -1 means detached.

```csharp
public static long GetSourceId(this ComWrapper<IScadIpcDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_SetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__System_Double_"></a> SetAngle\(ComWrapper<IScadIpcDatum\>, double\)

Native angle in radians in the local plane.

```csharp
public static void SetAngle(this ComWrapper<IScadIpcDatum> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_SetBaseX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__System_Double_"></a> SetBaseX\(ComWrapper<IScadIpcDatum\>, double\)

Native BaseX coordinate in local plane model units.

```csharp
public static void SetBaseX(this ComWrapper<IScadIpcDatum> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_SetBaseY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__System_Double_"></a> SetBaseY\(ComWrapper<IScadIpcDatum\>, double\)

Native BaseY coordinate in local plane model units.

```csharp
public static void SetBaseY(this ComWrapper<IScadIpcDatum> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_SetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__System_Boolean_"></a> SetBold\(ComWrapper<IScadIpcDatum\>, bool\)

Native bold font flag.

```csharp
public static void SetBold(this ComWrapper<IScadIpcDatum> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_SetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__System_String_"></a> SetFontFace\(ComWrapper<IScadIpcDatum\>, string\)

Font face, 1..255 characters without NUL.

```csharp
public static void SetFontFace(this ComWrapper<IScadIpcDatum> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_SetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__System_Double_"></a> SetFontSize\(ComWrapper<IScadIpcDatum\>, double\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static void SetFontSize(this ComWrapper<IScadIpcDatum> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_SetFrameX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__System_Double_"></a> SetFrameX\(ComWrapper<IScadIpcDatum\>, double\)

Native FrameX coordinate in local plane model units.

```csharp
public static void SetFrameX(this ComWrapper<IScadIpcDatum> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_SetFrameY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__System_Double_"></a> SetFrameY\(ComWrapper<IScadIpcDatum\>, double\)

Native FrameY coordinate in local plane model units.

```csharp
public static void SetFrameY(this ComWrapper<IScadIpcDatum> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_SetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__System_Boolean_"></a> SetItalic\(ComWrapper<IScadIpcDatum\>, bool\)

Native italic font flag.

```csharp
public static void SetItalic(this ComWrapper<IScadIpcDatum> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_SetLetter_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__System_String_"></a> SetLetter\(ComWrapper<IScadIpcDatum\>, string\)

Native Letter setting.

```csharp
public static void SetLetter(this ComWrapper<IScadIpcDatum> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_SetOtherSide_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__System_Boolean_"></a> SetOtherSide\(ComWrapper<IScadIpcDatum\>, bool\)

Native opposite-side toggle.

```csharp
public static void SetOtherSide(this ComWrapper<IScadIpcDatum> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_SetSource_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__System_Int64_"></a> SetSource\(ComWrapper<IScadIpcDatum\>, long\)

```csharp
public static void SetSource(this ComWrapper<IScadIpcDatum> source, long id)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_TryGetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetAngle\(ComWrapper<IScadIpcDatum\>, out TResultStatus\)

```csharp
public static double TryGetAngle(this ComWrapper<IScadIpcDatum> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_TryGetBaseX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetBaseX\(ComWrapper<IScadIpcDatum\>, out TResultStatus\)

```csharp
public static double TryGetBaseX(this ComWrapper<IScadIpcDatum> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_TryGetBaseY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetBaseY\(ComWrapper<IScadIpcDatum\>, out TResultStatus\)

```csharp
public static double TryGetBaseY(this ComWrapper<IScadIpcDatum> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_TryGetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetBold\(ComWrapper<IScadIpcDatum\>, out TResultStatus\)

```csharp
public static bool TryGetBold(this ComWrapper<IScadIpcDatum> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_TryGetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontFace\(ComWrapper<IScadIpcDatum\>, out TResultStatus\)

```csharp
public static string TryGetFontFace(this ComWrapper<IScadIpcDatum> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_TryGetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontSize\(ComWrapper<IScadIpcDatum\>, out TResultStatus\)

```csharp
public static double TryGetFontSize(this ComWrapper<IScadIpcDatum> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_TryGetFrameX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFrameX\(ComWrapper<IScadIpcDatum\>, out TResultStatus\)

```csharp
public static double TryGetFrameX(this ComWrapper<IScadIpcDatum> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_TryGetFrameY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFrameY\(ComWrapper<IScadIpcDatum\>, out TResultStatus\)

```csharp
public static double TryGetFrameY(this ComWrapper<IScadIpcDatum> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_TryGetId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetId\(ComWrapper<IScadIpcDatum\>, out TResultStatus\)

```csharp
public static long TryGetId(this ComWrapper<IScadIpcDatum> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_TryGetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetItalic\(ComWrapper<IScadIpcDatum\>, out TResultStatus\)

```csharp
public static bool TryGetItalic(this ComWrapper<IScadIpcDatum> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_TryGetLetter_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetLetter\(ComWrapper<IScadIpcDatum\>, out TResultStatus\)

```csharp
public static string TryGetLetter(this ComWrapper<IScadIpcDatum> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_TryGetOtherSide_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetOtherSide\(ComWrapper<IScadIpcDatum\>, out TResultStatus\)

```csharp
public static bool TryGetOtherSide(this ComWrapper<IScadIpcDatum> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_TryGetSourceId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSourceId\(ComWrapper<IScadIpcDatum\>, out TResultStatus\)

```csharp
public static long TryGetSourceId(this ComWrapper<IScadIpcDatum> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_TrySetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetAngle\(ComWrapper<IScadIpcDatum\>, double, out TResultStatus\)

```csharp
public static void TrySetAngle(this ComWrapper<IScadIpcDatum> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_TrySetBaseX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetBaseX\(ComWrapper<IScadIpcDatum\>, double, out TResultStatus\)

```csharp
public static void TrySetBaseX(this ComWrapper<IScadIpcDatum> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_TrySetBaseY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetBaseY\(ComWrapper<IScadIpcDatum\>, double, out TResultStatus\)

```csharp
public static void TrySetBaseY(this ComWrapper<IScadIpcDatum> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_TrySetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetBold\(ComWrapper<IScadIpcDatum\>, bool, out TResultStatus\)

```csharp
public static void TrySetBold(this ComWrapper<IScadIpcDatum> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_TrySetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontFace\(ComWrapper<IScadIpcDatum\>, string, out TResultStatus\)

```csharp
public static void TrySetFontFace(this ComWrapper<IScadIpcDatum> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_TrySetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontSize\(ComWrapper<IScadIpcDatum\>, double, out TResultStatus\)

```csharp
public static void TrySetFontSize(this ComWrapper<IScadIpcDatum> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_TrySetFrameX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFrameX\(ComWrapper<IScadIpcDatum\>, double, out TResultStatus\)

```csharp
public static void TrySetFrameX(this ComWrapper<IScadIpcDatum> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_TrySetFrameY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFrameY\(ComWrapper<IScadIpcDatum\>, double, out TResultStatus\)

```csharp
public static void TrySetFrameY(this ComWrapper<IScadIpcDatum> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_TrySetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetItalic\(ComWrapper<IScadIpcDatum\>, bool, out TResultStatus\)

```csharp
public static void TrySetItalic(this ComWrapper<IScadIpcDatum> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_TrySetLetter_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetLetter\(ComWrapper<IScadIpcDatum\>, string, out TResultStatus\)

```csharp
public static void TrySetLetter(this ComWrapper<IScadIpcDatum> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_TrySetOtherSide_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetOtherSide\(ComWrapper<IScadIpcDatum\>, bool, out TResultStatus\)

```csharp
public static void TrySetOtherSide(this ComWrapper<IScadIpcDatum> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumHelper_TrySetSource_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatum__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetSource\(ComWrapper<IScadIpcDatum\>, long, out TResultStatus\)

```csharp
public static void TrySetSource(this ComWrapper<IScadIpcDatum> source, long id, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatum](SCADIPC.Model.IScadIpcDatum.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

