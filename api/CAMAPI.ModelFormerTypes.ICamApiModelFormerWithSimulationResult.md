# <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithSimulationResult"></a> Interface ICamApiModelFormerWithSimulationResult

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[Guid("6C7E81BD-1726-4D97-B683-CF76009E54DD")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiModelFormerWithSimulationResult
```

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithSimulationResult_AddSimulationResult_System_String_CAMAPI_ModelFormerTypes_TModelFormerSimulationResultLoad__CAMAPI_ResultStatus_TResultStatus__"></a> AddSimulationResult\(string, out TModelFormerSimulationResultLoad, out TResultStatus\)

```csharp
ICamApiModelItem AddSimulationResult(string FileName, out TModelFormerSimulationResultLoad Load, out TResultStatus ResultStatus)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Load` [TModelFormerSimulationResultLoad](CAMAPI.ModelFormerTypes.TModelFormerSimulationResultLoad.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)

