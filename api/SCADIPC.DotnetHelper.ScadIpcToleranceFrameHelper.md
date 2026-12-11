# <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper"></a> Class ScadIpcToleranceFrameHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcToleranceFrameHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcToleranceFrameHelper](SCADIPC.DotnetHelper.ScadIpcToleranceFrameHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_GetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__"></a> GetBold\(ComWrapper<IScadIpcToleranceFrame\>\)

Native bold font flag.

```csharp
public static bool GetBold(this ComWrapper<IScadIpcToleranceFrame> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_GetCharacteristic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__"></a> GetCharacteristic\(ComWrapper<IScadIpcToleranceFrame\>\)

Native Characteristic setting.

```csharp
public static TScadApiToleranceCharacteristic GetCharacteristic(this ComWrapper<IScadIpcToleranceFrame> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

#### Returns

 [TScadApiToleranceCharacteristic](SCADAPI.Model.TScadApiToleranceCharacteristic.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_GetDatum1_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__"></a> GetDatum1\(ComWrapper<IScadIpcToleranceFrame\>\)

Native Datum1 setting.

```csharp
public static string GetDatum1(this ComWrapper<IScadIpcToleranceFrame> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_GetDatum2_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__"></a> GetDatum2\(ComWrapper<IScadIpcToleranceFrame\>\)

Native Datum2 setting.

```csharp
public static string GetDatum2(this ComWrapper<IScadIpcToleranceFrame> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_GetDatum3_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__"></a> GetDatum3\(ComWrapper<IScadIpcToleranceFrame\>\)

Native Datum3 setting.

```csharp
public static string GetDatum3(this ComWrapper<IScadIpcToleranceFrame> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_GetDiameterZone_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__"></a> GetDiameterZone\(ComWrapper<IScadIpcToleranceFrame\>\)

Native DiameterZone setting.

```csharp
public static bool GetDiameterZone(this ComWrapper<IScadIpcToleranceFrame> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_GetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__"></a> GetFontFace\(ComWrapper<IScadIpcToleranceFrame\>\)

Font face, 1..255 characters without NUL.

```csharp
public static string GetFontFace(this ComWrapper<IScadIpcToleranceFrame> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_GetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__"></a> GetFontSize\(ComWrapper<IScadIpcToleranceFrame\>\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static double GetFontSize(this ComWrapper<IScadIpcToleranceFrame> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_GetFrameX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__"></a> GetFrameX\(ComWrapper<IScadIpcToleranceFrame\>\)

Native FrameX coordinate in local plane model units.

```csharp
public static double GetFrameX(this ComWrapper<IScadIpcToleranceFrame> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_GetFrameY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__"></a> GetFrameY\(ComWrapper<IScadIpcToleranceFrame\>\)

Native FrameY coordinate in local plane model units.

```csharp
public static double GetFrameY(this ComWrapper<IScadIpcToleranceFrame> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_GetId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__"></a> GetId\(ComWrapper<IScadIpcToleranceFrame\>\)

Drawing-local identity of this live object.

```csharp
public static long GetId(this ComWrapper<IScadIpcToleranceFrame> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_GetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__"></a> GetItalic\(ComWrapper<IScadIpcToleranceFrame\>\)

Native italic font flag.

```csharp
public static bool GetItalic(this ComWrapper<IScadIpcToleranceFrame> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_GetModifier_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__"></a> GetModifier\(ComWrapper<IScadIpcToleranceFrame\>\)

Native Modifier setting.

```csharp
public static TScadApiToleranceModifier GetModifier(this ComWrapper<IScadIpcToleranceFrame> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

#### Returns

 [TScadApiToleranceModifier](SCADAPI.Model.TScadApiToleranceModifier.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_GetSourceId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__"></a> GetSourceId\(ComWrapper<IScadIpcToleranceFrame\>\)

Linked native source ID; -1 means detached.

```csharp
public static long GetSourceId(this ComWrapper<IScadIpcToleranceFrame> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_GetTipX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__"></a> GetTipX\(ComWrapper<IScadIpcToleranceFrame\>\)

Native TipX coordinate in local plane model units.

```csharp
public static double GetTipX(this ComWrapper<IScadIpcToleranceFrame> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_GetTipY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__"></a> GetTipY\(ComWrapper<IScadIpcToleranceFrame\>\)

Native TipY coordinate in local plane model units.

```csharp
public static double GetTipY(this ComWrapper<IScadIpcToleranceFrame> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_GetTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__"></a> GetTolerance\(ComWrapper<IScadIpcToleranceFrame\>\)

Native Tolerance setting.

```csharp
public static string GetTolerance(this ComWrapper<IScadIpcToleranceFrame> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_GetWithLeader_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__"></a> GetWithLeader\(ComWrapper<IScadIpcToleranceFrame\>\)

Whether the native frame has a leader.

```csharp
public static bool GetWithLeader(this ComWrapper<IScadIpcToleranceFrame> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_SetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_Boolean_"></a> SetBold\(ComWrapper<IScadIpcToleranceFrame\>, bool\)

Native bold font flag.

```csharp
public static void SetBold(this ComWrapper<IScadIpcToleranceFrame> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_SetCharacteristic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__SCADAPI_Model_TScadApiToleranceCharacteristic_"></a> SetCharacteristic\(ComWrapper<IScadIpcToleranceFrame\>, TScadApiToleranceCharacteristic\)

Native Characteristic setting.

```csharp
public static void SetCharacteristic(this ComWrapper<IScadIpcToleranceFrame> source, TScadApiToleranceCharacteristic value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [TScadApiToleranceCharacteristic](SCADAPI.Model.TScadApiToleranceCharacteristic.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_SetDatum1_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_String_"></a> SetDatum1\(ComWrapper<IScadIpcToleranceFrame\>, string\)

Native Datum1 setting.

```csharp
public static void SetDatum1(this ComWrapper<IScadIpcToleranceFrame> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_SetDatum2_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_String_"></a> SetDatum2\(ComWrapper<IScadIpcToleranceFrame\>, string\)

Native Datum2 setting.

```csharp
public static void SetDatum2(this ComWrapper<IScadIpcToleranceFrame> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_SetDatum3_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_String_"></a> SetDatum3\(ComWrapper<IScadIpcToleranceFrame\>, string\)

Native Datum3 setting.

```csharp
public static void SetDatum3(this ComWrapper<IScadIpcToleranceFrame> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_SetDiameterZone_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_Boolean_"></a> SetDiameterZone\(ComWrapper<IScadIpcToleranceFrame\>, bool\)

Native DiameterZone setting.

```csharp
public static void SetDiameterZone(this ComWrapper<IScadIpcToleranceFrame> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_SetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_String_"></a> SetFontFace\(ComWrapper<IScadIpcToleranceFrame\>, string\)

Font face, 1..255 characters without NUL.

```csharp
public static void SetFontFace(this ComWrapper<IScadIpcToleranceFrame> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_SetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_Double_"></a> SetFontSize\(ComWrapper<IScadIpcToleranceFrame\>, double\)

Font size in model units, [1e-4,1e4], stored at Single precision.

```csharp
public static void SetFontSize(this ComWrapper<IScadIpcToleranceFrame> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_SetFrameX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_Double_"></a> SetFrameX\(ComWrapper<IScadIpcToleranceFrame\>, double\)

Native FrameX coordinate in local plane model units.

```csharp
public static void SetFrameX(this ComWrapper<IScadIpcToleranceFrame> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_SetFrameY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_Double_"></a> SetFrameY\(ComWrapper<IScadIpcToleranceFrame\>, double\)

Native FrameY coordinate in local plane model units.

```csharp
public static void SetFrameY(this ComWrapper<IScadIpcToleranceFrame> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_SetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_Boolean_"></a> SetItalic\(ComWrapper<IScadIpcToleranceFrame\>, bool\)

Native italic font flag.

```csharp
public static void SetItalic(this ComWrapper<IScadIpcToleranceFrame> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_SetModifier_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__SCADAPI_Model_TScadApiToleranceModifier_"></a> SetModifier\(ComWrapper<IScadIpcToleranceFrame\>, TScadApiToleranceModifier\)

Native Modifier setting.

```csharp
public static void SetModifier(this ComWrapper<IScadIpcToleranceFrame> source, TScadApiToleranceModifier value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [TScadApiToleranceModifier](SCADAPI.Model.TScadApiToleranceModifier.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_SetSource_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_Int64_"></a> SetSource\(ComWrapper<IScadIpcToleranceFrame\>, long\)

```csharp
public static void SetSource(this ComWrapper<IScadIpcToleranceFrame> source, long id)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_SetTipX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_Double_"></a> SetTipX\(ComWrapper<IScadIpcToleranceFrame\>, double\)

Native TipX coordinate in local plane model units.

```csharp
public static void SetTipX(this ComWrapper<IScadIpcToleranceFrame> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_SetTipY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_Double_"></a> SetTipY\(ComWrapper<IScadIpcToleranceFrame\>, double\)

Native TipY coordinate in local plane model units.

```csharp
public static void SetTipY(this ComWrapper<IScadIpcToleranceFrame> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_SetTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_String_"></a> SetTolerance\(ComWrapper<IScadIpcToleranceFrame\>, string\)

Native Tolerance setting.

```csharp
public static void SetTolerance(this ComWrapper<IScadIpcToleranceFrame> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TryGetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetBold\(ComWrapper<IScadIpcToleranceFrame\>, out TResultStatus\)

```csharp
public static bool TryGetBold(this ComWrapper<IScadIpcToleranceFrame> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TryGetCharacteristic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetCharacteristic\(ComWrapper<IScadIpcToleranceFrame\>, out TResultStatus\)

```csharp
public static TScadApiToleranceCharacteristic TryGetCharacteristic(this ComWrapper<IScadIpcToleranceFrame> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiToleranceCharacteristic](SCADAPI.Model.TScadApiToleranceCharacteristic.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TryGetDatum1_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetDatum1\(ComWrapper<IScadIpcToleranceFrame\>, out TResultStatus\)

```csharp
public static string TryGetDatum1(this ComWrapper<IScadIpcToleranceFrame> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TryGetDatum2_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetDatum2\(ComWrapper<IScadIpcToleranceFrame\>, out TResultStatus\)

```csharp
public static string TryGetDatum2(this ComWrapper<IScadIpcToleranceFrame> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TryGetDatum3_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetDatum3\(ComWrapper<IScadIpcToleranceFrame\>, out TResultStatus\)

```csharp
public static string TryGetDatum3(this ComWrapper<IScadIpcToleranceFrame> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TryGetDiameterZone_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetDiameterZone\(ComWrapper<IScadIpcToleranceFrame\>, out TResultStatus\)

```csharp
public static bool TryGetDiameterZone(this ComWrapper<IScadIpcToleranceFrame> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TryGetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontFace\(ComWrapper<IScadIpcToleranceFrame\>, out TResultStatus\)

```csharp
public static string TryGetFontFace(this ComWrapper<IScadIpcToleranceFrame> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TryGetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFontSize\(ComWrapper<IScadIpcToleranceFrame\>, out TResultStatus\)

```csharp
public static double TryGetFontSize(this ComWrapper<IScadIpcToleranceFrame> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TryGetFrameX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFrameX\(ComWrapper<IScadIpcToleranceFrame\>, out TResultStatus\)

```csharp
public static double TryGetFrameX(this ComWrapper<IScadIpcToleranceFrame> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TryGetFrameY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFrameY\(ComWrapper<IScadIpcToleranceFrame\>, out TResultStatus\)

```csharp
public static double TryGetFrameY(this ComWrapper<IScadIpcToleranceFrame> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TryGetId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetId\(ComWrapper<IScadIpcToleranceFrame\>, out TResultStatus\)

```csharp
public static long TryGetId(this ComWrapper<IScadIpcToleranceFrame> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TryGetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetItalic\(ComWrapper<IScadIpcToleranceFrame\>, out TResultStatus\)

```csharp
public static bool TryGetItalic(this ComWrapper<IScadIpcToleranceFrame> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TryGetModifier_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetModifier\(ComWrapper<IScadIpcToleranceFrame\>, out TResultStatus\)

```csharp
public static TScadApiToleranceModifier TryGetModifier(this ComWrapper<IScadIpcToleranceFrame> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiToleranceModifier](SCADAPI.Model.TScadApiToleranceModifier.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TryGetSourceId_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSourceId\(ComWrapper<IScadIpcToleranceFrame\>, out TResultStatus\)

```csharp
public static long TryGetSourceId(this ComWrapper<IScadIpcToleranceFrame> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TryGetTipX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetTipX\(ComWrapper<IScadIpcToleranceFrame\>, out TResultStatus\)

```csharp
public static double TryGetTipX(this ComWrapper<IScadIpcToleranceFrame> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TryGetTipY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetTipY\(ComWrapper<IScadIpcToleranceFrame\>, out TResultStatus\)

```csharp
public static double TryGetTipY(this ComWrapper<IScadIpcToleranceFrame> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TryGetTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetTolerance\(ComWrapper<IScadIpcToleranceFrame\>, out TResultStatus\)

```csharp
public static string TryGetTolerance(this ComWrapper<IScadIpcToleranceFrame> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TryGetWithLeader_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetWithLeader\(ComWrapper<IScadIpcToleranceFrame\>, out TResultStatus\)

```csharp
public static bool TryGetWithLeader(this ComWrapper<IScadIpcToleranceFrame> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TrySetBold_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetBold\(ComWrapper<IScadIpcToleranceFrame\>, bool, out TResultStatus\)

```csharp
public static void TrySetBold(this ComWrapper<IScadIpcToleranceFrame> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TrySetCharacteristic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__SCADAPI_Model_TScadApiToleranceCharacteristic_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetCharacteristic\(ComWrapper<IScadIpcToleranceFrame\>, TScadApiToleranceCharacteristic, out TResultStatus\)

```csharp
public static void TrySetCharacteristic(this ComWrapper<IScadIpcToleranceFrame> source, TScadApiToleranceCharacteristic value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [TScadApiToleranceCharacteristic](SCADAPI.Model.TScadApiToleranceCharacteristic.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TrySetDatum1_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetDatum1\(ComWrapper<IScadIpcToleranceFrame\>, string, out TResultStatus\)

```csharp
public static void TrySetDatum1(this ComWrapper<IScadIpcToleranceFrame> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TrySetDatum2_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetDatum2\(ComWrapper<IScadIpcToleranceFrame\>, string, out TResultStatus\)

```csharp
public static void TrySetDatum2(this ComWrapper<IScadIpcToleranceFrame> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TrySetDatum3_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetDatum3\(ComWrapper<IScadIpcToleranceFrame\>, string, out TResultStatus\)

```csharp
public static void TrySetDatum3(this ComWrapper<IScadIpcToleranceFrame> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TrySetDiameterZone_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetDiameterZone\(ComWrapper<IScadIpcToleranceFrame\>, bool, out TResultStatus\)

```csharp
public static void TrySetDiameterZone(this ComWrapper<IScadIpcToleranceFrame> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TrySetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontFace\(ComWrapper<IScadIpcToleranceFrame\>, string, out TResultStatus\)

```csharp
public static void TrySetFontFace(this ComWrapper<IScadIpcToleranceFrame> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TrySetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFontSize\(ComWrapper<IScadIpcToleranceFrame\>, double, out TResultStatus\)

```csharp
public static void TrySetFontSize(this ComWrapper<IScadIpcToleranceFrame> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TrySetFrameX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFrameX\(ComWrapper<IScadIpcToleranceFrame\>, double, out TResultStatus\)

```csharp
public static void TrySetFrameX(this ComWrapper<IScadIpcToleranceFrame> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TrySetFrameY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFrameY\(ComWrapper<IScadIpcToleranceFrame\>, double, out TResultStatus\)

```csharp
public static void TrySetFrameY(this ComWrapper<IScadIpcToleranceFrame> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TrySetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetItalic\(ComWrapper<IScadIpcToleranceFrame\>, bool, out TResultStatus\)

```csharp
public static void TrySetItalic(this ComWrapper<IScadIpcToleranceFrame> source, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TrySetModifier_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__SCADAPI_Model_TScadApiToleranceModifier_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetModifier\(ComWrapper<IScadIpcToleranceFrame\>, TScadApiToleranceModifier, out TResultStatus\)

```csharp
public static void TrySetModifier(this ComWrapper<IScadIpcToleranceFrame> source, TScadApiToleranceModifier value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [TScadApiToleranceModifier](SCADAPI.Model.TScadApiToleranceModifier.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TrySetSource_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetSource\(ComWrapper<IScadIpcToleranceFrame\>, long, out TResultStatus\)

```csharp
public static void TrySetSource(this ComWrapper<IScadIpcToleranceFrame> source, long id, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TrySetTipX_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetTipX\(ComWrapper<IScadIpcToleranceFrame\>, double, out TResultStatus\)

```csharp
public static void TrySetTipX(this ComWrapper<IScadIpcToleranceFrame> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TrySetTipY_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetTipY\(ComWrapper<IScadIpcToleranceFrame\>, double, out TResultStatus\)

```csharp
public static void TrySetTipY(this ComWrapper<IScadIpcToleranceFrame> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcToleranceFrameHelper_TrySetTolerance_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcToleranceFrame__System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetTolerance\(ComWrapper<IScadIpcToleranceFrame\>, string, out TResultStatus\)

```csharp
public static void TrySetTolerance(this ComWrapper<IScadIpcToleranceFrame> source, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcToleranceFrame](SCADIPC.Model.IScadIpcToleranceFrame.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

