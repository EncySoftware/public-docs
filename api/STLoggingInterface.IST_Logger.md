# <a id="STLoggingInterface_IST_Logger"></a> Interface IST\_Logger

Namespace: [STLoggingInterface](STLoggingInterface.md)  
Assembly: STLoggingInterface.dll  

```csharp
[Guid("79D05A3A-BBB6-48B2-9549-DEE81E864C01")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IST_Logger
```

## Properties

### <a id="STLoggingInterface_IST_Logger_IgnoreExceptionStr"></a> IgnoreExceptionStr

```csharp
string IgnoreExceptionStr { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STLoggingInterface_IST_Logger_LogLevel"></a> LogLevel

```csharp
ushort LogLevel { get; set; }
```

#### Property Value

 [ushort](https://learn.microsoft.com/dotnet/api/system.uint16)

### <a id="STLoggingInterface_IST_Logger_LogLevelStr"></a> LogLevelStr

```csharp
string LogLevelStr { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="STLoggingInterface_IST_Logger_Add_STLoggingInterface_TST_LogItem_"></a> Add\(TST\_LogItem\)

```csharp
void Add(TST_LogItem Event)
```

#### Parameters

`Event` [TST\_LogItem](STLoggingInterface.TST\_LogItem.md)

### <a id="STLoggingInterface_IST_Logger_IsIgnoreExceptionClass_System_String_"></a> IsIgnoreExceptionClass\(string\)

```csharp
bool IsIgnoreExceptionClass(string ExceptionClass)
```

#### Parameters

`ExceptionClass` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STLoggingInterface_IST_Logger_LogEventIsEnabled_STLoggingInterface_TST_LogEventType_"></a> LogEventIsEnabled\(TST\_LogEventType\)

```csharp
bool LogEventIsEnabled(TST_LogEventType EventType)
```

#### Parameters

`EventType` [TST\_LogEventType](STLoggingInterface.TST\_LogEventType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STLoggingInterface_IST_Logger_RegListener_STLoggingInterface_IST_LogsListener_"></a> RegListener\(IST\_LogsListener\)

```csharp
void RegListener(IST_LogsListener Listener)
```

#### Parameters

`Listener` [IST\_LogsListener](STLoggingInterface.IST\_LogsListener.md)

### <a id="STLoggingInterface_IST_Logger_Start"></a> Start\(\)

```csharp
void Start()
```

### <a id="STLoggingInterface_IST_Logger_Stop"></a> Stop\(\)

```csharp
void Stop()
```

### <a id="STLoggingInterface_IST_Logger_UnRegListener_STLoggingInterface_IST_LogsListener_"></a> UnRegListener\(IST\_LogsListener\)

```csharp
void UnRegListener(IST_LogsListener Listener)
```

#### Parameters

`Listener` [IST\_LogsListener](STLoggingInterface.IST\_LogsListener.md)

