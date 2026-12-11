# <a id="CAMIPC_DotnetHelper_ProbingTemplateHelper"></a> Class ProbingTemplateHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcProbingTemplate](CAMIPC.ModelFormerTypes.ICamIpcProbingTemplate.md) and [ICamIpcProbingTemplateLibrary](CAMIPC.ModelFormerTypes.ICamIpcProbingTemplateLibrary.md).

```csharp
public static class ProbingTemplateHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ProbingTemplateHelper](CAMIPC.DotnetHelper.ProbingTemplateHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ProbingTemplateHelper_GetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingTemplate__"></a> GetCaption\(ComWrapper<ICamIpcProbingTemplate\>\)

Gets the display caption of the template.

```csharp
public static string GetCaption(this ComWrapper<ICamIpcProbingTemplate> templateCom)
```

#### Parameters

`templateCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingTemplate](CAMIPC.ModelFormerTypes.ICamIpcProbingTemplate.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ProbingTemplateHelper_GetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingTemplateLibrary__"></a> GetCaption\(ComWrapper<ICamIpcProbingTemplateLibrary\>\)

Gets the display caption of the library.

```csharp
public static string GetCaption(this ComWrapper<ICamIpcProbingTemplateLibrary> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingTemplateLibrary](CAMIPC.ModelFormerTypes.ICamIpcProbingTemplateLibrary.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ProbingTemplateHelper_GetTemplate_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingTemplateLibrary__System_Int32_"></a> GetTemplate\(ComWrapper<ICamIpcProbingTemplateLibrary\>, int\)

Returns the template at the given zero-based flat index, or null if out of range.

```csharp
public static ComWrapper<ICamIpcProbingTemplate>? GetTemplate(this ComWrapper<ICamIpcProbingTemplateLibrary> libCom, int index)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingTemplateLibrary](CAMIPC.ModelFormerTypes.ICamIpcProbingTemplateLibrary.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingTemplate](CAMIPC.ModelFormerTypes.ICamIpcProbingTemplate.md)\>?

### <a id="CAMIPC_DotnetHelper_ProbingTemplateHelper_GetTemplateCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingTemplateLibrary__"></a> GetTemplateCount\(ComWrapper<ICamIpcProbingTemplateLibrary\>\)

Gets the total number of templates in the library.

```csharp
public static int GetTemplateCount(this ComWrapper<ICamIpcProbingTemplateLibrary> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingTemplateLibrary](CAMIPC.ModelFormerTypes.ICamIpcProbingTemplateLibrary.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingTemplateHelper_GetTemplateFileName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingTemplate__"></a> GetTemplateFileName\(ComWrapper<ICamIpcProbingTemplate\>\)

Gets the internal template XML file path (used for AddCycleByTemplate).

```csharp
public static string GetTemplateFileName(this ComWrapper<ICamIpcProbingTemplate> templateCom)
```

#### Parameters

`templateCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingTemplate](CAMIPC.ModelFormerTypes.ICamIpcProbingTemplate.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

