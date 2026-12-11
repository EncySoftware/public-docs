# <a id="SCADAPI_Model_IScadApiDatum"></a> Interface IScadApiDatum

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("9322A8B6-E208-46EB-8CB8-0D3A55F39D21")]
public interface IScadApiDatum
```

## Properties

### <a id="SCADAPI_Model_IScadApiDatum_Angle"></a> Angle

```csharp
double Angle { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiDatum_BaseX"></a> BaseX

```csharp
double BaseX { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiDatum_BaseY"></a> BaseY

```csharp
double BaseY { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiDatum_Bold"></a> Bold

```csharp
bool Bold { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiDatum_FontFace"></a> FontFace

```csharp
string FontFace { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiDatum_FontSize"></a> FontSize

```csharp
double FontSize { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiDatum_FrameX"></a> FrameX

```csharp
double FrameX { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiDatum_FrameY"></a> FrameY

```csharp
double FrameY { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiDatum_Id"></a> Id

```csharp
long Id { get; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_Model_IScadApiDatum_Italic"></a> Italic

```csharp
bool Italic { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiDatum_Letter"></a> Letter

```csharp
string Letter { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiDatum_OtherSide"></a> OtherSide

```csharp
bool OtherSide { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiDatum_SourceId"></a> SourceId

```csharp
long SourceId { get; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

## Methods

### <a id="SCADAPI_Model_IScadApiDatum_SetSource_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> SetSource\(long, out TResultStatus\)

```csharp
void SetSource(long Id, out TResultStatus Status)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

