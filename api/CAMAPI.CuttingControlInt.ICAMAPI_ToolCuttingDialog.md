# <a id="CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog"></a> Interface ICAMAPI\_ToolCuttingDialog

Namespace: [CAMAPI.CuttingControlInt](CAMAPI.CuttingControlInt.md)  
Assembly: CAMAPI.CuttingControlInt.dll  

```csharp
[Guid("6871550A-642C-4508-A05E-1A48BF787DDE")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICAMAPI_ToolCuttingDialog
```

## Properties

### <a id="CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog_ConstructionCode"></a> ConstructionCode

```csharp
string ConstructionCode { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog_CutMethodCode"></a> CutMethodCode

```csharp
string CutMethodCode { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog_Flutes"></a> Flutes

```csharp
int Flutes { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog_IsMillOp"></a> IsMillOp

```csharp
bool IsMillOp { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog_OnFeedSpeedApply"></a> OnFeedSpeedApply

```csharp
ICAMAPI_ToolCuttingDialogOnApply OnFeedSpeedApply { get; set; }
```

#### Property Value

 [ICAMAPI\_ToolCuttingDialogOnApply](CAMAPI.CuttingControlInt.ICAMAPI\_ToolCuttingDialogOnApply.md)

### <a id="CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog_ToolCuttingLibLocalServer"></a> ToolCuttingLibLocalServer

```csharp
ICAMAPI_ToolCuttingLibLocalServer ToolCuttingLibLocalServer { get; set; }
```

#### Property Value

 [ICAMAPI\_ToolCuttingLibLocalServer](CAMAPI.CuttingLibraryInt.ICAMAPI_ToolCuttingLibLocalServer.md)

### <a id="CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog_ToolDiameter"></a> ToolDiameter

```csharp
double ToolDiameter { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog_ToolLength"></a> ToolLength

```csharp
double ToolLength { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog_ToolMatTypeCode"></a> ToolMatTypeCode

```csharp
string ToolMatTypeCode { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog_ToolName"></a> ToolName

```csharp
string ToolName { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog_WorkpieceMat"></a> WorkpieceMat

```csharp
string WorkpieceMat { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog_WorkpieceMatInd"></a> WorkpieceMatInd

```csharp
int WorkpieceMatInd { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog_DestroyForm"></a> DestroyForm\(\)

```csharp
void DestroyForm()
```

### <a id="CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog_ShowForm"></a> ShowForm\(\)

```csharp
void ShowForm()
```

### <a id="CAMAPI_CuttingControlInt_ICAMAPI_ToolCuttingDialog_ShowFormNonModal"></a> ShowFormNonModal\(\)

```csharp
void ShowFormNonModal()
```

