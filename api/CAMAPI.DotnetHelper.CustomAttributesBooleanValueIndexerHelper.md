# <a id="CAMAPI_DotnetHelper_CustomAttributesBooleanValueIndexerHelper"></a> Class CustomAttributesBooleanValueIndexerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCustomAttributesBooleanValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesBooleanValueIndexer.md)

```csharp
public static class CustomAttributesBooleanValueIndexerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CustomAttributesBooleanValueIndexerHelper](CAMAPI.DotnetHelper.CustomAttributesBooleanValueIndexerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CustomAttributesBooleanValueIndexerHelper_GetValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesBooleanValueIndexer__System_String_"></a> GetValue\(ComWrapper<ICamApiCustomAttributesBooleanValueIndexer\>, string\)

Get or set child node value as Boolean by its full name (divided by dots).

```csharp
public static bool GetValue(this ComWrapper<ICamApiCustomAttributesBooleanValueIndexer> indexer, string fullName)
```

#### Parameters

`indexer` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesBooleanValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesBooleanValueIndexer.md)\>

`fullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributesBooleanValueIndexerHelper_SetValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesBooleanValueIndexer__System_String_System_Boolean_"></a> SetValue\(ComWrapper<ICamApiCustomAttributesBooleanValueIndexer\>, string, bool\)

Get or set child node value as Boolean by its full name (divided by dots).

```csharp
public static void SetValue(this ComWrapper<ICamApiCustomAttributesBooleanValueIndexer> indexer, string fullName, bool value)
```

#### Parameters

`indexer` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesBooleanValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesBooleanValueIndexer.md)\>

`fullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

