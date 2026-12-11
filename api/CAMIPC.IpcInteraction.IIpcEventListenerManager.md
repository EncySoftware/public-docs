# <a id="CAMIPC_IpcInteraction_IIpcEventListenerManager"></a> Interface IIpcEventListenerManager

Namespace: [CAMIPC.IpcInteraction](CAMIPC.IpcInteraction.md)  
Assembly: CAMIPC.IpcInteraction.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("DD2A0CC2-95CF-4E72-A3E6-C22996183637")]
public interface IIpcEventListenerManager
```

## Methods

### <a id="CAMIPC_IpcInteraction_IIpcEventListenerManager_RegisterHandler_System_String_System_String_System_String_CAMIPC_EventHandler_ICamIpcEventHandler_CAMIPC_EventHandler_ICamIpcEventListener_CAMAPI_ResultStatus_TResultStatus__"></a> RegisterHandler\(string, string, string, ICamIpcEventHandler, ICamIpcEventListener, out TResultStatus\)

```csharp
void RegisterHandler(string senderInstanceIdent, string EventHeader, string HandlerIdent, ICamIpcEventHandler Handler, ICamIpcEventListener Listener, out TResultStatus ResultStatus)
```

#### Parameters

`senderInstanceIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`EventHeader` [string](https://learn.microsoft.com/dotnet/api/system.string)

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Handler` [ICamIpcEventHandler](CAMIPC.EventHandler.ICamIpcEventHandler.md)

`Listener` [ICamIpcEventListener](CAMIPC.EventHandler.ICamIpcEventListener.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_IpcInteraction_IIpcEventListenerManager_RegisterListener_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> RegisterListener\(string, out TResultStatus\)

```csharp
ICamIpcEventListener RegisterListener(string ListenerIdent, out TResultStatus ResultStatus)
```

#### Parameters

`ListenerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamIpcEventListener](CAMIPC.EventHandler.ICamIpcEventListener.md)

### <a id="CAMIPC_IpcInteraction_IIpcEventListenerManager_UnregisterHandler_System_String_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> UnregisterHandler\(string, string, string, out TResultStatus\)

```csharp
void UnregisterHandler(string senderInstanceIdent, string HandlerIdent, string ListenerIdent, out TResultStatus ResultStatus)
```

#### Parameters

`senderInstanceIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ListenerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_IpcInteraction_IIpcEventListenerManager_UnregisterHandlerForAll_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> UnregisterHandlerForAll\(string, string, out TResultStatus\)

```csharp
void UnregisterHandlerForAll(string senderInstanceIdent, string HandlerIdent, out TResultStatus ResultStatus)
```

#### Parameters

`senderInstanceIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_IpcInteraction_IIpcEventListenerManager_UnregisterListener_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> UnregisterListener\(string, out TResultStatus\)

```csharp
void UnregisterListener(string ListenerIdent, out TResultStatus ResultStatus)
```

#### Parameters

`ListenerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

