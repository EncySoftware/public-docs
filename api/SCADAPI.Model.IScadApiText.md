# <a id="SCADAPI_Model_IScadApiText"></a> Interface IScadApiText

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[Guid("12F026D4-4ACC-4DC4-BC03-299611C72DA7")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadApiText
```

## Properties

### <a id="SCADAPI_Model_IScadApiText_Alignment"></a> Alignment

```csharp
TScadApiTextAlignment Alignment { get; set; }
```

#### Property Value

 [TScadApiTextAlignment](SCADAPI.Model.TScadApiTextAlignment.md)

### <a id="SCADAPI_Model_IScadApiText_Angle"></a> Angle

```csharp
double Angle { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiText_Bold"></a> Bold

```csharp
bool Bold { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiText_FontFace"></a> FontFace

```csharp
string FontFace { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiText_FontSize"></a> FontSize

```csharp
double FontSize { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiText_Id"></a> Id

```csharp
long Id { get; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_Model_IScadApiText_Italic"></a> Italic

```csharp
bool Italic { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiText_RenderMode"></a> RenderMode

```csharp
TScadApiTextRenderMode RenderMode { get; set; }
```

#### Property Value

 [TScadApiTextRenderMode](SCADAPI.Model.TScadApiTextRenderMode.md)

### <a id="SCADAPI_Model_IScadApiText_SourceId"></a> SourceId

```csharp
long SourceId { get; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_Model_IScadApiText_Text"></a> Text

```csharp
string Text { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADAPI_Model_IScadApiText_X"></a> X

```csharp
double X { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADAPI_Model_IScadApiText_Y"></a> Y

```csharp
double Y { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="SCADAPI_Model_IScadApiText_SetSource_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> SetSource\(long, out TResultStatus\)

```csharp
void SetSource(long Id, out TResultStatus Status)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

