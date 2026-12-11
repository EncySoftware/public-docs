# <a id="CAMIPC_IpcInteraction_IIpcInteraction"></a> Interface IIpcInteraction

Namespace: [CAMIPC.IpcInteraction](CAMIPC.IpcInteraction.md)  
Assembly: CAMIPC.IpcInteraction.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("5E2B6B1E-5B0A-4B0E-9B0A-9B0A9B0A9B0A")]
public interface IIpcInteraction
```

## Properties

### <a id="CAMIPC_IpcInteraction_IIpcInteraction_Logger"></a> Logger

```csharp
IIpcLogger Logger { get; set; }
```

#### Property Value

 [IIpcLogger](CAMIPC.IpcInteraction.IIpcLogger.md)

## Methods

### <a id="CAMIPC_IpcInteraction_IIpcInteraction_BeginExit_CAMAPI_ResultStatus_TResultStatus__"></a> BeginExit\(out TResultStatus\)

```csharp
void BeginExit(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_IpcInteraction_IIpcInteraction_CreateIpcServer_System_String_System_Int32_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> CreateIpcServer\(string, int, int, out TResultStatus\)

```csharp
IIpcServer CreateIpcServer(string ServerIdent, int MinPort, int MaxPort, out TResultStatus ResultStatus)
```

#### Parameters

`ServerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`MinPort` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`MaxPort` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IIpcServer](CAMIPC.IpcInteraction.IIpcServer.md)

### <a id="CAMIPC_IpcInteraction_IIpcInteraction_CreateIpcServerLazy_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> CreateIpcServerLazy\(string, out TResultStatus\)

```csharp
IIpcServer CreateIpcServerLazy(string ServerIdent, out TResultStatus ResultStatus)
```

#### Parameters

`ServerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IIpcServer](CAMIPC.IpcInteraction.IIpcServer.md)

### <a id="CAMIPC_IpcInteraction_IIpcInteraction_CreateListenerServer_System_String_System_Int32_System_Int32_CAMIPC_IpcInteraction_IIpcRequestHandler_CAMAPI_ResultStatus_TResultStatus__"></a> CreateListenerServer\(string, int, int, IIpcRequestHandler, out TResultStatus\)

```csharp
IIpcServer CreateListenerServer(string ServerIdent, int MinPort, int MaxPort, IIpcRequestHandler Handler, out TResultStatus ResultStatus)
```

#### Parameters

`ServerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`MinPort` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`MaxPort` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Handler` [IIpcRequestHandler](CAMIPC.IpcInteraction.IIpcRequestHandler.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IIpcServer](CAMIPC.IpcInteraction.IIpcServer.md)

### <a id="CAMIPC_IpcInteraction_IIpcInteraction_GetApplicationLogFilePath"></a> GetApplicationLogFilePath\(\)

```csharp
string GetApplicationLogFilePath()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IIpcInteraction_GetInstanceState_CAMAPI_ResultStatus_TResultStatus__"></a> GetInstanceState\(out TResultStatus\)

```csharp
TIpcInstanceState GetInstanceState(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TIpcInstanceState](CAMIPC.IpcInteraction.TIpcInstanceState.md)

### <a id="CAMIPC_IpcInteraction_IIpcInteraction_GetIpcEventListenerManager_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetIpcEventListenerManager\(string, out TResultStatus\)

```csharp
IIpcEventListenerManager GetIpcEventListenerManager(string ServerIdent, out TResultStatus ResultStatus)
```

#### Parameters

`ServerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IIpcEventListenerManager](CAMIPC.IpcInteraction.IIpcEventListenerManager.md)

### <a id="CAMIPC_IpcInteraction_IIpcInteraction_GetIpcMessageSender_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetIpcMessageSender\(string, out TResultStatus\)

```csharp
IIpcMessageSender GetIpcMessageSender(string ServerIdent, out TResultStatus ResultStatus)
```

#### Parameters

`ServerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IIpcMessageSender](CAMIPC.IpcInteraction.IIpcMessageSender.md)

### <a id="CAMIPC_IpcInteraction_IIpcInteraction_GetIpcServerPort_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetIpcServerPort\(string, out TResultStatus\)

```csharp
int GetIpcServerPort(string ServerIdent, out TResultStatus ResultStatus)
```

#### Parameters

`ServerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_IpcInteraction_IIpcInteraction_GetJsonParser"></a> GetJsonParser\(\)

```csharp
IJsonParser GetJsonParser()
```

#### Returns

 [IJsonParser](CAMIPC.IpcInteraction.IJsonParser.md)

### <a id="CAMIPC_IpcInteraction_IIpcInteraction_WaitInstanceReady_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> WaitInstanceReady\(int, out TResultStatus\)

```csharp
TIpcInstanceState WaitInstanceReady(int TimeoutMs, out TResultStatus ResultStatus)
```

#### Parameters

`TimeoutMs` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TIpcInstanceState](CAMIPC.IpcInteraction.TIpcInstanceState.md)

