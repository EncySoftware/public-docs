# <a id="CAMAPI_DotnetHelper_ProbingModelItemIteratorHelper"></a> Class ProbingModelItemIteratorHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper functions for [ICamApiProbingModelItemIterator](CAMAPI.ModelFormerTypes.ICamApiProbingModelItemIterator.md)

```csharp
public static class ProbingModelItemIteratorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ProbingModelItemIteratorHelper](CAMAPI.DotnetHelper.ProbingModelItemIteratorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ProbingModelItemIteratorHelper_AsEnumerable_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingModelItemIterator__"></a> AsEnumerable\(ComWrapper<ICamApiProbingModelItemIterator\>\)

Enumerates all probing model items (depth-first).

```csharp
public static IEnumerable<ComWrapper<ICamApiProbingModelItem>> AsEnumerable(this ComWrapper<ICamApiProbingModelItemIterator> it)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingModelItemIterator](CAMAPI.ModelFormerTypes.ICamApiProbingModelItemIterator.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingModelItem](CAMAPI.ModelFormerTypes.ICamApiProbingModelItem.md)\>\>

