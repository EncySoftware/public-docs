# <a id="CAMAPI_DotnetHelper_CustomAttributesStringValueIndexerHelper"></a> Class CustomAttributesStringValueIndexerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCustomAttributesStringValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesStringValueIndexer.md)

```csharp
public static class CustomAttributesStringValueIndexerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CustomAttributesStringValueIndexerHelper](CAMAPI.DotnetHelper.CustomAttributesStringValueIndexerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CustomAttributesStringValueIndexerHelper_GetValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesStringValueIndexer__System_String_"></a> GetValue\(ComWrapper<ICamApiCustomAttributesStringValueIndexer\>, string\)

Get or set child node value as String by its full name (divided by dots).

```csharp
public static string GetValue(this ComWrapper<ICamApiCustomAttributesStringValueIndexer> indexer, string fullName)
```

#### Parameters

`indexer` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesStringValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesStringValueIndexer.md)\>

`fullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributesStringValueIndexerHelper_SetValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesStringValueIndexer__System_String_System_String_"></a> SetValue\(ComWrapper<ICamApiCustomAttributesStringValueIndexer\>, string, string\)

Get or set child node value as String by its full name (divided by dots).

```csharp
public static void SetValue(this ComWrapper<ICamApiCustomAttributesStringValueIndexer> indexer, string fullName, string value)
```

#### Parameters

`indexer` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesStringValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesStringValueIndexer.md)\>

`fullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

