# <a id="STLoggingInterface_IST_LogsListener"></a> Interface IST\_LogsListener

Namespace: [STLoggingInterface](STLoggingInterface.md)  
Assembly: STLoggingInterface.dll  

```csharp
[Guid("7A6E93CD-4FFB-44C1-A36B-D83E2D6BE7C6")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IST_LogsListener
```

## Methods

### <a id="STLoggingInterface_IST_LogsListener_GetIsEnabled"></a> GetIsEnabled\(\)

```csharp
bool GetIsEnabled()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STLoggingInterface_IST_LogsListener_GetLogLevel"></a> GetLogLevel\(\)

```csharp
ushort GetLogLevel()
```

#### Returns

 [ushort](https://learn.microsoft.com/dotnet/api/system.uint16)

### <a id="STLoggingInterface_IST_LogsListener_IsQueueable"></a> IsQueueable\(\)

```csharp
bool IsQueueable()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STLoggingInterface_IST_LogsListener_WriteLogEvent_STLoggingInterface_TST_LogItem_"></a> WriteLogEvent\(TST\_LogItem\)

```csharp
void WriteLogEvent(TST_LogItem Event)
```

#### Parameters

`Event` [TST\_LogItem](STLoggingInterface.TST\_LogItem.md)

