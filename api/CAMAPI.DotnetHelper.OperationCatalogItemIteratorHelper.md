# <a id="CAMAPI_DotnetHelper_OperationCatalogItemIteratorHelper"></a> Class OperationCatalogItemIteratorHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper functions for [ICamApiOperationCatalogItemIterator](CAMAPI.Technologist.ICamApiOperationCatalogItemIterator.md)

```csharp
public static class OperationCatalogItemIteratorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[OperationCatalogItemIteratorHelper](CAMAPI.DotnetHelper.OperationCatalogItemIteratorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_OperationCatalogItemIteratorHelper_AsEnumerable_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiOperationCatalogItemIterator__"></a> AsEnumerable\(ComWrapper<ICamApiOperationCatalogItemIterator\>\)

List all items of the operation catalog

```csharp
public static IEnumerable<ComWrapper<ICamApiOperationCatalogItem>> AsEnumerable(this ComWrapper<ICamApiOperationCatalogItemIterator> it)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogItemIterator](CAMAPI.Technologist.ICamApiOperationCatalogItemIterator.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogItem](CAMAPI.Technologist.ICamApiOperationCatalogItem.md)\>\>

