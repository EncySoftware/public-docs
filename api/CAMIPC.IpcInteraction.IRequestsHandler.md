# <a id="CAMIPC_IpcInteraction_IRequestsHandler"></a> Interface IRequestsHandler

Namespace: [CAMIPC.IpcInteraction](CAMIPC.IpcInteraction.md)  
Assembly: CAMIPC.IpcInteraction.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("A100D337-8553-4D5A-9232-E5BF258744A8")]
public interface IRequestsHandler
```

## Properties

### <a id="CAMIPC_IpcInteraction_IRequestsHandler_ExecutingCommandsCount"></a> ExecutingCommandsCount

```csharp
int ExecutingCommandsCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_IpcInteraction_IRequestsHandler_ProceedHelper"></a> ProceedHelper

```csharp
IRequestsHandlerProceedHelper ProceedHelper { get; set; }
```

#### Property Value

 [IRequestsHandlerProceedHelper](CAMIPC.IpcInteraction.IRequestsHandlerProceedHelper.md)

## Methods

### <a id="CAMIPC_IpcInteraction_IRequestsHandler_ProceedRequest_CAMIPC_IpcInteraction_IRequestJsonParser_System_String__System_String__CAMAPI_ResultStatus_TResultStatus__"></a> ProceedRequest\(IRequestJsonParser, out string, out string, out TResultStatus\)

```csharp
void ProceedRequest(IRequestJsonParser request, out string ValueResult, out string ValueError, out TResultStatus ResultStatus)
```

#### Parameters

`request` [IRequestJsonParser](CAMIPC.IpcInteraction.IRequestJsonParser.md)

`ValueResult` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ValueError` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_IpcInteraction_IRequestsHandler_RegisterClient_System_String_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> RegisterClient\(string, int, out TResultStatus\)

```csharp
void RegisterClient(string ClientIdent, int AnswersPort, out TResultStatus ResultStatus)
```

#### Parameters

`ClientIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AnswersPort` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_IpcInteraction_IRequestsHandler_RegisterWorkingThread_System_Int32_CAMIPC_IpcInteraction_IRequestsCommandExecutor_CAMAPI_ResultStatus_TResultStatus__"></a> RegisterWorkingThread\(int, IRequestsCommandExecutor, out TResultStatus\)

```csharp
void RegisterWorkingThread(int ThreadHandle, IRequestsCommandExecutor Executor, out TResultStatus ResultStatus)
```

#### Parameters

`ThreadHandle` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Executor` [IRequestsCommandExecutor](CAMIPC.IpcInteraction.IRequestsCommandExecutor.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_IpcInteraction_IRequestsHandler_UnregisterClient_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> UnregisterClient\(string, out TResultStatus\)

```csharp
void UnregisterClient(string ClientIdent, out TResultStatus ResultStatus)
```

#### Parameters

`ClientIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_IpcInteraction_IRequestsHandler_UnregisterWorkingThread_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> UnregisterWorkingThread\(int, out TResultStatus\)

```csharp
void UnregisterWorkingThread(int ThreadHandle, out TResultStatus ResultStatus)
```

#### Parameters

`ThreadHandle` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_IpcInteraction_IRequestsHandler_UpdateWorkingThread_System_Int32_CAMIPC_IpcInteraction_IRequestsCommandExecutor_CAMAPI_ResultStatus_TResultStatus__"></a> UpdateWorkingThread\(int, IRequestsCommandExecutor, out TResultStatus\)

```csharp
void UpdateWorkingThread(int ThreadHandle, IRequestsCommandExecutor Executor, out TResultStatus ResultStatus)
```

#### Parameters

`ThreadHandle` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Executor` [IRequestsCommandExecutor](CAMIPC.IpcInteraction.IRequestsCommandExecutor.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

