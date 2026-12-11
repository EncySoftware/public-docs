# <a id="SCADAPI_Model_IScadApiLinearDimension"></a> Interface IScadApiLinearDimension

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[Guid("03AAA64C-8952-479B-AED0-22658D204B7C")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadApiLinearDimension
```

## Properties

### <a id="SCADAPI_Model_IScadApiLinearDimension_Bold"></a> Bold

```csharp
bool Bold { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiLinearDimension_Decimals"></a> Decimals

```csharp
int Decimals { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_Model_IScadApiLinearDimension_FontFace"></a> FontFace

```csharp
string FontFace { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiLinearDimension_FontSize"></a> FontSize

```csharp
double FontSize { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiLinearDimension_HideValue"></a> HideValue

```csharp
bool HideValue { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiLinearDimension_Italic"></a> Italic

```csharp
bool Italic { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiLinearDimension_LowerTolerance"></a> LowerTolerance

```csharp
double LowerTolerance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiLinearDimension_Prefix"></a> Prefix

```csharp
string Prefix { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiLinearDimension_Suffix"></a> Suffix

```csharp
string Suffix { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiLinearDimension_UpperTolerance"></a> UpperTolerance

```csharp
double UpperTolerance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="SCADAPI_Model_IScadApiLinearDimension_GetInfo_CAMAPI_ResultStatus_TResultStatus__"></a> GetInfo\(out TResultStatus\)

```csharp
TScadApiLinearDimensionInfo GetInfo(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiLinearDimensionInfo](SCADAPI.Model.TScadApiLinearDimensionInfo.md)

### <a id="SCADAPI_Model_IScadApiLinearDimension_SetGeometry_SCADAPI_Model_TScadApiLinearDimensionGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> SetGeometry\(TScadApiLinearDimensionGeometry, out TResultStatus\)

```csharp
void SetGeometry(TScadApiLinearDimensionGeometry Value, out TResultStatus Status)
```

#### Parameters

`Value` [TScadApiLinearDimensionGeometry](SCADAPI.Model.TScadApiLinearDimensionGeometry.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiLinearDimension_SetSource_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> SetSource\(long, out TResultStatus\)

```csharp
void SetSource(long Id, out TResultStatus Status)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

