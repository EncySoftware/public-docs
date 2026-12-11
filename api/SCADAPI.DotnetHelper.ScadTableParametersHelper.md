# <a id="SCADAPI_DotnetHelper_ScadTableParametersHelper"></a> Class ScadTableParametersHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

Detached creation parameters; validation occurs at AddTable.

```csharp
public static class ScadTableParametersHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadTableParametersHelper](SCADAPI.DotnetHelper.ScadTableParametersHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadTableParametersHelper_GetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__"></a> GetAngle\(ComWrapper<IScadApiTableParameters\>\)

Table rotation in radians, counterclockwise. Local XY and dimensions use model units.

```csharp
public static double GetAngle(this ComWrapper<IScadApiTableParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableParametersHelper_GetBold_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__"></a> GetBold\(ComWrapper<IScadApiTableParameters\>\)

Bold of the native annotation. Coordinates are local plane model units.

```csharp
public static bool GetBold(this ComWrapper<IScadApiTableParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadTableParametersHelper_GetColumnWidth_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__"></a> GetColumnWidth\(ComWrapper<IScadApiTableParameters\>\)

Initial uniform column width in model units; must be positive.

```csharp
public static double GetColumnWidth(this ComWrapper<IScadApiTableParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableParametersHelper_GetColumns_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__"></a> GetColumns\(ComWrapper<IScadApiTableParameters\>\)

Number of columns, 1..999. Structural changes use ApplyCellAction.

```csharp
public static int GetColumns(this ComWrapper<IScadApiTableParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadTableParametersHelper_GetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__"></a> GetFontFace\(ComWrapper<IScadApiTableParameters\>\)

FontFace of the native annotation. Coordinates are local plane model units.

```csharp
public static string GetFontFace(this ComWrapper<IScadApiTableParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadTableParametersHelper_GetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__"></a> GetFontSize\(ComWrapper<IScadApiTableParameters\>\)

Font size in model units, 1e-4..1e4, stored at Single precision.

```csharp
public static double GetFontSize(this ComWrapper<IScadApiTableParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableParametersHelper_GetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__"></a> GetItalic\(ComWrapper<IScadApiTableParameters\>\)

Italic of the native annotation. Coordinates are local plane model units.

```csharp
public static bool GetItalic(this ComWrapper<IScadApiTableParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadTableParametersHelper_GetMargin_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__"></a> GetMargin\(ComWrapper<IScadApiTableParameters\>\)

Native cell margin. Use SetMargin to change the live value.

```csharp
public static double GetMargin(this ComWrapper<IScadApiTableParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableParametersHelper_GetRowMinimumHeight_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__"></a> GetRowMinimumHeight\(ComWrapper<IScadApiTableParameters\>\)

Initial uniform minimum row height in model units; text can increase the actual height.

```csharp
public static double GetRowMinimumHeight(this ComWrapper<IScadApiTableParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableParametersHelper_GetRows_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__"></a> GetRows\(ComWrapper<IScadApiTableParameters\>\)

Number of rows, 1..999. Structural changes use ApplyCellAction.

```csharp
public static int GetRows(this ComWrapper<IScadApiTableParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadTableParametersHelper_GetX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__"></a> GetX\(ComWrapper<IScadApiTableParameters\>\)

X of the native annotation. Coordinates are local plane model units.

```csharp
public static double GetX(this ComWrapper<IScadApiTableParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableParametersHelper_GetY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__"></a> GetY\(ComWrapper<IScadApiTableParameters\>\)

Y of the native annotation. Coordinates are local plane model units.

```csharp
public static double GetY(this ComWrapper<IScadApiTableParameters> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableParametersHelper_SetAngle_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__System_Double_"></a> SetAngle\(ComWrapper<IScadApiTableParameters\>, double\)

Set Angle through its COM property; errors are COM exceptions.

```csharp
public static void SetAngle(this ComWrapper<IScadApiTableParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableParametersHelper_SetBold_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__System_Boolean_"></a> SetBold\(ComWrapper<IScadApiTableParameters\>, bool\)

Set Bold through its COM property; errors are COM exceptions.

```csharp
public static void SetBold(this ComWrapper<IScadApiTableParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadTableParametersHelper_SetColumnWidth_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__System_Double_"></a> SetColumnWidth\(ComWrapper<IScadApiTableParameters\>, double\)

Set ColumnWidth through its COM property; errors are COM exceptions.

```csharp
public static void SetColumnWidth(this ComWrapper<IScadApiTableParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableParametersHelper_SetColumns_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__System_Int32_"></a> SetColumns\(ComWrapper<IScadApiTableParameters\>, int\)

Set Columns through its COM property; errors are COM exceptions.

```csharp
public static void SetColumns(this ComWrapper<IScadApiTableParameters> source, int value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadTableParametersHelper_SetFontFace_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__System_String_"></a> SetFontFace\(ComWrapper<IScadApiTableParameters\>, string\)

Set FontFace through its COM property; errors are COM exceptions.

```csharp
public static void SetFontFace(this ComWrapper<IScadApiTableParameters> source, string value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_DotnetHelper_ScadTableParametersHelper_SetFontSize_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__System_Double_"></a> SetFontSize\(ComWrapper<IScadApiTableParameters\>, double\)

Set FontSize through its COM property; errors are COM exceptions.

```csharp
public static void SetFontSize(this ComWrapper<IScadApiTableParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableParametersHelper_SetItalic_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__System_Boolean_"></a> SetItalic\(ComWrapper<IScadApiTableParameters\>, bool\)

Set Italic through its COM property; errors are COM exceptions.

```csharp
public static void SetItalic(this ComWrapper<IScadApiTableParameters> source, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadTableParametersHelper_SetMargin_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__System_Double_"></a> SetMargin\(ComWrapper<IScadApiTableParameters\>, double\)

Set Margin through its COM property; errors are COM exceptions.

```csharp
public static void SetMargin(this ComWrapper<IScadApiTableParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableParametersHelper_SetRowMinimumHeight_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__System_Double_"></a> SetRowMinimumHeight\(ComWrapper<IScadApiTableParameters\>, double\)

Set RowMinimumHeight through its COM property; errors are COM exceptions.

```csharp
public static void SetRowMinimumHeight(this ComWrapper<IScadApiTableParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableParametersHelper_SetRows_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__System_Int32_"></a> SetRows\(ComWrapper<IScadApiTableParameters\>, int\)

Set Rows through its COM property; errors are COM exceptions.

```csharp
public static void SetRows(this ComWrapper<IScadApiTableParameters> source, int value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadTableParametersHelper_SetX_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__System_Double_"></a> SetX\(ComWrapper<IScadApiTableParameters\>, double\)

Set X through its COM property; errors are COM exceptions.

```csharp
public static void SetX(this ComWrapper<IScadApiTableParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_DotnetHelper_ScadTableParametersHelper_SetY_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiTableParameters__System_Double_"></a> SetY\(ComWrapper<IScadApiTableParameters\>, double\)

Set Y through its COM property; errors are COM exceptions.

```csharp
public static void SetY(this ComWrapper<IScadApiTableParameters> source, double value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiTableParameters](SCADAPI.Model.IScadApiTableParameters.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

