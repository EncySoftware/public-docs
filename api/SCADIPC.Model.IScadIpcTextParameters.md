# <a id="SCADIPC_Model_IScadIpcTextParameters"></a> Interface IScadIpcTextParameters

Namespace: [SCADIPC.Model](SCADIPC.Model.md)  
Assembly: SCADIPC.Model.dll  

```csharp
[Guid("4855758D-0C91-53EA-838F-B12EB745DE65")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadIpcTextParameters
```

## Methods

### <a id="SCADIPC_Model_IScadIpcTextParameters_GetAlignment_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAlignment\(ref TExecuteContext\)

```csharp
TScadApiTextAlignment GetAlignment(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiTextAlignment](SCADAPI.Model.TScadApiTextAlignment.md)

### <a id="SCADIPC_Model_IScadIpcTextParameters_GetAngle_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAngle\(ref TExecuteContext\)

```csharp
double GetAngle(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_Model_IScadIpcTextParameters_GetBold_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetBold\(ref TExecuteContext\)

```csharp
bool GetBold(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_Model_IScadIpcTextParameters_GetFontFace_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFontFace\(ref TExecuteContext\)

```csharp
string GetFontFace(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcTextParameters_GetFontSize_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFontSize\(ref TExecuteContext\)

```csharp
double GetFontSize(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_Model_IScadIpcTextParameters_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcTextParameters_GetItalic_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetItalic\(ref TExecuteContext\)

```csharp
bool GetItalic(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADIPC_Model_IScadIpcTextParameters_GetRenderMode_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetRenderMode\(ref TExecuteContext\)

```csharp
TScadApiTextRenderMode GetRenderMode(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiTextRenderMode](SCADAPI.Model.TScadApiTextRenderMode.md)

### <a id="SCADIPC_Model_IScadIpcTextParameters_GetText_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetText\(ref TExecuteContext\)

```csharp
string GetText(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcTextParameters_GetX_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetX\(ref TExecuteContext\)

```csharp
double GetX(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_Model_IScadIpcTextParameters_GetY_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetY\(ref TExecuteContext\)

```csharp
double GetY(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="SCADIPC_Model_IScadIpcTextParameters_SetAlignment_SCADAPI_Model_TScadApiTextAlignment_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetAlignment\(TScadApiTextAlignment, ref TExecuteContext\)

```csharp
void SetAlignment(TScadApiTextAlignment Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [TScadApiTextAlignment](SCADAPI.Model.TScadApiTextAlignment.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcTextParameters_SetAngle_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetAngle\(double, ref TExecuteContext\)

```csharp
void SetAngle(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcTextParameters_SetBold_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetBold\(bool, ref TExecuteContext\)

```csharp
void SetBold(bool Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcTextParameters_SetFontFace_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetFontFace\(string, ref TExecuteContext\)

```csharp
void SetFontFace(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcTextParameters_SetFontSize_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetFontSize\(double, ref TExecuteContext\)

```csharp
void SetFontSize(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcTextParameters_SetItalic_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetItalic\(bool, ref TExecuteContext\)

```csharp
void SetItalic(bool Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcTextParameters_SetRenderMode_SCADAPI_Model_TScadApiTextRenderMode_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetRenderMode\(TScadApiTextRenderMode, ref TExecuteContext\)

```csharp
void SetRenderMode(TScadApiTextRenderMode Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [TScadApiTextRenderMode](SCADAPI.Model.TScadApiTextRenderMode.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcTextParameters_SetText_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetText\(string, ref TExecuteContext\)

```csharp
void SetText(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcTextParameters_SetX_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetX\(double, ref TExecuteContext\)

```csharp
void SetX(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcTextParameters_SetY_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetY\(double, ref TExecuteContext\)

```csharp
void SetY(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

