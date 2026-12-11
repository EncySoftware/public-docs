# <a id="SCADAPI_DotnetHelper_ScadDatumHelper"></a> Class ScadDatumHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Native datum annotation and model epoch lifetime.

```csharp
public static class ScadDatumHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadDatumHelper](SCADAPI.DotnetHelper.ScadDatumHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_GetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__"></a> GetAngle\(ComWrapper<IScadApiDatum\>\)

Read Angle through its COM property.

```csharp
public static double GetAngle(this ComWrapper<IScadApiDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_GetBaseX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__"></a> GetBaseX\(ComWrapper<IScadApiDatum\>\)

Read BaseX through its COM property.

```csharp
public static double GetBaseX(this ComWrapper<IScadApiDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_GetBaseY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__"></a> GetBaseY\(ComWrapper<IScadApiDatum\>\)

Read BaseY through its COM property.

```csharp
public static double GetBaseY(this ComWrapper<IScadApiDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_GetBold_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__"></a> GetBold\(ComWrapper<IScadApiDatum\>\)

Read Bold through its COM property.

```csharp
public static bool GetBold(this ComWrapper<IScadApiDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_GetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__"></a> GetFontFace\(ComWrapper<IScadApiDatum\>\)

Read FontFace through its COM property.

```csharp
public static string GetFontFace(this ComWrapper<IScadApiDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_GetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__"></a> GetFontSize\(ComWrapper<IScadApiDatum\>\)

Read FontSize through its COM property.

```csharp
public static double GetFontSize(this ComWrapper<IScadApiDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_GetFrameX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__"></a> GetFrameX\(ComWrapper<IScadApiDatum\>\)

Read FrameX through its COM property.

```csharp
public static double GetFrameX(this ComWrapper<IScadApiDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_GetFrameY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__"></a> GetFrameY\(ComWrapper<IScadApiDatum\>\)

Read FrameY through its COM property.

```csharp
public static double GetFrameY(this ComWrapper<IScadApiDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_GetId_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__"></a> GetId\(ComWrapper<IScadApiDatum\>\)

Read Id from the live annotation.

```csharp
public static long GetId(this ComWrapper<IScadApiDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_GetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__"></a> GetItalic\(ComWrapper<IScadApiDatum\>\)

Read Italic through its COM property.

```csharp
public static bool GetItalic(this ComWrapper<IScadApiDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_GetLetter_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__"></a> GetLetter\(ComWrapper<IScadApiDatum\>\)

Read Letter through its COM property.

```csharp
public static string GetLetter(this ComWrapper<IScadApiDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_GetOtherSide_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__"></a> GetOtherSide\(ComWrapper<IScadApiDatum\>\)

Read OtherSide through its COM property.

```csharp
public static bool GetOtherSide(this ComWrapper<IScadApiDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_GetSourceId_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__"></a> GetSourceId\(ComWrapper<IScadApiDatum\>\)

Read SourceId from the live annotation.

```csharp
public static long GetSourceId(this ComWrapper<IScadApiDatum> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_SetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__System_Double_"></a> SetAngle\(ComWrapper<IScadApiDatum\>, double\)

Set Angle through its COM property; failures raise a COM exception.

```csharp
public static void SetAngle(this ComWrapper<IScadApiDatum> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_SetBaseX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__System_Double_"></a> SetBaseX\(ComWrapper<IScadApiDatum\>, double\)

Set BaseX through its COM property; failures raise a COM exception.

```csharp
public static void SetBaseX(this ComWrapper<IScadApiDatum> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_SetBaseY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__System_Double_"></a> SetBaseY\(ComWrapper<IScadApiDatum\>, double\)

Set BaseY through its COM property; failures raise a COM exception.

```csharp
public static void SetBaseY(this ComWrapper<IScadApiDatum> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_SetBold_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__System_Boolean_"></a> SetBold\(ComWrapper<IScadApiDatum\>, bool\)

Set Bold through its COM property; failures raise a COM exception.

```csharp
public static void SetBold(this ComWrapper<IScadApiDatum> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_SetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__System_String_"></a> SetFontFace\(ComWrapper<IScadApiDatum\>, string\)

Set FontFace through its COM property; failures raise a COM exception.

```csharp
public static void SetFontFace(this ComWrapper<IScadApiDatum> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_SetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__System_Double_"></a> SetFontSize\(ComWrapper<IScadApiDatum\>, double\)

Set FontSize through its COM property; failures raise a COM exception.

```csharp
public static void SetFontSize(this ComWrapper<IScadApiDatum> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_SetFrameX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__System_Double_"></a> SetFrameX\(ComWrapper<IScadApiDatum\>, double\)

Set FrameX through its COM property; failures raise a COM exception.

```csharp
public static void SetFrameX(this ComWrapper<IScadApiDatum> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_SetFrameY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__System_Double_"></a> SetFrameY\(ComWrapper<IScadApiDatum\>, double\)

Set FrameY through its COM property; failures raise a COM exception.

```csharp
public static void SetFrameY(this ComWrapper<IScadApiDatum> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_SetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__System_Boolean_"></a> SetItalic\(ComWrapper<IScadApiDatum\>, bool\)

Set Italic through its COM property; failures raise a COM exception.

```csharp
public static void SetItalic(this ComWrapper<IScadApiDatum> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_SetLetter_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__System_String_"></a> SetLetter\(ComWrapper<IScadApiDatum\>, string\)

Set Letter through its COM property; failures raise a COM exception.

```csharp
public static void SetLetter(this ComWrapper<IScadApiDatum> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_SetOtherSide_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__System_Boolean_"></a> SetOtherSide\(ComWrapper<IScadApiDatum\>, bool\)

Set OtherSide through its COM property; failures raise a COM exception.

```csharp
public static void SetOtherSide(this ComWrapper<IScadApiDatum> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_SetSource_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__System_Int64_"></a> SetSource\(ComWrapper<IScadApiDatum\>, long\)

Bind the datum to a source object ID and throw on failure.

```csharp
public static void SetSource(this ComWrapper<IScadApiDatum> source, long id)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadDatumHelper_TrySetSource_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiDatum__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetSource\(ComWrapper<IScadApiDatum\>, long, out TResultStatus\)

Bind the datum to a source object ID and return the native result status.

```csharp
public static void TrySetSource(this ComWrapper<IScadApiDatum> source, long id, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiDatum](SCADAPI.Model.IScadApiDatum.md)\>

`id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

