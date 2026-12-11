# <a id="CAMIPC_IpcInteraction_IIpcMessageSender"></a> Interface IIpcMessageSender

Namespace: [CAMIPC.IpcInteraction](CAMIPC.IpcInteraction.md)  
Assembly: CAMIPC.IpcInteraction.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("8B979F5B-E384-435F-B2D2-C54A2949DFB4")]
public interface IIpcMessageSender
```

## Properties

### <a id="CAMIPC_IpcInteraction_IIpcMessageSender_AsyncAnswersPort"></a> AsyncAnswersPort

```csharp
int AsyncAnswersPort { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_IpcInteraction_IIpcMessageSender_ClientIdent"></a> ClientIdent

```csharp
string ClientIdent { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IIpcMessageSender_Port"></a> Port

```csharp
int Port { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_IpcInteraction_IIpcMessageSender_SendMessage_System_String_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SendMessage\(string, string, string, ref TExecuteContext\)

```csharp
void SendMessage(string InstanceId, string commandName, string commandParams, ref TExecuteContext ExecuteContext)
```

#### Parameters

`InstanceId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`commandName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`commandParams` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_IpcInteraction_IIpcMessageSender_StartAsyncAnswers_System_Int32_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> StartAsyncAnswers\(int, int, out TResultStatus\)

```csharp
int StartAsyncAnswers(int MinPort, int MaxPort, out TResultStatus ResultStatus)
```

#### Parameters

`MinPort` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`MaxPort` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_IpcInteraction_IIpcMessageSender_StopAsyncAnswers_CAMAPI_ResultStatus_TResultStatus__"></a> StopAsyncAnswers\(out TResultStatus\)

```csharp
void StopAsyncAnswers(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_IpcInteraction_IIpcMessageSender_WaitForLastAsyncCommand_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> WaitForLastAsyncCommand\(int, out TResultStatus\)

```csharp
void WaitForLastAsyncCommand(int timeout, out TResultStatus ResultStatus)
```

#### Parameters

`timeout` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

