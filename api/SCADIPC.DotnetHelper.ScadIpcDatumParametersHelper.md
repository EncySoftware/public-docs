# <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper"></a> Class ScadIpcDatumParametersHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcDatumParametersHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcDatumParametersHelper](SCADIPC.DotnetHelper.ScadIpcDatumParametersHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_GetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__"></a> GetAngle\(ComWrapper<IScadIpcDatumParameters\>\)

Native angle in radians in the local plane.

```csharp
public static double GetAngle(this ComWrapper<IScadIpcDatumParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_GetBaseX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__"></a> GetBaseX\(ComWrapper<IScadIpcDatumParameters\>\)

Native BaseX coordinate in local plane model units.

```csharp
public static double GetBaseX(this ComWrapper<IScadIpcDatumParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_GetBaseY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__"></a> GetBaseY\(ComWrapper<IScadIpcDatumParameters\>\)

Native BaseY coordinate in local plane model units.

```csharp
public static double GetBaseY(this ComWrapper<IScadIpcDatumParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_GetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__"></a> GetBold\(ComWrapper<IScadIpcDatumParameters\>\)

Native bold font flag.

```csharp
public static bool GetBold(this ComWrapper<IScadIpcDatumParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_GetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__"></a> GetFontFace\(ComWrapper<IScadIpcDatumParameters\>\)

Font face, 1..255 characters without NUL.

```csharp
public static string GetFontFace(this ComWrapper<IScadIpcDatumParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_GetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__"></a> GetFontSize\(ComWrapper<IScadIpcDatumParameters\>\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static double GetFontSize(this ComWrapper<IScadIpcDatumParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_GetFrameX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__"></a> GetFrameX\(ComWrapper<IScadIpcDatumParameters\>\)

Native FrameX coordinate in local plane model units.

```csharp
public static double GetFrameX(this ComWrapper<IScadIpcDatumParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_GetFrameY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__"></a> GetFrameY\(ComWrapper<IScadIpcDatumParameters\>\)

Native FrameY coordinate in local plane model units.

```csharp
public static double GetFrameY(this ComWrapper<IScadIpcDatumParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_GetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__"></a> GetItalic\(ComWrapper<IScadIpcDatumParameters\>\)

Native italic font flag.

```csharp
public static bool GetItalic(this ComWrapper<IScadIpcDatumParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_GetLetter_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__"></a> GetLetter\(ComWrapper<IScadIpcDatumParameters\>\)

Native Letter setting.

```csharp
public static string GetLetter(this ComWrapper<IScadIpcDatumParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_GetOtherSide_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__"></a> GetOtherSide\(ComWrapper<IScadIpcDatumParameters\>\)

Native opposite-side toggle.

```csharp
public static bool GetOtherSide(this ComWrapper<IScadIpcDatumParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_SetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__System_Double_"></a> SetAngle\(ComWrapper<IScadIpcDatumParameters\>, double\)

Native angle in radians in the local plane.

```csharp
public static void SetAngle(this ComWrapper<IScadIpcDatumParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_SetBaseX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__System_Double_"></a> SetBaseX\(ComWrapper<IScadIpcDatumParameters\>, double\)

Native BaseX coordinate in local plane model units.

```csharp
public static void SetBaseX(this ComWrapper<IScadIpcDatumParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_SetBaseY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__System_Double_"></a> SetBaseY\(ComWrapper<IScadIpcDatumParameters\>, double\)

Native BaseY coordinate in local plane model units.

```csharp
public static void SetBaseY(this ComWrapper<IScadIpcDatumParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_SetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__System_Boolean_"></a> SetBold\(ComWrapper<IScadIpcDatumParameters\>, bool\)

Native bold font flag.

```csharp
public static void SetBold(this ComWrapper<IScadIpcDatumParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_SetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__System_String_"></a> SetFontFace\(ComWrapper<IScadIpcDatumParameters\>, string\)

Font face, 1..255 characters without NUL.

```csharp
public static void SetFontFace(this ComWrapper<IScadIpcDatumParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_SetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__System_Double_"></a> SetFontSize\(ComWrapper<IScadIpcDatumParameters\>, double\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static void SetFontSize(this ComWrapper<IScadIpcDatumParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_SetFrameX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__System_Double_"></a> SetFrameX\(ComWrapper<IScadIpcDatumParameters\>, double\)

Native FrameX coordinate in local plane model units.

```csharp
public static void SetFrameX(this ComWrapper<IScadIpcDatumParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_SetFrameY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__System_Double_"></a> SetFrameY\(ComWrapper<IScadIpcDatumParameters\>, double\)

Native FrameY coordinate in local plane model units.

```csharp
public static void SetFrameY(this ComWrapper<IScadIpcDatumParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_SetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__System_Boolean_"></a> SetItalic\(ComWrapper<IScadIpcDatumParameters\>, bool\)

Native italic font flag.

```csharp
public static void SetItalic(this ComWrapper<IScadIpcDatumParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_SetLetter_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__System_String_"></a> SetLetter\(ComWrapper<IScadIpcDatumParameters\>, string\)

Native Letter setting.

```csharp
public static void SetLetter(this ComWrapper<IScadIpcDatumParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_SetOtherSide_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__System_Boolean_"></a> SetOtherSide\(ComWrapper<IScadIpcDatumParameters\>, bool\)

Native opposite-side toggle.

```csharp
public static void SetOtherSide(this ComWrapper<IScadIpcDatumParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_TryGetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetAngle\(ComWrapper<IScadIpcDatumParameters\>, out TResultStatus\)

```csharp
public static double TryGetAngle(this ComWrapper<IScadIpcDatumParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_TryGetBaseX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetBaseX\(ComWrapper<IScadIpcDatumParameters\>, out TResultStatus\)

```csharp
public static double TryGetBaseX(this ComWrapper<IScadIpcDatumParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_TryGetBaseY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetBaseY\(ComWrapper<IScadIpcDatumParameters\>, out TResultStatus\)

```csharp
public static double TryGetBaseY(this ComWrapper<IScadIpcDatumParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_TryGetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetBold\(ComWrapper<IScadIpcDatumParameters\>, out TResultStatus\)

```csharp
public static bool TryGetBold(this ComWrapper<IScadIpcDatumParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_TryGetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontFace\(ComWrapper<IScadIpcDatumParameters\>, out TResultStatus\)

```csharp
public static string TryGetFontFace(this ComWrapper<IScadIpcDatumParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_TryGetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontSize\(ComWrapper<IScadIpcDatumParameters\>, out TResultStatus\)

```csharp
public static double TryGetFontSize(this ComWrapper<IScadIpcDatumParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_TryGetFrameX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFrameX\(ComWrapper<IScadIpcDatumParameters\>, out TResultStatus\)

```csharp
public static double TryGetFrameX(this ComWrapper<IScadIpcDatumParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_TryGetFrameY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFrameY\(ComWrapper<IScadIpcDatumParameters\>, out TResultStatus\)

```csharp
public static double TryGetFrameY(this ComWrapper<IScadIpcDatumParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_TryGetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetItalic\(ComWrapper<IScadIpcDatumParameters\>, out TResultStatus\)

```csharp
public static bool TryGetItalic(this ComWrapper<IScadIpcDatumParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_TryGetLetter_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetLetter\(ComWrapper<IScadIpcDatumParameters\>, out TResultStatus\)

```csharp
public static string TryGetLetter(this ComWrapper<IScadIpcDatumParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_TryGetOtherSide_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetOtherSide\(ComWrapper<IScadIpcDatumParameters\>, out TResultStatus\)

```csharp
public static bool TryGetOtherSide(this ComWrapper<IScadIpcDatumParameters> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_TrySetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetAngle\(ComWrapper<IScadIpcDatumParameters\>, double, out TResultStatus\)

```csharp
public static void TrySetAngle(this ComWrapper<IScadIpcDatumParameters> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_TrySetBaseX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetBaseX\(ComWrapper<IScadIpcDatumParameters\>, double, out TResultStatus\)

```csharp
public static void TrySetBaseX(this ComWrapper<IScadIpcDatumParameters> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_TrySetBaseY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetBaseY\(ComWrapper<IScadIpcDatumParameters\>, double, out TResultStatus\)

```csharp
public static void TrySetBaseY(this ComWrapper<IScadIpcDatumParameters> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_TrySetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetBold\(ComWrapper<IScadIpcDatumParameters\>, bool, out TResultStatus\)

```csharp
public static void TrySetBold(this ComWrapper<IScadIpcDatumParameters> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_TrySetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontFace\(ComWrapper<IScadIpcDatumParameters\>, string, out TResultStatus\)

```csharp
public static void TrySetFontFace(this ComWrapper<IScadIpcDatumParameters> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_TrySetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontSize\(ComWrapper<IScadIpcDatumParameters\>, double, out TResultStatus\)

```csharp
public static void TrySetFontSize(this ComWrapper<IScadIpcDatumParameters> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_TrySetFrameX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFrameX\(ComWrapper<IScadIpcDatumParameters\>, double, out TResultStatus\)

```csharp
public static void TrySetFrameX(this ComWrapper<IScadIpcDatumParameters> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_TrySetFrameY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFrameY\(ComWrapper<IScadIpcDatumParameters\>, double, out TResultStatus\)

```csharp
public static void TrySetFrameY(this ComWrapper<IScadIpcDatumParameters> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_TrySetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetItalic\(ComWrapper<IScadIpcDatumParameters\>, bool, out TResultStatus\)

```csharp
public static void TrySetItalic(this ComWrapper<IScadIpcDatumParameters> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_TrySetLetter_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetLetter\(ComWrapper<IScadIpcDatumParameters\>, string, out TResultStatus\)

```csharp
public static void TrySetLetter(this ComWrapper<IScadIpcDatumParameters> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcDatumParametersHelper_TrySetOtherSide_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcDatumParameters__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetOtherSide\(ComWrapper<IScadIpcDatumParameters\>, bool, out TResultStatus\)

```csharp
public static void TrySetOtherSide(this ComWrapper<IScadIpcDatumParameters> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcDatumParameters](SCADIPC.Model.IScadIpcDatumParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

