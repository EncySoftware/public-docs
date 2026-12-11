# <a id="SCADAPI_Model_IScadApiToleranceFrame"></a> Interface IScadApiToleranceFrame

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("70552845-1A84-42D8-B0D9-C11951EB1A32")]
public interface IScadApiToleranceFrame
```

## Properties

### <a id="SCADAPI_Model_IScadApiToleranceFrame_Bold"></a> Bold

```csharp
bool Bold { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiToleranceFrame_Characteristic"></a> Characteristic

```csharp
TScadApiToleranceCharacteristic Characteristic { get; set; }
```

#### Property Value

 [TScadApiToleranceCharacteristic](SCADAPI.Model.TScadApiToleranceCharacteristic.md)

### <a id="SCADAPI_Model_IScadApiToleranceFrame_Datum1"></a> Datum1

```csharp
string Datum1 { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiToleranceFrame_Datum2"></a> Datum2

```csharp
string Datum2 { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiToleranceFrame_Datum3"></a> Datum3

```csharp
string Datum3 { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiToleranceFrame_DiameterZone"></a> DiameterZone

```csharp
bool DiameterZone { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiToleranceFrame_FontFace"></a> FontFace

```csharp
string FontFace { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiToleranceFrame_FontSize"></a> FontSize

```csharp
double FontSize { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiToleranceFrame_FrameX"></a> FrameX

```csharp
double FrameX { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiToleranceFrame_FrameY"></a> FrameY

```csharp
double FrameY { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiToleranceFrame_Id"></a> Id

```csharp
long Id { get; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_Model_IScadApiToleranceFrame_Italic"></a> Italic

```csharp
bool Italic { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiToleranceFrame_Modifier"></a> Modifier

```csharp
TScadApiToleranceModifier Modifier { get; set; }
```

#### Property Value

 [TScadApiToleranceModifier](SCADAPI.Model.TScadApiToleranceModifier.md)

### <a id="SCADAPI_Model_IScadApiToleranceFrame_SourceId"></a> SourceId

```csharp
long SourceId { get; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_Model_IScadApiToleranceFrame_TipX"></a> TipX

```csharp
double TipX { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiToleranceFrame_TipY"></a> TipY

```csharp
double TipY { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiToleranceFrame_Tolerance"></a> Tolerance

```csharp
string Tolerance { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiToleranceFrame_WithLeader"></a> WithLeader

```csharp
bool WithLeader { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="SCADAPI_Model_IScadApiToleranceFrame_SetSource_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> SetSource\(long, out TResultStatus\)

```csharp
void SetSource(long Id, out TResultStatus Status)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

