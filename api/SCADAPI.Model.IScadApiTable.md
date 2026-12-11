# <a id="SCADAPI_Model_IScadApiTable"></a> Interface IScadApiTable

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("72BA3F92-A256-4186-AB7A-57825F8E8C31")]
public interface IScadApiTable
```

## Properties

### <a id="SCADAPI_Model_IScadApiTable_Angle"></a> Angle

```csharp
double Angle { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiTable_Bold"></a> Bold

```csharp
bool Bold { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiTable_Columns"></a> Columns

```csharp
int Columns { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_Model_IScadApiTable_FontFace"></a> FontFace

```csharp
string FontFace { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiTable_FontSize"></a> FontSize

```csharp
double FontSize { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiTable_Id"></a> Id

```csharp
long Id { get; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_Model_IScadApiTable_Italic"></a> Italic

```csharp
bool Italic { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiTable_Margin"></a> Margin

```csharp
double Margin { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiTable_Rows"></a> Rows

```csharp
int Rows { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_Model_IScadApiTable_X"></a> X

```csharp
double X { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiTable_Y"></a> Y

```csharp
double Y { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="SCADAPI_Model_IScadApiTable_ApplyCellAction_System_Int32_System_Int32_SCADAPI_Model_TScadApiTableCellAction_CAMAPI_ResultStatus_TResultStatus__"></a> ApplyCellAction\(int, int, TScadApiTableCellAction, out TResultStatus\)

```csharp
void ApplyCellAction(int Row, int Column, TScadApiTableCellAction Action, out TResultStatus Status)
```

#### Parameters

`Row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Action` [TScadApiTableCellAction](SCADAPI.Model.TScadApiTableCellAction.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiTable_GetCellAlignment_System_Int32_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetCellAlignment\(int, int, out TResultStatus\)

```csharp
TScadApiTableAlignment GetCellAlignment(int Row, int Column, out TResultStatus Status)
```

#### Parameters

`Row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiTableAlignment](SCADAPI.Model.TScadApiTableAlignment.md)

### <a id="SCADAPI_Model_IScadApiTable_GetCellColumnSpan_System_Int32_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetCellColumnSpan\(int, int, out TResultStatus\)

```csharp
int GetCellColumnSpan(int Row, int Column, out TResultStatus Status)
```

#### Parameters

`Row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_Model_IScadApiTable_GetCellFontSize_System_Int32_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetCellFontSize\(int, int, out TResultStatus\)

```csharp
double GetCellFontSize(int Row, int Column, out TResultStatus Status)
```

#### Parameters

`Row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiTable_GetCellRowSpan_System_Int32_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetCellRowSpan\(int, int, out TResultStatus\)

```csharp
int GetCellRowSpan(int Row, int Column, out TResultStatus Status)
```

#### Parameters

`Row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_Model_IScadApiTable_GetCellText_System_Int32_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetCellText\(int, int, out TResultStatus\)

```csharp
string GetCellText(int Row, int Column, out TResultStatus Status)
```

#### Parameters

`Row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiTable_GetColumnWidth_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetColumnWidth\(int, out TResultStatus\)

```csharp
double GetColumnWidth(int Index, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiTable_GetRowHeight_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetRowHeight\(int, out TResultStatus\)

```csharp
double GetRowHeight(int Index, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiTable_GetRowMinimumHeight_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetRowMinimumHeight\(int, out TResultStatus\)

```csharp
double GetRowMinimumHeight(int Index, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiTable_SetCellAlignment_System_Int32_System_Int32_SCADAPI_Model_TScadApiTableAlignment_CAMAPI_ResultStatus_TResultStatus__"></a> SetCellAlignment\(int, int, TScadApiTableAlignment, out TResultStatus\)

```csharp
void SetCellAlignment(int Row, int Column, TScadApiTableAlignment Value, out TResultStatus Status)
```

#### Parameters

`Row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [TScadApiTableAlignment](SCADAPI.Model.TScadApiTableAlignment.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiTable_SetCellFontSize_System_Int32_System_Int32_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetCellFontSize\(int, int, double, out TResultStatus\)

```csharp
void SetCellFontSize(int Row, int Column, double Value, out TResultStatus Status)
```

#### Parameters

`Row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiTable_SetCellText_System_Int32_System_Int32_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SetCellText\(int, int, string, out TResultStatus\)

```csharp
void SetCellText(int Row, int Column, string Value, out TResultStatus Status)
```

#### Parameters

`Row` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Column` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiTable_SetColumnWidth_System_Int32_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetColumnWidth\(int, double, out TResultStatus\)

```csharp
void SetColumnWidth(int Index, double Value, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiTable_SetMargin_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetMargin\(double, out TResultStatus\)

```csharp
void SetMargin(double Value, out TResultStatus Status)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiTable_SetRowMinimumHeight_System_Int32_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetRowMinimumHeight\(int, double, out TResultStatus\)

```csharp
void SetRowMinimumHeight(int Index, double Value, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

