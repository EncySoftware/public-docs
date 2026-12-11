# <a id="CAMAPI_TechOperation_IExtensionGeomCLDataConverter"></a> Interface IExtensionGeomCLDataConverter

Namespace: [CAMAPI.TechOperation](CAMAPI.TechOperation.md)  
Assembly: CAMAPI.TechOperation.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("369770EF-E71B-4FC0-B3B4-A8B55035DE45")]
public interface IExtensionGeomCLDataConverter
```

## Methods

### <a id="CAMAPI_TechOperation_IExtensionGeomCLDataConverter_FinalizeConverter"></a> FinalizeConverter\(\)

```csharp
void FinalizeConverter()
```

### <a id="CAMAPI_TechOperation_IExtensionGeomCLDataConverter_GetCLDReceiverWrapper_CAMAPI_TechOperation_ICamApiTechOperation_CAMAPI_MCDFormerTypes_ICamApiCLDReceiver_CAMAPI_ResultStatus_TResultStatus__"></a> GetCLDReceiverWrapper\(ICamApiTechOperation, ICamApiCLDReceiver, out TResultStatus\)

```csharp
ICamApiCLDReceiver GetCLDReceiverWrapper(ICamApiTechOperation TechOperation, ICamApiCLDReceiver Receiver, out TResultStatus ret)
```

#### Parameters

`TechOperation` [ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)

`Receiver` [ICamApiCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiCLDReceiver.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiCLDReceiver](CAMAPI.MCDFormerTypes.ICamApiCLDReceiver.md)

