# <a id="CAMAPI_DotnetHelper_ExtensionLoggerHelper"></a> Class ExtensionLoggerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [IExtensionLogger](CAMAPI.Extensions.IExtensionLogger.md)

```csharp
public static class ExtensionLoggerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionLoggerHelper](CAMAPI.DotnetHelper.ExtensionLoggerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ExtensionLoggerHelper_Debug_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLogger__System_String_"></a> Debug\(ComWrapper<IExtensionLogger\>, string\)

Save message in log with LogEventType = debug

```csharp
public static void Debug(this ComWrapper<IExtensionLogger> loggerCom, string message)
```

#### Parameters

`loggerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLogger](CAMAPI.Extensions.IExtensionLogger.md)\>

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLoggerHelper_Error_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLogger__System_String_"></a> Error\(ComWrapper<IExtensionLogger\>, string\)

Save message in log with LogEventType = error

```csharp
public static void Error(this ComWrapper<IExtensionLogger> loggerCom, string message)
```

#### Parameters

`loggerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLogger](CAMAPI.Extensions.IExtensionLogger.md)\>

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLoggerHelper_Head_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLogger__System_String_"></a> Head\(ComWrapper<IExtensionLogger\>, string\)

Save message in log with LogEventType = head

```csharp
public static void Head(this ComWrapper<IExtensionLogger> loggerCom, string message)
```

#### Parameters

`loggerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLogger](CAMAPI.Extensions.IExtensionLogger.md)\>

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLoggerHelper_Info_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLogger__System_String_"></a> Info\(ComWrapper<IExtensionLogger\>, string\)

Save message in log with LogEventType = info

```csharp
public static void Info(this ComWrapper<IExtensionLogger> loggerCom, string message)
```

#### Parameters

`loggerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLogger](CAMAPI.Extensions.IExtensionLogger.md)\>

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLoggerHelper_IsEventTypeActive_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLogger__CAMAPI_Logger_TLogEventType_"></a> IsEventTypeActive\(ComWrapper<IExtensionLogger\>, TLogEventType\)

Check if event type should be processed

```csharp
public static bool IsEventTypeActive(this ComWrapper<IExtensionLogger> loggerCom, TLogEventType eventType)
```

#### Parameters

`loggerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLogger](CAMAPI.Extensions.IExtensionLogger.md)\>

`eventType` [TLogEventType](CAMAPI.Logger.TLogEventType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionLoggerHelper_Log_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLogger__CAMAPI_Logger_LogItem_"></a> Log\(ComWrapper<IExtensionLogger\>, LogItem\)

Add new event in log events

```csharp
public static void Log(this ComWrapper<IExtensionLogger> loggerCom, LogItem logEvent)
```

#### Parameters

`loggerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLogger](CAMAPI.Extensions.IExtensionLogger.md)\>

`logEvent` [LogItem](CAMAPI.Logger.LogItem.md)

### <a id="CAMAPI_DotnetHelper_ExtensionLoggerHelper_Notify_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLogger__CAMAPI_Logger_TLogEventType_System_String_System_String_"></a> Notify\(ComWrapper<IExtensionLogger\>, TLogEventType, string, string\)

Send notification to user in the main application

```csharp
public static void Notify(this ComWrapper<IExtensionLogger> loggerCom, TLogEventType eventType, string message, string title)
```

#### Parameters

`loggerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLogger](CAMAPI.Extensions.IExtensionLogger.md)\>

`eventType` [TLogEventType](CAMAPI.Logger.TLogEventType.md)

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

`title` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLoggerHelper_Verbose_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLogger__System_String_"></a> Verbose\(ComWrapper<IExtensionLogger\>, string\)

Save message in log with LogEventType = verbose

```csharp
public static void Verbose(this ComWrapper<IExtensionLogger> loggerCom, string message)
```

#### Parameters

`loggerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLogger](CAMAPI.Extensions.IExtensionLogger.md)\>

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionLoggerHelper_Warning_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionLogger__System_String_"></a> Warning\(ComWrapper<IExtensionLogger\>, string\)

Save message in log with LogEventType = warning

```csharp
public static void Warning(this ComWrapper<IExtensionLogger> loggerCom, string message)
```

#### Parameters

`loggerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionLogger](CAMAPI.Extensions.IExtensionLogger.md)\>

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

