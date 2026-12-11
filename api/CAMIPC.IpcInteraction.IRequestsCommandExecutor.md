# <a id="CAMIPC_IpcInteraction_IRequestsCommandExecutor"></a> Interface IRequestsCommandExecutor

Namespace: [CAMIPC.IpcInteraction](CAMIPC.IpcInteraction.md)  
Assembly: CAMIPC.IpcInteraction.dll  

```csharp
[Guid("8E78B3A6-FBB8-46C9-B03E-6DE7381A8FDA")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IRequestsCommandExecutor
```

## Methods

### <a id="CAMIPC_IpcInteraction_IRequestsCommandExecutor_Execute_CAMAPI_ResultStatus_IWrapperBase_System_String_System_String_System_String__System_String__"></a> Execute\(IWrapperBase, string, string, out string, out string\)

```csharp
TResultStatus Execute(IWrapperBase wrapper, string MethodName, string JsonParams, out string JsonResult, out string JsonError)
```

#### Parameters

`wrapper` [IWrapperBase](CAMAPI.ResultStatus.IWrapperBase.md)

`MethodName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`JsonParams` [string](https://learn.microsoft.com/dotnet/api/system.string)

`JsonResult` [string](https://learn.microsoft.com/dotnet/api/system.string)

`JsonError` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

