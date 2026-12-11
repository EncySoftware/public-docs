# <a id="SCADAPI_Model_IScadApiRoughness"></a> Interface IScadApiRoughness

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("92466A0B-3F6B-477A-8C47-425ECFEAC638")]
public interface IScadApiRoughness
```

## Properties

### <a id="SCADAPI_Model_IScadApiRoughness_AllAround"></a> AllAround

```csharp
bool AllAround { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiRoughness_Allowance"></a> Allowance

```csharp
string Allowance { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiRoughness_Angle"></a> Angle

```csharp
double Angle { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiRoughness_Bold"></a> Bold

```csharp
bool Bold { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiRoughness_FontFace"></a> FontFace

```csharp
string FontFace { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiRoughness_FontSize"></a> FontSize

```csharp
double FontSize { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiRoughness_Id"></a> Id

```csharp
long Id { get; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_Model_IScadApiRoughness_Italic"></a> Italic

```csharp
bool Italic { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiRoughness_Kind"></a> Kind

```csharp
TScadApiRoughnessKind Kind { get; set; }
```

#### Property Value

 [TScadApiRoughnessKind](SCADAPI.Model.TScadApiRoughnessKind.md)

### <a id="SCADAPI_Model_IScadApiRoughness_Lay"></a> Lay

```csharp
TScadApiRoughnessLay Lay { get; set; }
```

#### Property Value

 [TScadApiRoughnessLay](SCADAPI.Model.TScadApiRoughnessLay.md)

### <a id="SCADAPI_Model_IScadApiRoughness_Method"></a> Method

```csharp
string Method { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiRoughness_OtherSide"></a> OtherSide

```csharp
bool OtherSide { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiRoughness_Requirement1"></a> Requirement1

```csharp
string Requirement1 { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiRoughness_Requirement2"></a> Requirement2

```csharp
string Requirement2 { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiRoughness_SourceId"></a> SourceId

```csharp
long SourceId { get; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_Model_IScadApiRoughness_X"></a> X

```csharp
double X { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiRoughness_Y"></a> Y

```csharp
double Y { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="SCADAPI_Model_IScadApiRoughness_SetSource_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> SetSource\(long, out TResultStatus\)

```csharp
void SetSource(long Id, out TResultStatus Status)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

