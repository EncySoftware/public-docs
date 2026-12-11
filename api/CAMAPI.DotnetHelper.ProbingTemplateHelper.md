# <a id="CAMAPI_DotnetHelper_ProbingTemplateHelper"></a> Class ProbingTemplateHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiProbingTemplate](CAMAPI.ModelFormerTypes.ICamApiProbingTemplate.md) and [ICamApiProbingTemplateLibrary](CAMAPI.ModelFormerTypes.ICamApiProbingTemplateLibrary.md).

```csharp
public static class ProbingTemplateHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ProbingTemplateHelper](CAMAPI.DotnetHelper.ProbingTemplateHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ProbingTemplateHelper_GetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingTemplate__"></a> GetCaption\(ComWrapper<ICamApiProbingTemplate\>\)

Gets the display caption of the template.

```csharp
public static string GetCaption(this ComWrapper<ICamApiProbingTemplate> templateCom)
```

#### Parameters

`templateCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingTemplate](CAMAPI.ModelFormerTypes.ICamApiProbingTemplate.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ProbingTemplateHelper_GetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingTemplateLibrary__"></a> GetCaption\(ComWrapper<ICamApiProbingTemplateLibrary\>\)

Gets the display caption of the library.

```csharp
public static string GetCaption(this ComWrapper<ICamApiProbingTemplateLibrary> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingTemplateLibrary](CAMAPI.ModelFormerTypes.ICamApiProbingTemplateLibrary.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ProbingTemplateHelper_GetTemplate_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingTemplateLibrary__System_Int32_"></a> GetTemplate\(ComWrapper<ICamApiProbingTemplateLibrary\>, int\)

Returns the template at the given zero-based flat index, or null if out of range.

```csharp
public static ComWrapper<ICamApiProbingTemplate>? GetTemplate(this ComWrapper<ICamApiProbingTemplateLibrary> libCom, int index)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingTemplateLibrary](CAMAPI.ModelFormerTypes.ICamApiProbingTemplateLibrary.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingTemplate](CAMAPI.ModelFormerTypes.ICamApiProbingTemplate.md)\>?

### <a id="CAMAPI_DotnetHelper_ProbingTemplateHelper_GetTemplateCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingTemplateLibrary__"></a> GetTemplateCount\(ComWrapper<ICamApiProbingTemplateLibrary\>\)

Gets the total number of templates in the library (all groups included).

```csharp
public static int GetTemplateCount(this ComWrapper<ICamApiProbingTemplateLibrary> libCom)
```

#### Parameters

`libCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingTemplateLibrary](CAMAPI.ModelFormerTypes.ICamApiProbingTemplateLibrary.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingTemplateHelper_GetTemplateFileName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingTemplate__"></a> GetTemplateFileName\(ComWrapper<ICamApiProbingTemplate\>\)

Gets the internal template XML file path (used for AddCycleByTemplate).

```csharp
public static string GetTemplateFileName(this ComWrapper<ICamApiProbingTemplate> templateCom)
```

#### Parameters

`templateCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingTemplate](CAMAPI.ModelFormerTypes.ICamApiProbingTemplate.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

