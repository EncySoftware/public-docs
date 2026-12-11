# <a id="SCADAPI_Model_IScadApiSection"></a> Interface IScadApiSection

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[Guid("675AA3C6-A18C-46CA-BCF2-4918E7BBA69F")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadApiSection
```

## Properties

### <a id="SCADAPI_Model_IScadApiSection_Bold"></a> Bold

```csharp
bool Bold { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiSection_DetailRadius"></a> DetailRadius

```csharp
double DetailRadius { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiSection_Flipped"></a> Flipped

```csharp
bool Flipped { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiSection_FontFace"></a> FontFace

```csharp
string FontFace { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiSection_FontSize"></a> FontSize

```csharp
double FontSize { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiSection_Id"></a> Id

```csharp
long Id { get; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_Model_IScadApiSection_Italic"></a> Italic

```csharp
bool Italic { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiSection_Kind"></a> Kind

```csharp
TScadApiSectionKind Kind { get; }
```

#### Property Value

 [TScadApiSectionKind](SCADAPI.Model.TScadApiSectionKind.md)

### <a id="SCADAPI_Model_IScadApiSection_Letter"></a> Letter

```csharp
string Letter { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiSection_PointCount"></a> PointCount

```csharp
int PointCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="SCADAPI_Model_IScadApiSection_GetLetterPosition_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetLetterPosition\(int, out TResultStatus\)

```csharp
TST2DPoint GetLetterPosition(int Index, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TST2DPoint](STTypes.TST2DPoint.md)

### <a id="SCADAPI_Model_IScadApiSection_GetPoint_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetPoint\(int, out TResultStatus\)

```csharp
TST2DPoint GetPoint(int Index, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TST2DPoint](STTypes.TST2DPoint.md)

### <a id="SCADAPI_Model_IScadApiSection_SetKind_SCADAPI_Model_TScadApiSectionKind_CAMAPI_ResultStatus_TResultStatus__"></a> SetKind\(TScadApiSectionKind, out TResultStatus\)

```csharp
void SetKind(TScadApiSectionKind Value, out TResultStatus Status)
```

#### Parameters

`Value` [TScadApiSectionKind](SCADAPI.Model.TScadApiSectionKind.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiSection_SetLetterPosition_System_Int32_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetLetterPosition\(int, double, double, out TResultStatus\)

```csharp
void SetLetterPosition(int Index, double X, double Y, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiSection_SetPoint_System_Int32_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetPoint\(int, double, double, out TResultStatus\)

```csharp
void SetPoint(int Index, double X, double Y, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

