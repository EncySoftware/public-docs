# <a id="CAMIPC_ApplicationMainForm_ICamIpcProgressIndicator"></a> Interface ICamIpcProgressIndicator

Namespace: [CAMIPC.ApplicationMainForm](CAMIPC.ApplicationMainForm.md)  
Assembly: CAMIPC.ApplicationMainForm.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("C5F39E28-7D4A-4F1B-9C63-2E8B1D5A3F79")]
public interface ICamIpcProgressIndicator
```

## Methods

### <a id="CAMIPC_ApplicationMainForm_ICamIpcProgressIndicator_GetCaption_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCaption\(ref TExecuteContext\)

```csharp
string GetCaption(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcProgressIndicator_GetPercent_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetPercent\(ref TExecuteContext\)

```csharp
int GetPercent(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcProgressIndicator_Hide_CAMIPC_ExecuteContext_TExecuteContext__"></a> Hide\(ref TExecuteContext\)

```csharp
void Hide(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcProgressIndicator_RegisterHandler_System_String_CAMIPC_EventHandler_ICamIpcEventHandler_CAMIPC_EventHandler_ICamIpcEventListener_CAMIPC_ExecuteContext_TExecuteContext__"></a> RegisterHandler\(string, ICamIpcEventHandler, ICamIpcEventListener, ref TExecuteContext\)

```csharp
void RegisterHandler(string HandlerIdent, ICamIpcEventHandler Handler, ICamIpcEventListener Listener, ref TExecuteContext ExecuteContext)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Handler` [ICamIpcEventHandler](CAMIPC.EventHandler.ICamIpcEventHandler.md)

`Listener` [ICamIpcEventListener](CAMIPC.EventHandler.ICamIpcEventListener.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcProgressIndicator_SetCaption_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetCaption\(string, ref TExecuteContext\)

```csharp
void SetCaption(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcProgressIndicator_SetPercent_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetPercent\(int, ref TExecuteContext\)

```csharp
void SetPercent(int Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcProgressIndicator_Show_CAMIPC_ExecuteContext_TExecuteContext__"></a> Show\(ref TExecuteContext\)

```csharp
void Show(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcProgressIndicator_UnregisterHandler_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> UnregisterHandler\(string, ref TExecuteContext\)

```csharp
void UnregisterHandler(string HandlerIdent, ref TExecuteContext ExecuteContext)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

