# <a id="CAMAPI_DotnetHelper_CustomAttributesFloatValueIndexerHelper"></a> Class CustomAttributesFloatValueIndexerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCustomAttributesFloatValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesFloatValueIndexer.md)

```csharp
public static class CustomAttributesFloatValueIndexerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CustomAttributesFloatValueIndexerHelper](CAMAPI.DotnetHelper.CustomAttributesFloatValueIndexerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CustomAttributesFloatValueIndexerHelper_GetValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesFloatValueIndexer__System_String_"></a> GetValue\(ComWrapper<ICamApiCustomAttributesFloatValueIndexer\>, string\)

Get or set child node value as Floating point number by its full name (divided by dots).

```csharp
public static double GetValue(this ComWrapper<ICamApiCustomAttributesFloatValueIndexer> indexer, string fullName)
```

#### Parameters

`indexer` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesFloatValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesFloatValueIndexer.md)\>

`fullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CustomAttributesFloatValueIndexerHelper_SetValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesFloatValueIndexer__System_String_System_Double_"></a> SetValue\(ComWrapper<ICamApiCustomAttributesFloatValueIndexer\>, string, double\)

Get or set child node value as Floating point number by its full name (divided by dots).

```csharp
public static void SetValue(this ComWrapper<ICamApiCustomAttributesFloatValueIndexer> indexer, string fullName, double value)
```

#### Parameters

`indexer` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesFloatValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesFloatValueIndexer.md)\>

`fullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

