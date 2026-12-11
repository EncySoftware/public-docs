# <a id="CAMIPC_IpcInteraction_IIpcLogger"></a> Interface IIpcLogger

Namespace: [CAMIPC.IpcInteraction](CAMIPC.IpcInteraction.md)  
Assembly: CAMIPC.IpcInteraction.dll  

```csharp
[Guid("B9357EA3-CD23-4F72-AC2F-45E7E965267D")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IIpcLogger
```

## Methods

### <a id="CAMIPC_IpcInteraction_IIpcLogger_IsEventTypeActive_CAMAPI_Logger_TLogEventType_"></a> IsEventTypeActive\(TLogEventType\)

```csharp
bool IsEventTypeActive(TLogEventType EventType)
```

#### Parameters

`EventType` [TLogEventType](CAMAPI.Logger.TLogEventType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_IpcInteraction_IIpcLogger_Notify_CAMAPI_Logger_TLogEventType_System_String_System_String_"></a> Notify\(TLogEventType, string, string\)

```csharp
void Notify(TLogEventType EventType, string message, string Title)
```

#### Parameters

`EventType` [TLogEventType](CAMAPI.Logger.TLogEventType.md)

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Title` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IIpcLogger_debug_System_String_"></a> debug\(string\)

```csharp
void debug(string message)
```

#### Parameters

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IIpcLogger_error_System_String_"></a> error\(string\)

```csharp
void error(string message)
```

#### Parameters

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IIpcLogger_head_System_String_"></a> head\(string\)

```csharp
void head(string message)
```

#### Parameters

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IIpcLogger_info_System_String_"></a> info\(string\)

```csharp
void info(string message)
```

#### Parameters

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IIpcLogger_log_CAMAPI_Logger_LogItem_"></a> log\(LogItem\)

```csharp
void log(LogItem Event)
```

#### Parameters

`Event` [LogItem](CAMAPI.Logger.LogItem.md)

### <a id="CAMIPC_IpcInteraction_IIpcLogger_verbose_System_String_"></a> verbose\(string\)

```csharp
void verbose(string message)
```

#### Parameters

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IIpcLogger_warning_System_String_"></a> warning\(string\)

```csharp
void warning(string message)
```

#### Parameters

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

