# <a id="CAMAPI_DotnetHelper_ProbingModelItemHelper"></a> Class ProbingModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiProbingModelItem](CAMAPI.ModelFormerTypes.ICamApiProbingModelItem.md).

```csharp
public static class ProbingModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ProbingModelItemHelper](CAMAPI.DotnetHelper.ProbingModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ProbingModelItemHelper_GetXMLTypeName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingModelItem__"></a> GetXMLTypeName\(ComWrapper<ICamApiProbingModelItem\>\)

Gets the XML type name of this item (e.g. "TSingleSurfProbingCycle", "TGroupProbingItem").

```csharp
public static string GetXMLTypeName(this ComWrapper<ICamApiProbingModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingModelItem](CAMAPI.ModelFormerTypes.ICamApiProbingModelItem.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

