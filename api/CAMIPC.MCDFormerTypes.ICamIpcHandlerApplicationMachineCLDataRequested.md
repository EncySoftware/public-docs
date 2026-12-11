# <a id="CAMIPC_MCDFormerTypes_ICamIpcHandlerApplicationMachineCLDataRequested"></a> Interface ICamIpcHandlerApplicationMachineCLDataRequested

Namespace: [CAMIPC.MCDFormerTypes](CAMIPC.MCDFormerTypes.md)  
Assembly: CAMIPC.MCDFormerTypes.dll  

```csharp
[Guid("4B8D61CA-97F2-4E35-B0A6-5D1E8C4F2739")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcHandlerApplicationMachineCLDataRequested
```

## Methods

### <a id="CAMIPC_MCDFormerTypes_ICamIpcHandlerApplicationMachineCLDataRequested_MachineCLDataRequested_System_String_CAMIPC_MCDFormerTypes_ICamIpcMachineCLDReceiver_System_String_"></a> MachineCLDataRequested\(string, ICamIpcMachineCLDReceiver, string\)

```csharp
void MachineCLDataRequested(string HandlerIdent, ICamIpcMachineCLDReceiver Receiver, string OperationId)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Receiver` [ICamIpcMachineCLDReceiver](CAMIPC.MCDFormerTypes.ICamIpcMachineCLDReceiver.md)

`OperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

