# <a id="CAMAPI_NCMaker_ICamApiNCGenerationResults"></a> Interface ICamApiNCGenerationResults

Namespace: [CAMAPI.NCMaker](CAMAPI.NCMaker.md)  
Assembly: CAMAPI.NCMaker.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("A92BD109-8D9D-42D0-9E4B-523E006C1F9C")]
public interface ICamApiNCGenerationResults
```

## Properties

### <a id="CAMAPI_NCMaker_ICamApiNCGenerationResults_CLDataFileName"></a> CLDataFileName

```csharp
string CLDataFileName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_NCMaker_ICamApiNCGenerationResults_CLDataInfo"></a> CLDataInfo

```csharp
ICamApiNCMakerCLDataInfo CLDataInfo { get; }
```

#### Property Value

 [ICamApiNCMakerCLDataInfo](CAMAPI.NCMaker.ICamApiNCMakerCLDataInfo.md)

### <a id="CAMAPI_NCMaker_ICamApiNCGenerationResults_GeneratedOK"></a> GeneratedOK

```csharp
bool GeneratedOK { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_NCMaker_ICamApiNCGenerationResults_Messages"></a> Messages

```csharp
IListString Messages { get; }
```

#### Property Value

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_NCMaker_ICamApiNCGenerationResults_NCFileNames"></a> NCFileNames

```csharp
IListString NCFileNames { get; }
```

#### Property Value

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_NCMaker_ICamApiNCGenerationResults_PostProcessorFilePath"></a> PostProcessorFilePath

```csharp
string PostProcessorFilePath { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_NCMaker_ICamApiNCGenerationResults_Settings"></a> Settings

```csharp
ICamApiMakeCncSettings Settings { get; }
```

#### Property Value

 [ICamApiMakeCncSettings](CAMAPI.NCMaker.ICamApiMakeCncSettings.md)

### <a id="CAMAPI_NCMaker_ICamApiNCGenerationResults_TranslatedByDotNet"></a> TranslatedByDotNet

```csharp
bool TranslatedByDotNet { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

