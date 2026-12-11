# <a id="CAMAPI_DotnetHelper_TechOperationIteratorHelper"></a> Class TechOperationIteratorHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper functions for [ICamApiTechOperationIterator](CAMAPI.TechOperation.ICamApiTechOperationIterator.md)

```csharp
public static class TechOperationIteratorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[TechOperationIteratorHelper](CAMAPI.DotnetHelper.TechOperationIteratorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_TechOperationIteratorHelper_AsEnumerable_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperationIterator__"></a> AsEnumerable\(ComWrapper<ICamApiTechOperationIterator\>\)

List all tech operations in technology

```csharp
public static IEnumerable<ComWrapper<ICamApiTechOperation>> AsEnumerable(this ComWrapper<ICamApiTechOperationIterator> it)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperationIterator](CAMAPI.TechOperation.ICamApiTechOperationIterator.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>\>

