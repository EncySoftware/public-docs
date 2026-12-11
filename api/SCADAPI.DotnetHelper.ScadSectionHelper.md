# <a id="SCADAPI_DotnetHelper_ScadSectionHelper"></a> Class ScadSectionHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Native Section annotation; call on the main thread and dispose object wrappers.

```csharp
public static class ScadSectionHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadSectionHelper](SCADAPI.DotnetHelper.ScadSectionHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_GetBold_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__"></a> GetBold\(ComWrapper<IScadApiSection\>\)

Bold of the native annotation. Coordinates are local plane model units.

```csharp
public static bool GetBold(this ComWrapper<IScadApiSection> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_GetDetailRadius_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__"></a> GetDetailRadius\(ComWrapper<IScadApiSection\>\)

Detail circle radius; must exceed 1e-6 for a detail callout.

```csharp
public static double GetDetailRadius(this ComWrapper<IScadApiSection> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_GetFlipped_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__"></a> GetFlipped\(ComWrapper<IScadApiSection\>\)

Flipped of the native annotation. Coordinates are local plane model units.

```csharp
public static bool GetFlipped(this ComWrapper<IScadApiSection> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_GetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__"></a> GetFontFace\(ComWrapper<IScadApiSection\>\)

FontFace of the native annotation. Coordinates are local plane model units.

```csharp
public static string GetFontFace(this ComWrapper<IScadApiSection> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_GetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__"></a> GetFontSize\(ComWrapper<IScadApiSection\>\)

Font size in model units, 1e-4..1e4, stored at Single precision.

```csharp
public static double GetFontSize(this ComWrapper<IScadApiSection> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_GetId_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__"></a> GetId\(ComWrapper<IScadApiSection\>\)

Id of the native annotation. Coordinates are local plane model units.

```csharp
public static long GetId(this ComWrapper<IScadApiSection> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_GetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__"></a> GetItalic\(ComWrapper<IScadApiSection\>\)

Italic of the native annotation. Coordinates are local plane model units.

```csharp
public static bool GetItalic(this ComWrapper<IScadApiSection> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_GetKind_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__"></a> GetKind\(ComWrapper<IScadApiSection\>\)

Native cut line, view arrow or detail callout kind. Use SetKind to change the live section.

```csharp
public static TScadApiSectionKind GetKind(this ComWrapper<IScadApiSection> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

#### Returns

 [TScadApiSectionKind](SCADAPI.Model.TScadApiSectionKind.md)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_GetLetter_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__"></a> GetLetter\(ComWrapper<IScadApiSection\>\)

Letter of the native annotation. Coordinates are local plane model units.

```csharp
public static string GetLetter(this ComWrapper<IScadApiSection> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_GetLetterPosition_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__System_Int32_"></a> GetLetterPosition\(ComWrapper<IScadApiSection\>, int\)

Apply the native GetLetterPosition operation and throw on a reported error.

```csharp
public static TST2DPoint GetLetterPosition(this ComWrapper<IScadApiSection> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TST2DPoint](STTypes.TST2DPoint.md)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_GetPoint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__System_Int32_"></a> GetPoint\(ComWrapper<IScadApiSection\>, int\)

Apply the native GetPoint operation and throw on a reported error.

```csharp
public static TST2DPoint GetPoint(this ComWrapper<IScadApiSection> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TST2DPoint](STTypes.TST2DPoint.md)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_GetPointCount_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__"></a> GetPointCount\(ComWrapper<IScadApiSection\>\)

Number of native figure points; imported cut lines can contain more than two.

```csharp
public static int GetPointCount(this ComWrapper<IScadApiSection> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_SetBold_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__System_Boolean_"></a> SetBold\(ComWrapper<IScadApiSection\>, bool\)

Set Bold through its COM property; errors are COM exceptions.

```csharp
public static void SetBold(this ComWrapper<IScadApiSection> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_SetDetailRadius_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__System_Double_"></a> SetDetailRadius\(ComWrapper<IScadApiSection\>, double\)

Set DetailRadius through its COM property; errors are COM exceptions.

```csharp
public static void SetDetailRadius(this ComWrapper<IScadApiSection> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_SetFlipped_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__System_Boolean_"></a> SetFlipped\(ComWrapper<IScadApiSection\>, bool\)

Set Flipped through its COM property; errors are COM exceptions.

```csharp
public static void SetFlipped(this ComWrapper<IScadApiSection> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_SetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__System_String_"></a> SetFontFace\(ComWrapper<IScadApiSection\>, string\)

Set FontFace through its COM property; errors are COM exceptions.

```csharp
public static void SetFontFace(this ComWrapper<IScadApiSection> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_SetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__System_Double_"></a> SetFontSize\(ComWrapper<IScadApiSection\>, double\)

Set FontSize through its COM property; errors are COM exceptions.

```csharp
public static void SetFontSize(this ComWrapper<IScadApiSection> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_SetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__System_Boolean_"></a> SetItalic\(ComWrapper<IScadApiSection\>, bool\)

Set Italic through its COM property; errors are COM exceptions.

```csharp
public static void SetItalic(this ComWrapper<IScadApiSection> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_SetKind_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__SCADAPI_Model_TScadApiSectionKind_"></a> SetKind\(ComWrapper<IScadApiSection\>, TScadApiSectionKind\)

Change Kind through the native operation and throw on a reported error.

```csharp
public static void SetKind(this ComWrapper<IScadApiSection> source, TScadApiSectionKind value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

`value` [TScadApiSectionKind](SCADAPI.Model.TScadApiSectionKind.md)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_SetLetter_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__System_String_"></a> SetLetter\(ComWrapper<IScadApiSection\>, string\)

Set Letter through its COM property; errors are COM exceptions.

```csharp
public static void SetLetter(this ComWrapper<IScadApiSection> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_SetLetterPosition_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__System_Int32_System_Double_System_Double_"></a> SetLetterPosition\(ComWrapper<IScadApiSection\>, int, double, double\)

Apply the native SetLetterPosition operation and throw on a reported error.

```csharp
public static void SetLetterPosition(this ComWrapper<IScadApiSection> source, int index, double x, double y)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_SetPoint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__System_Int32_System_Double_System_Double_"></a> SetPoint\(ComWrapper<IScadApiSection\>, int, double, double\)

Apply the native SetPoint operation and throw on a reported error.

```csharp
public static void SetPoint(this ComWrapper<IScadApiSection> source, int index, double x, double y)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_TryGetLetterPosition_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetLetterPosition\(ComWrapper<IScadApiSection\>, int, out TResultStatus\)

Apply GetLetterPosition and return its native result status.

```csharp
public static TST2DPoint TryGetLetterPosition(this ComWrapper<IScadApiSection> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TST2DPoint](STTypes.TST2DPoint.md)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_TryGetPoint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetPoint\(ComWrapper<IScadApiSection\>, int, out TResultStatus\)

Apply GetPoint and return its native result status.

```csharp
public static TST2DPoint TryGetPoint(this ComWrapper<IScadApiSection> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TST2DPoint](STTypes.TST2DPoint.md)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_TrySetKind_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__SCADAPI_Model_TScadApiSectionKind_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetKind\(ComWrapper<IScadApiSection\>, TScadApiSectionKind, out TResultStatus\)

Change Kind and return the native status; exact no-op preserves Redo.

```csharp
public static void TrySetKind(this ComWrapper<IScadApiSection> source, TScadApiSectionKind value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

`value` [TScadApiSectionKind](SCADAPI.Model.TScadApiSectionKind.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_TrySetLetterPosition_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__System_Int32_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetLetterPosition\(ComWrapper<IScadApiSection\>, int, double, double, out TResultStatus\)

Apply SetLetterPosition and return its native result status.

```csharp
public static void TrySetLetterPosition(this ComWrapper<IScadApiSection> source, int index, double x, double y, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadSectionHelper_TrySetPoint_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiSection__System_Int32_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetPoint\(ComWrapper<IScadApiSection\>, int, double, double, out TResultStatus\)

Apply SetPoint and return its native result status.

```csharp
public static void TrySetPoint(this ComWrapper<IScadApiSection> source, int index, double x, double y, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiSection](SCADAPI.Model.IScadApiSection.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

