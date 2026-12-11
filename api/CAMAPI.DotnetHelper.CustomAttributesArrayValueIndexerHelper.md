# <a id="CAMAPI_DotnetHelper_CustomAttributesArrayValueIndexerHelper"></a> Class CustomAttributesArrayValueIndexerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCustomAttributesArrayValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesArrayValueIndexer.md)

```csharp
public static class CustomAttributesArrayValueIndexerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CustomAttributesArrayValueIndexerHelper](CAMAPI.DotnetHelper.CustomAttributesArrayValueIndexerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CustomAttributesArrayValueIndexerHelper_GetValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesArrayValueIndexer__System_String_"></a> GetValue\(ComWrapper<ICamApiCustomAttributesArrayValueIndexer\>, string\)

Get child node as Array by its full name (divided by dots).

```csharp
public static ComWrapper<ICamApiCustomAttributesTreeNodesArray> GetValue(this ComWrapper<ICamApiCustomAttributesArrayValueIndexer> indexer, string fullName)
```

#### Parameters

`indexer` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArrayValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesArrayValueIndexer.md)\>

`fullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNodesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNodesArray.md)\>

