# <a id="CAMIPC_DotnetHelper_NCGenerationResultsHelper"></a> Class NCGenerationResultsHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcNCGenerationResults](CAMIPC.NCMaker.ICamIpcNCGenerationResults.md) and [ICamIpcNCMakerCLDataInfo](CAMIPC.NCMaker.ICamIpcNCMakerCLDataInfo.md)

```csharp
public static class NCGenerationResultsHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[NCGenerationResultsHelper](CAMIPC.DotnetHelper.NCGenerationResultsHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_NCGenerationResultsHelper_CLDFileName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_NCMaker_ICamIpcNCMakerCLDataInfo__"></a> CLDFileName\(ComWrapper<ICamIpcNCMakerCLDataInfo\>\)

CLData file for postprocessing

```csharp
public static string CLDFileName(this ComWrapper<ICamIpcNCMakerCLDataInfo> clDataInfoCom)
```

#### Parameters

`clDataInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNCMakerCLDataInfo](CAMIPC.NCMaker.ICamIpcNCMakerCLDataInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_NCGenerationResultsHelper_CLDataFileName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_NCMaker_ICamIpcNCGenerationResults__"></a> CLDataFileName\(ComWrapper<ICamIpcNCGenerationResults\>\)

Path to CLData file used for NC generation

```csharp
public static string CLDataFileName(this ComWrapper<ICamIpcNCGenerationResults> resultsCom)
```

#### Parameters

`resultsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNCGenerationResults](CAMIPC.NCMaker.ICamIpcNCGenerationResults.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_NCGenerationResultsHelper_CLDataInfo_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_NCMaker_ICamIpcNCGenerationResults__"></a> CLDataInfo\(ComWrapper<ICamIpcNCGenerationResults\>\)

Information about the CLData used for NC generation

```csharp
public static ComWrapper<ICamIpcNCMakerCLDataInfo> CLDataInfo(this ComWrapper<ICamIpcNCGenerationResults> resultsCom)
```

#### Parameters

`resultsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNCGenerationResults](CAMIPC.NCMaker.ICamIpcNCGenerationResults.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNCMakerCLDataInfo](CAMIPC.NCMaker.ICamIpcNCMakerCLDataInfo.md)\>

### <a id="CAMIPC_DotnetHelper_NCGenerationResultsHelper_GeneratedOK_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_NCMaker_ICamIpcNCGenerationResults__"></a> GeneratedOK\(ComWrapper<ICamIpcNCGenerationResults\>\)

True if generation finished successfully

```csharp
public static bool GeneratedOK(this ComWrapper<ICamIpcNCGenerationResults> resultsCom)
```

#### Parameters

`resultsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNCGenerationResults](CAMIPC.NCMaker.ICamIpcNCGenerationResults.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_NCGenerationResultsHelper_Messages_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_NCMaker_ICamIpcNCGenerationResults__"></a> Messages\(ComWrapper<ICamIpcNCGenerationResults\>\)

Messages reported by the postprocessor

```csharp
public static ComWrapper<IListString> Messages(this ComWrapper<ICamIpcNCGenerationResults> resultsCom)
```

#### Parameters

`resultsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNCGenerationResults](CAMIPC.NCMaker.ICamIpcNCGenerationResults.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IListString](CAMAPI.Generic.List.IListString.md)\>

### <a id="CAMIPC_DotnetHelper_NCGenerationResultsHelper_NCFileNames_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_NCMaker_ICamIpcNCGenerationResults__"></a> NCFileNames\(ComWrapper<ICamIpcNCGenerationResults\>\)

Names of the generated NC program files

```csharp
public static ComWrapper<IListString> NCFileNames(this ComWrapper<ICamIpcNCGenerationResults> resultsCom)
```

#### Parameters

`resultsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNCGenerationResults](CAMIPC.NCMaker.ICamIpcNCGenerationResults.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IListString](CAMAPI.Generic.List.IListString.md)\>

### <a id="CAMIPC_DotnetHelper_NCGenerationResultsHelper_PostProcessorFilePath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_NCMaker_ICamIpcNCGenerationResults__"></a> PostProcessorFilePath\(ComWrapper<ICamIpcNCGenerationResults\>\)

Path to postprocessor file the NC program was generated by

```csharp
public static string PostProcessorFilePath(this ComWrapper<ICamIpcNCGenerationResults> resultsCom)
```

#### Parameters

`resultsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNCGenerationResults](CAMIPC.NCMaker.ICamIpcNCGenerationResults.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_NCGenerationResultsHelper_TranslatedByDotNet_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_NCMaker_ICamIpcNCGenerationResults__"></a> TranslatedByDotNet\(ComWrapper<ICamIpcNCGenerationResults\>\)

True if NC was generated by dotnet postprocessor, False if by sppx

```csharp
public static bool TranslatedByDotNet(this ComWrapper<ICamIpcNCGenerationResults> resultsCom)
```

#### Parameters

`resultsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNCGenerationResults](CAMIPC.NCMaker.ICamIpcNCGenerationResults.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

