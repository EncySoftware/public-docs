# <a id="CAMAPI_NCMaker_IExtensionNCFilesExporter"></a> Interface IExtensionNCFilesExporter

Namespace: [CAMAPI.NCMaker](CAMAPI.NCMaker.md)  
Assembly: CAMAPI.NCMaker.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("21B42EF5-E79C-41E3-B9B3-BA5BE0D083D5")]
public interface IExtensionNCFilesExporter
```

## Properties

### <a id="CAMAPI_NCMaker_IExtensionNCFilesExporter_TargetsCount"></a> TargetsCount

```csharp
int TargetsCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_NCMaker_IExtensionNCFilesExporter_ExportToTarget_System_Int32_CAMAPI_NCMaker_ICamApiNCGenerationResults_CAMAPI_ResultStatus_TResultStatus__"></a> ExportToTarget\(int, ICamApiNCGenerationResults, out TResultStatus\)

```csharp
void ExportToTarget(int TargetIndex, ICamApiNCGenerationResults NCGenerationResults, out TResultStatus ret)
```

#### Parameters

`TargetIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`NCGenerationResults` [ICamApiNCGenerationResults](CAMAPI.NCMaker.ICamApiNCGenerationResults.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_NCMaker_IExtensionNCFilesExporter_GetTargetCaption_System_Int32_"></a> GetTargetCaption\(int\)

```csharp
string GetTargetCaption(int TargetIndex)
```

#### Parameters

`TargetIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

