# <a id="CAMIPC_DotnetHelper_OperationCatalogItemIteratorHelper"></a> Class OperationCatalogItemIteratorHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcOperationCatalogItemIterator](CAMIPC.Technologist.ICamIpcOperationCatalogItemIterator.md)

```csharp
public static class OperationCatalogItemIteratorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[OperationCatalogItemIteratorHelper](CAMIPC.DotnetHelper.OperationCatalogItemIteratorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_OperationCatalogItemIteratorHelper_AsEnumerable_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcOperationCatalogItemIterator__"></a> AsEnumerable\(ComWrapper<ICamIpcOperationCatalogItemIterator\>\)

List all items of the operation catalog

```csharp
public static IEnumerable<ComWrapper<ICamIpcOperationCatalogItem>> AsEnumerable(this ComWrapper<ICamIpcOperationCatalogItemIterator> it)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogItemIterator](CAMIPC.Technologist.ICamIpcOperationCatalogItemIterator.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogItem](CAMIPC.Technologist.ICamIpcOperationCatalogItem.md)\>\>

