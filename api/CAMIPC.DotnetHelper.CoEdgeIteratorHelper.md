# <a id="CAMIPC_DotnetHelper_CoEdgeIteratorHelper"></a> Class CoEdgeIteratorHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcCoEdgeIterator](CAMIPC.SurfaceTypes.ICamIpcCoEdgeIterator.md)

```csharp
public static class CoEdgeIteratorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CoEdgeIteratorHelper](CAMIPC.DotnetHelper.CoEdgeIteratorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_CoEdgeIteratorHelper_AsEnumerable_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcCoEdgeIterator__"></a> AsEnumerable\(ComWrapper<ICamIpcCoEdgeIterator\>\)

List all co-edges of the loop

```csharp
public static IEnumerable<ComWrapper<ICamIpcCoEdge>> AsEnumerable(this ComWrapper<ICamIpcCoEdgeIterator> it)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCoEdgeIterator](CAMIPC.SurfaceTypes.ICamIpcCoEdgeIterator.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCoEdge](CAMIPC.SurfaceTypes.ICamIpcCoEdge.md)\>\>

