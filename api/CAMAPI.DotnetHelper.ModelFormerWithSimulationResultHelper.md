# <a id="CAMAPI_DotnetHelper_ModelFormerWithSimulationResultHelper"></a> Class ModelFormerWithSimulationResultHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelFormerWithSimulationResult](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithSimulationResult.md)

```csharp
public static class ModelFormerWithSimulationResultHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithSimulationResultHelper](CAMAPI.DotnetHelper.ModelFormerWithSimulationResultHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelFormerWithSimulationResultHelper_AddSimulationResult_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithSimulationResult__System_String_CAMAPI_ModelFormerTypes_TModelFormerSimulationResultLoad__"></a> AddSimulationResult\(ComWrapper<ICamApiModelFormerWithSimulationResult\>, string, out TModelFormerSimulationResultLoad\)

Add the simulation result from the .camsr file as an item named after the file. The wrapper is null when
<code class="paramref">load</code> is not `CAMAPI.ModelFormerTypes.TModelFormerSimulationResultLoad.mfsrAdded`: nothing is added then.
Throws when the model former takes no simulation result or the file does not exist

```csharp
public static ComWrapper<ICamApiModelItem> AddSimulationResult(this ComWrapper<ICamApiModelFormerWithSimulationResult> com, string fileName, out TModelFormerSimulationResultLoad load)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithSimulationResult](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithSimulationResult.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`load` [TModelFormerSimulationResultLoad](CAMAPI.ModelFormerTypes.TModelFormerSimulationResultLoad.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithSimulationResultHelper_AsWithSimulationResult_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> AsWithSimulationResult\(ComWrapper<ICamApiModelFormer\>\)

```csharp
public static ComWrapper<ICamApiModelFormerWithSimulationResult> AsWithSimulationResult(this ComWrapper<ICamApiModelFormer> mfCom)
```

#### Parameters

`mfCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithSimulationResult](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithSimulationResult.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithSimulationResultHelper_TryAddSimulationResult_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithSimulationResult__System_String_CAMAPI_ModelFormerTypes_TModelFormerSimulationResultLoad__CAMAPI_ResultStatus_TResultStatus__"></a> TryAddSimulationResult\(ComWrapper<ICamApiModelFormerWithSimulationResult\>, string, out TModelFormerSimulationResultLoad, out TResultStatus\)

Variant of [AddSimulationResult(ComWrapper\<ICamApiModelFormerWithSimulationResult\>, string, out TModelFormerSimulationResultLoad)](CAMAPI.DotnetHelper.ModelFormerWithSimulationResultHelper.md#CAMAPI_DotnetHelper_ModelFormerWithSimulationResultHelper_AddSimulationResult_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithSimulationResult__System_String_CAMAPI_ModelFormerTypes_TModelFormerSimulationResultLoad__) that returns the raw [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md) instead of throwing

```csharp
public static ComWrapper<ICamApiModelItem> TryAddSimulationResult(this ComWrapper<ICamApiModelFormerWithSimulationResult> com, string fileName, out TModelFormerSimulationResultLoad load, out TResultStatus status)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithSimulationResult](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithSimulationResult.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`load` [TModelFormerSimulationResultLoad](CAMAPI.ModelFormerTypes.TModelFormerSimulationResultLoad.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>

