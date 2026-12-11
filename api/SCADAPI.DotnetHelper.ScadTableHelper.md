# <a id="SCADAPI_DotnetHelper_ScadTableHelper"></a> Class ScadTableHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Native Table annotation; call on the main thread and dispose object wrappers.

```csharp
public static class ScadTableHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadTableHelper](SCADAPI.DotnetHelper.ScadTableHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_ApplyCellAction_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_System_Int32_SCADAPI_Model_TScadApiTableCellAction_"></a> ApplyCellAction\(ComWrapper<IScadApiTable\>, int, int, TScadApiTableCellAction\)

Apply the native ApplyCellAction operation and throw on a reported error.

```csharp
public static void ApplyCellAction(this ComWrapper<IScadApiTable> source, int row, int column, TScadApiTableCellAction action)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`action` [TScadApiTableCellAction](SCADAPI.Model.TScadApiTableCellAction.md)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_GetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__"></a> GetAngle\(ComWrapper<IScadApiTable\>\)

Table rotation in radians, counterclockwise. Local XY and dimensions use model units.

```csharp
public static double GetAngle(this ComWrapper<IScadApiTable> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_GetBold_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__"></a> GetBold\(ComWrapper<IScadApiTable\>\)

Bold of the native annotation. Coordinates are local plane model units.

```csharp
public static bool GetBold(this ComWrapper<IScadApiTable> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_GetCellAlignment_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_System_Int32_"></a> GetCellAlignment\(ComWrapper<IScadApiTable\>, int, int\)

Apply the native GetCellAlignment operation and throw on a reported error.

```csharp
public static TScadApiTableAlignment GetCellAlignment(this ComWrapper<IScadApiTable> source, int row, int column)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TScadApiTableAlignment](SCADAPI.Model.TScadApiTableAlignment.md)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_GetCellColumnSpan_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_System_Int32_"></a> GetCellColumnSpan\(ComWrapper<IScadApiTable\>, int, int\)

Apply the native GetCellColumnSpan operation and throw on a reported error.

```csharp
public static int GetCellColumnSpan(this ComWrapper<IScadApiTable> source, int row, int column)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_GetCellFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_System_Int32_"></a> GetCellFontSize\(ComWrapper<IScadApiTable\>, int, int\)

Apply the native GetCellFontSize operation and throw on a reported error.

```csharp
public static double GetCellFontSize(this ComWrapper<IScadApiTable> source, int row, int column)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_GetCellRowSpan_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_System_Int32_"></a> GetCellRowSpan\(ComWrapper<IScadApiTable\>, int, int\)

Apply the native GetCellRowSpan operation and throw on a reported error.

```csharp
public static int GetCellRowSpan(this ComWrapper<IScadApiTable> source, int row, int column)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_GetCellText_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_System_Int32_"></a> GetCellText\(ComWrapper<IScadApiTable\>, int, int\)

Apply the native GetCellText operation and throw on a reported error.

```csharp
public static string GetCellText(this ComWrapper<IScadApiTable> source, int row, int column)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_GetColumnWidth_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_"></a> GetColumnWidth\(ComWrapper<IScadApiTable\>, int\)

Apply the native GetColumnWidth operation and throw on a reported error.

```csharp
public static double GetColumnWidth(this ComWrapper<IScadApiTable> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_GetColumns_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__"></a> GetColumns\(ComWrapper<IScadApiTable\>\)

Number of columns, 1..999. Structural changes use ApplyCellAction.

```csharp
public static int GetColumns(this ComWrapper<IScadApiTable> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_GetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__"></a> GetFontFace\(ComWrapper<IScadApiTable\>\)

FontFace of the native annotation. Coordinates are local plane model units.

```csharp
public static string GetFontFace(this ComWrapper<IScadApiTable> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_GetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__"></a> GetFontSize\(ComWrapper<IScadApiTable\>\)

Font size in model units, 1e-4..1e4, stored at Single precision.

```csharp
public static double GetFontSize(this ComWrapper<IScadApiTable> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_GetId_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__"></a> GetId\(ComWrapper<IScadApiTable\>\)

Id of the native annotation. Coordinates are local plane model units.

```csharp
public static long GetId(this ComWrapper<IScadApiTable> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_GetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__"></a> GetItalic\(ComWrapper<IScadApiTable\>\)

Italic of the native annotation. Coordinates are local plane model units.

```csharp
public static bool GetItalic(this ComWrapper<IScadApiTable> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_GetMargin_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__"></a> GetMargin\(ComWrapper<IScadApiTable\>\)

Native cell margin. Use SetMargin to change the live value.

```csharp
public static double GetMargin(this ComWrapper<IScadApiTable> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_GetRowHeight_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_"></a> GetRowHeight\(ComWrapper<IScadApiTable\>, int\)

Apply the native GetRowHeight operation and throw on a reported error.

```csharp
public static double GetRowHeight(this ComWrapper<IScadApiTable> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_GetRowMinimumHeight_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_"></a> GetRowMinimumHeight\(ComWrapper<IScadApiTable\>, int\)

Apply the native GetRowMinimumHeight operation and throw on a reported error.

```csharp
public static double GetRowMinimumHeight(this ComWrapper<IScadApiTable> source, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_GetRows_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__"></a> GetRows\(ComWrapper<IScadApiTable\>\)

Number of rows, 1..999. Structural changes use ApplyCellAction.

```csharp
public static int GetRows(this ComWrapper<IScadApiTable> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_GetX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__"></a> GetX\(ComWrapper<IScadApiTable\>\)

X of the native annotation. Coordinates are local plane model units.

```csharp
public static double GetX(this ComWrapper<IScadApiTable> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_GetY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__"></a> GetY\(ComWrapper<IScadApiTable\>\)

Y of the native annotation. Coordinates are local plane model units.

```csharp
public static double GetY(this ComWrapper<IScadApiTable> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_SetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Double_"></a> SetAngle\(ComWrapper<IScadApiTable\>, double\)

Set Angle through its COM property; errors are COM exceptions.

```csharp
public static void SetAngle(this ComWrapper<IScadApiTable> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_SetBold_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Boolean_"></a> SetBold\(ComWrapper<IScadApiTable\>, bool\)

Set Bold through its COM property; errors are COM exceptions.

```csharp
public static void SetBold(this ComWrapper<IScadApiTable> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_SetCellAlignment_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_System_Int32_SCADAPI_Model_TScadApiTableAlignment_"></a> SetCellAlignment\(ComWrapper<IScadApiTable\>, int, int, TScadApiTableAlignment\)

Apply the native SetCellAlignment operation and throw on a reported error.

```csharp
public static void SetCellAlignment(this ComWrapper<IScadApiTable> source, int row, int column, TScadApiTableAlignment value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [TScadApiTableAlignment](SCADAPI.Model.TScadApiTableAlignment.md)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_SetCellFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_System_Int32_System_Double_"></a> SetCellFontSize\(ComWrapper<IScadApiTable\>, int, int, double\)

Apply the native SetCellFontSize operation and throw on a reported error.

```csharp
public static void SetCellFontSize(this ComWrapper<IScadApiTable> source, int row, int column, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_SetCellText_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_System_Int32_System_String_"></a> SetCellText\(ComWrapper<IScadApiTable\>, int, int, string\)

Apply the native SetCellText operation and throw on a reported error.

```csharp
public static void SetCellText(this ComWrapper<IScadApiTable> source, int row, int column, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_SetColumnWidth_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_System_Double_"></a> SetColumnWidth\(ComWrapper<IScadApiTable\>, int, double\)

Apply the native SetColumnWidth operation and throw on a reported error.

```csharp
public static void SetColumnWidth(this ComWrapper<IScadApiTable> source, int index, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_SetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_String_"></a> SetFontFace\(ComWrapper<IScadApiTable\>, string\)

Set FontFace through its COM property; errors are COM exceptions.

```csharp
public static void SetFontFace(this ComWrapper<IScadApiTable> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_SetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Double_"></a> SetFontSize\(ComWrapper<IScadApiTable\>, double\)

Set FontSize through its COM property; errors are COM exceptions.

```csharp
public static void SetFontSize(this ComWrapper<IScadApiTable> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_SetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Boolean_"></a> SetItalic\(ComWrapper<IScadApiTable\>, bool\)

Set Italic through its COM property; errors are COM exceptions.

```csharp
public static void SetItalic(this ComWrapper<IScadApiTable> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_SetMargin_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Double_"></a> SetMargin\(ComWrapper<IScadApiTable\>, double\)

Change Margin through the native operation and throw on a reported error.

```csharp
public static void SetMargin(this ComWrapper<IScadApiTable> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_SetRowMinimumHeight_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_System_Double_"></a> SetRowMinimumHeight\(ComWrapper<IScadApiTable\>, int, double\)

Apply the native SetRowMinimumHeight operation and throw on a reported error.

```csharp
public static void SetRowMinimumHeight(this ComWrapper<IScadApiTable> source, int index, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_SetX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Double_"></a> SetX\(ComWrapper<IScadApiTable\>, double\)

Set X through its COM property; errors are COM exceptions.

```csharp
public static void SetX(this ComWrapper<IScadApiTable> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_SetY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Double_"></a> SetY\(ComWrapper<IScadApiTable\>, double\)

Set Y through its COM property; errors are COM exceptions.

```csharp
public static void SetY(this ComWrapper<IScadApiTable> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_TryApplyCellAction_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_System_Int32_SCADAPI_Model_TScadApiTableCellAction_CAMAPI_ResultStatus_TResultStatus__"></a> TryApplyCellAction\(ComWrapper<IScadApiTable\>, int, int, TScadApiTableCellAction, out TResultStatus\)

Apply ApplyCellAction and return its native result status.

```csharp
public static void TryApplyCellAction(this ComWrapper<IScadApiTable> source, int row, int column, TScadApiTableCellAction action, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`action` [TScadApiTableCellAction](SCADAPI.Model.TScadApiTableCellAction.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_TryGetCellAlignment_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetCellAlignment\(ComWrapper<IScadApiTable\>, int, int, out TResultStatus\)

Apply GetCellAlignment and return its native result status.

```csharp
public static TScadApiTableAlignment TryGetCellAlignment(this ComWrapper<IScadApiTable> source, int row, int column, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiTableAlignment](SCADAPI.Model.TScadApiTableAlignment.md)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_TryGetCellColumnSpan_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetCellColumnSpan\(ComWrapper<IScadApiTable\>, int, int, out TResultStatus\)

Apply GetCellColumnSpan and return its native result status.

```csharp
public static int TryGetCellColumnSpan(this ComWrapper<IScadApiTable> source, int row, int column, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_TryGetCellFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetCellFontSize\(ComWrapper<IScadApiTable\>, int, int, out TResultStatus\)

Apply GetCellFontSize and return its native result status.

```csharp
public static double TryGetCellFontSize(this ComWrapper<IScadApiTable> source, int row, int column, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_TryGetCellRowSpan_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetCellRowSpan\(ComWrapper<IScadApiTable\>, int, int, out TResultStatus\)

Apply GetCellRowSpan and return its native result status.

```csharp
public static int TryGetCellRowSpan(this ComWrapper<IScadApiTable> source, int row, int column, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_TryGetCellText_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetCellText\(ComWrapper<IScadApiTable\>, int, int, out TResultStatus\)

Apply GetCellText and return its native result status.

```csharp
public static string TryGetCellText(this ComWrapper<IScadApiTable> source, int row, int column, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_TryGetColumnWidth_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetColumnWidth\(ComWrapper<IScadApiTable\>, int, out TResultStatus\)

Apply GetColumnWidth and return its native result status.

```csharp
public static double TryGetColumnWidth(this ComWrapper<IScadApiTable> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_TryGetRowHeight_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetRowHeight\(ComWrapper<IScadApiTable\>, int, out TResultStatus\)

Apply GetRowHeight and return its native result status.

```csharp
public static double TryGetRowHeight(this ComWrapper<IScadApiTable> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_TryGetRowMinimumHeight_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetRowMinimumHeight\(ComWrapper<IScadApiTable\>, int, out TResultStatus\)

Apply GetRowMinimumHeight and return its native result status.

```csharp
public static double TryGetRowMinimumHeight(this ComWrapper<IScadApiTable> source, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_TrySetCellAlignment_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_System_Int32_SCADAPI_Model_TScadApiTableAlignment_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetCellAlignment\(ComWrapper<IScadApiTable\>, int, int, TScadApiTableAlignment, out TResultStatus\)

Apply SetCellAlignment and return its native result status.

```csharp
public static void TrySetCellAlignment(this ComWrapper<IScadApiTable> source, int row, int column, TScadApiTableAlignment value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [TScadApiTableAlignment](SCADAPI.Model.TScadApiTableAlignment.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_TrySetCellFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_System_Int32_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetCellFontSize\(ComWrapper<IScadApiTable\>, int, int, double, out TResultStatus\)

Apply SetCellFontSize and return its native result status.

```csharp
public static void TrySetCellFontSize(this ComWrapper<IScadApiTable> source, int row, int column, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_TrySetCellText_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_System_Int32_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetCellText\(ComWrapper<IScadApiTable\>, int, int, string, out TResultStatus\)

Apply SetCellText and return its native result status.

```csharp
public static void TrySetCellText(this ComWrapper<IScadApiTable> source, int row, int column, string value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_TrySetColumnWidth_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetColumnWidth\(ComWrapper<IScadApiTable\>, int, double, out TResultStatus\)

Apply SetColumnWidth and return its native result status.

```csharp
public static void TrySetColumnWidth(this ComWrapper<IScadApiTable> source, int index, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_TrySetMargin_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetMargin\(ComWrapper<IScadApiTable\>, double, out TResultStatus\)

Change Margin and return the native status; exact no-op preserves Redo.

```csharp
public static void TrySetMargin(this ComWrapper<IScadApiTable> source, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadTableHelper_TrySetRowMinimumHeight_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTable__System_Int32_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetRowMinimumHeight\(ComWrapper<IScadApiTable\>, int, double, out TResultStatus\)

Apply SetRowMinimumHeight and return its native result status.

```csharp
public static void TrySetRowMinimumHeight(this ComWrapper<IScadApiTable> source, int index, double value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTable](SCADAPI.Model.IScadApiTable.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

