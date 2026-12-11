# <a id="CAMIPC_IpcInteraction_IRequestsHandlerProceedHelper"></a> Interface IRequestsHandlerProceedHelper

Namespace: [CAMIPC.IpcInteraction](CAMIPC.IpcInteraction.md)  
Assembly: CAMIPC.IpcInteraction.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("0CC0CF30-2037-429F-8C2E-9346DAD0E926")]
public interface IRequestsHandlerProceedHelper
```

## Methods

### <a id="CAMIPC_IpcInteraction_IRequestsHandlerProceedHelper_AfterProceedRequest_CAMAPI_ResultStatus_IWrapperBase_CAMIPC_IpcInteraction_IRequestJsonParser_System_String_System_String_"></a> AfterProceedRequest\(IWrapperBase, IRequestJsonParser, string, string\)

```csharp
void AfterProceedRequest(IWrapperBase wrapper, IRequestJsonParser request, string ValueResult, string ValueError)
```

#### Parameters

`wrapper` [IWrapperBase](CAMAPI.ResultStatus.IWrapperBase.md)

`request` [IRequestJsonParser](CAMIPC.IpcInteraction.IRequestJsonParser.md)

`ValueResult` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ValueError` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_IpcInteraction_IRequestsHandlerProceedHelper_BeforeProceedRequest_CAMAPI_ResultStatus_IWrapperBase_CAMIPC_IpcInteraction_IRequestJsonParser_"></a> BeforeProceedRequest\(IWrapperBase, IRequestJsonParser\)

```csharp
void BeforeProceedRequest(IWrapperBase wrapper, IRequestJsonParser request)
```

#### Parameters

`wrapper` [IWrapperBase](CAMAPI.ResultStatus.IWrapperBase.md)

`request` [IRequestJsonParser](CAMIPC.IpcInteraction.IRequestJsonParser.md)

