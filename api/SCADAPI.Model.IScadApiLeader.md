# <a id="SCADAPI_Model_IScadApiLeader"></a> Interface IScadApiLeader

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("F219AD54-88C5-4EBE-99FA-EABA26A69BF7")]
public interface IScadApiLeader
```

## Properties

### <a id="SCADAPI_Model_IScadApiLeader_Bold"></a> Bold

```csharp
bool Bold { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiLeader_FontFace"></a> FontFace

```csharp
string FontFace { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiLeader_FontSize"></a> FontSize

```csharp
double FontSize { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiLeader_Id"></a> Id

```csharp
long Id { get; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_Model_IScadApiLeader_Italic"></a> Italic

```csharp
bool Italic { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiLeader_KneeX"></a> KneeX

```csharp
double KneeX { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiLeader_KneeY"></a> KneeY

```csharp
double KneeY { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiLeader_Position"></a> Position

```csharp
TScadApiLeaderPosition Position { get; set; }
```

#### Property Value

 [TScadApiLeaderPosition](SCADAPI.Model.TScadApiLeaderPosition.md)

### <a id="SCADAPI_Model_IScadApiLeader_SourceId"></a> SourceId

```csharp
long SourceId { get; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_Model_IScadApiLeader_Termination"></a> Termination

```csharp
TScadApiLeaderTermination Termination { get; set; }
```

#### Property Value

 [TScadApiLeaderTermination](SCADAPI.Model.TScadApiLeaderTermination.md)

### <a id="SCADAPI_Model_IScadApiLeader_TextAbove"></a> TextAbove

```csharp
string TextAbove { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiLeader_TextBelow"></a> TextBelow

```csharp
string TextBelow { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiLeader_TipX"></a> TipX

```csharp
double TipX { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiLeader_TipY"></a> TipY

```csharp
double TipY { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="SCADAPI_Model_IScadApiLeader_SetSource_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> SetSource\(long, out TResultStatus\)

```csharp
void SetSource(long Id, out TResultStatus Status)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

