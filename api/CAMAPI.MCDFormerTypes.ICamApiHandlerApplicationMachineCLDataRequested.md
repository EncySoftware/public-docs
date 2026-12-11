# <a id="CAMAPI_MCDFormerTypes_ICamApiHandlerApplicationMachineCLDataRequested"></a> Interface ICamApiHandlerApplicationMachineCLDataRequested

Namespace: [CAMAPI.MCDFormerTypes](CAMAPI.MCDFormerTypes.md)  
Assembly: CAMAPI.MCDFormerTypes.dll  

```csharp
[Guid("9C1F0D5E-6B3A-4D82-A4E7-2F5C8B0D71A4")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiHandlerApplicationMachineCLDataRequested
```

## Methods

### <a id="CAMAPI_MCDFormerTypes_ICamApiHandlerApplicationMachineCLDataRequested_MachineCLDataRequested_System_String_CAMAPI_MCDFormerTypes_ICamApiMachineCLDReceiver_System_String_"></a> MachineCLDataRequested\(string, ICamApiMachineCLDReceiver, string\)

```csharp
void MachineCLDataRequested(string HandlerIdent, ICamApiMachineCLDReceiver Receiver, string OperationId)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Receiver` [ICamApiMachineCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiMachineCLDReceiver.md)

`OperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

