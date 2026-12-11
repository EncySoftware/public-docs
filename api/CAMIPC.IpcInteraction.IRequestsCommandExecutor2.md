# <a id="CAMIPC_IpcInteraction_IRequestsCommandExecutor2"></a> Interface IRequestsCommandExecutor2

Namespace: [CAMIPC.IpcInteraction](CAMIPC.IpcInteraction.md)  
Assembly: CAMIPC.IpcInteraction.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("5C41D9B7-2E83-4F16-8A7D-6B09E3C5F248")]
public interface IRequestsCommandExecutor2
```

## Methods

### <a id="CAMIPC_IpcInteraction_IRequestsCommandExecutor2_Execute_CAMAPI_ResultStatus_IWrapperBase_System_String_System_String_System_String_System_String__System_String__"></a> Execute\(IWrapperBase, string, string, string, out string, out string\)

```csharp
TResultStatus Execute(IWrapperBase wrapper, string MethodName, string JsonParams, string SenderIdent, out string JsonResult, out string JsonError)
```

#### Parameters

`wrapper` [IWrapperBase](CAMAPI.ResultStatus.IWrapperBase.md)

`MethodName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`JsonParams` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SenderIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`JsonResult` [string](https://learn.microsoft.com/dotnet/api/system.string)

`JsonError` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

