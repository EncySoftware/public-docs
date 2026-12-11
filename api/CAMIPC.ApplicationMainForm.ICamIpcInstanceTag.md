# <a id="CAMIPC_ApplicationMainForm_ICamIpcInstanceTag"></a> Interface ICamIpcInstanceTag

Namespace: [CAMIPC.ApplicationMainForm](CAMIPC.ApplicationMainForm.md)  
Assembly: CAMIPC.ApplicationMainForm.dll  

```csharp
[Guid("A67580FB-2C92-4628-8595-36361DA96609")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcInstanceTag
```

## Methods

### <a id="CAMIPC_ApplicationMainForm_ICamIpcInstanceTag_Clear_CAMIPC_ExecuteContext_TExecuteContext__"></a> Clear\(ref TExecuteContext\)

```csharp
void Clear(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcInstanceTag_GetAutoColor_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAutoColor\(ref TExecuteContext\)

```csharp
bool GetAutoColor(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcInstanceTag_GetColor_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetColor\(ref TExecuteContext\)

```csharp
int GetColor(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcInstanceTag_GetOwnerProcessId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetOwnerProcessId\(ref TExecuteContext\)

```csharp
int GetOwnerProcessId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcInstanceTag_GetText_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetText\(ref TExecuteContext\)

```csharp
string GetText(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcInstanceTag_SetAutoColor_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetAutoColor\(bool, ref TExecuteContext\)

```csharp
void SetAutoColor(bool Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcInstanceTag_SetColor_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetColor\(int, ref TExecuteContext\)

```csharp
void SetColor(int Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcInstanceTag_SetOwnerProcessId_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetOwnerProcessId\(int, ref TExecuteContext\)

```csharp
void SetOwnerProcessId(int ProcessId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ProcessId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcInstanceTag_SetText_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetText\(string, ref TExecuteContext\)

```csharp
void SetText(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

