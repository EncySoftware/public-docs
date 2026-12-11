# <a id="CAMAPI_DotnetHelper_CoEdgeIteratorHelper"></a> Class CoEdgeIteratorHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper functions for [ICamApiCoEdgeIterator](CAMAPI.SurfaceTypes.ICamApiCoEdgeIterator.md)

```csharp
public static class CoEdgeIteratorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CoEdgeIteratorHelper](CAMAPI.DotnetHelper.CoEdgeIteratorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CoEdgeIteratorHelper_AsEnumerable_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiCoEdgeIterator__"></a> AsEnumerable\(ComWrapper<ICamApiCoEdgeIterator\>\)

List all co-edges of the loop

```csharp
public static IEnumerable<ComWrapper<ICamApiCoEdge>> AsEnumerable(this ComWrapper<ICamApiCoEdgeIterator> it)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoEdgeIterator](CAMAPI.SurfaceTypes.ICamApiCoEdgeIterator.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCoEdge](CAMAPI.SurfaceTypes.ICamApiCoEdge.md)\>\>

