# <a id="CAMAPI_DotnetHelper_CustomAttributesIntegerValueIndexerHelper"></a> Class CustomAttributesIntegerValueIndexerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCustomAttributesIntegerValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesIntegerValueIndexer.md)

```csharp
public static class CustomAttributesIntegerValueIndexerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CustomAttributesIntegerValueIndexerHelper](CAMAPI.DotnetHelper.CustomAttributesIntegerValueIndexerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CustomAttributesIntegerValueIndexerHelper_GetValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesIntegerValueIndexer__System_String_"></a> GetValue\(ComWrapper<ICamApiCustomAttributesIntegerValueIndexer\>, string\)

Get or set child node value as Integer by its full name (divided by dots).

```csharp
public static int GetValue(this ComWrapper<ICamApiCustomAttributesIntegerValueIndexer> indexer, string fullName)
```

#### Parameters

`indexer` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesIntegerValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesIntegerValueIndexer.md)\>

`fullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CustomAttributesIntegerValueIndexerHelper_SetValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesIntegerValueIndexer__System_String_System_Int32_"></a> SetValue\(ComWrapper<ICamApiCustomAttributesIntegerValueIndexer\>, string, int\)

Get or set child node value as Integer by its full name (divided by dots).

```csharp
public static void SetValue(this ComWrapper<ICamApiCustomAttributesIntegerValueIndexer> indexer, string fullName, int value)
```

#### Parameters

`indexer` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesIntegerValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesIntegerValueIndexer.md)\>

`fullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

