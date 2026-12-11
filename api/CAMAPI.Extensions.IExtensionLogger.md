# <a id="CAMAPI_Extensions_IExtensionLogger"></a> Interface IExtensionLogger

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("094AC550-76C9-43B7-97A9-717EF8747A44")]
public interface IExtensionLogger
```

## Methods

### <a id="CAMAPI_Extensions_IExtensionLogger_Debug_System_String_"></a> Debug\(string\)

```csharp
void Debug(string message)
```

#### Parameters

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionLogger_Error_System_String_"></a> Error\(string\)

```csharp
void Error(string message)
```

#### Parameters

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionLogger_Head_System_String_"></a> Head\(string\)

```csharp
void Head(string message)
```

#### Parameters

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionLogger_Info_System_String_"></a> Info\(string\)

```csharp
void Info(string message)
```

#### Parameters

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionLogger_IsEventTypeActive_CAMAPI_Logger_TLogEventType_"></a> IsEventTypeActive\(TLogEventType\)

```csharp
bool IsEventTypeActive(TLogEventType EventType)
```

#### Parameters

`EventType` [TLogEventType](CAMAPI.Logger.TLogEventType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Extensions_IExtensionLogger_Log_CAMAPI_Logger_LogItem_"></a> Log\(LogItem\)

```csharp
void Log(LogItem Event)
```

#### Parameters

`Event` [LogItem](CAMAPI.Logger.LogItem.md)

### <a id="CAMAPI_Extensions_IExtensionLogger_Notify_CAMAPI_Logger_TLogEventType_System_String_System_String_"></a> Notify\(TLogEventType, string, string\)

```csharp
void Notify(TLogEventType EventType, string message, string Title)
```

#### Parameters

`EventType` [TLogEventType](CAMAPI.Logger.TLogEventType.md)

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Title` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionLogger_Verbose_System_String_"></a> Verbose\(string\)

```csharp
void Verbose(string message)
```

#### Parameters

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionLogger_Warning_System_String_"></a> Warning\(string\)

```csharp
void Warning(string message)
```

#### Parameters

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

