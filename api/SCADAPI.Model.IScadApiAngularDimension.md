# <a id="SCADAPI_Model_IScadApiAngularDimension"></a> Interface IScadApiAngularDimension

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("474E0FE3-974B-402A-9D9C-1B3F974C0576")]
public interface IScadApiAngularDimension
```

## Properties

### <a id="SCADAPI_Model_IScadApiAngularDimension_Bold"></a> Bold

```csharp
bool Bold { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiAngularDimension_Decimals"></a> Decimals

```csharp
int Decimals { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_Model_IScadApiAngularDimension_FontFace"></a> FontFace

```csharp
string FontFace { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiAngularDimension_FontSize"></a> FontSize

```csharp
double FontSize { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiAngularDimension_HideValue"></a> HideValue

```csharp
bool HideValue { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiAngularDimension_Italic"></a> Italic

```csharp
bool Italic { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiAngularDimension_LowerTolerance"></a> LowerTolerance

```csharp
double LowerTolerance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiAngularDimension_Prefix"></a> Prefix

```csharp
string Prefix { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiAngularDimension_Suffix"></a> Suffix

```csharp
string Suffix { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiAngularDimension_UpperTolerance"></a> UpperTolerance

```csharp
double UpperTolerance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="SCADAPI_Model_IScadApiAngularDimension_GetInfo_CAMAPI_ResultStatus_TResultStatus__"></a> GetInfo\(out TResultStatus\)

```csharp
TScadApiAngularDimensionInfo GetInfo(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiAngularDimensionInfo](SCADAPI.Model.TScadApiAngularDimensionInfo.md)

### <a id="SCADAPI_Model_IScadApiAngularDimension_SetGeometry_SCADAPI_Model_TScadApiAngularDimensionGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> SetGeometry\(TScadApiAngularDimensionGeometry, out TResultStatus\)

```csharp
void SetGeometry(TScadApiAngularDimensionGeometry Value, out TResultStatus Status)
```

#### Parameters

`Value` [TScadApiAngularDimensionGeometry](SCADAPI.Model.TScadApiAngularDimensionGeometry.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiAngularDimension_SetSources_System_Int64_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> SetSources\(long, long, out TResultStatus\)

```csharp
void SetSources(long FirstId, long SecondId, out TResultStatus Status)
```

#### Parameters

`FirstId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`SecondId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

