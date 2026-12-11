# <a id="SCADAPI_Model_IScadApiRadialDimension"></a> Interface IScadApiRadialDimension

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("262F4D9B-75A9-42A1-9D2C-F1106E996C92")]
public interface IScadApiRadialDimension
```

## Properties

### <a id="SCADAPI_Model_IScadApiRadialDimension_Bold"></a> Bold

```csharp
bool Bold { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiRadialDimension_Decimals"></a> Decimals

```csharp
int Decimals { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_Model_IScadApiRadialDimension_FontFace"></a> FontFace

```csharp
string FontFace { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiRadialDimension_FontSize"></a> FontSize

```csharp
double FontSize { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiRadialDimension_HideValue"></a> HideValue

```csharp
bool HideValue { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiRadialDimension_Italic"></a> Italic

```csharp
bool Italic { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiRadialDimension_LowerTolerance"></a> LowerTolerance

```csharp
double LowerTolerance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiRadialDimension_Prefix"></a> Prefix

```csharp
string Prefix { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiRadialDimension_Suffix"></a> Suffix

```csharp
string Suffix { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiRadialDimension_UpperTolerance"></a> UpperTolerance

```csharp
double UpperTolerance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="SCADAPI_Model_IScadApiRadialDimension_GetInfo_CAMAPI_ResultStatus_TResultStatus__"></a> GetInfo\(out TResultStatus\)

```csharp
TScadApiRadialDimensionInfo GetInfo(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiRadialDimensionInfo](SCADAPI.Model.TScadApiRadialDimensionInfo.md)

### <a id="SCADAPI_Model_IScadApiRadialDimension_SetGeometry_SCADAPI_Model_TScadApiRadialDimensionGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> SetGeometry\(TScadApiRadialDimensionGeometry, out TResultStatus\)

```csharp
void SetGeometry(TScadApiRadialDimensionGeometry Value, out TResultStatus Status)
```

#### Parameters

`Value` [TScadApiRadialDimensionGeometry](SCADAPI.Model.TScadApiRadialDimensionGeometry.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiRadialDimension_SetSource_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> SetSource\(long, out TResultStatus\)

```csharp
void SetSource(long Id, out TResultStatus Status)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

