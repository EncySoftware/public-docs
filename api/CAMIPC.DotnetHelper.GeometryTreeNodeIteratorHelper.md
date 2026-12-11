# <a id="CAMIPC_DotnetHelper_GeometryTreeNodeIteratorHelper"></a> Class GeometryTreeNodeIteratorHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcGeometryTreeNodeIterator](CAMIPC.GeomModel.ICamIpcGeometryTreeNodeIterator.md)

```csharp
public static class GeometryTreeNodeIteratorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[GeometryTreeNodeIteratorHelper](CAMIPC.DotnetHelper.GeometryTreeNodeIteratorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_GeometryTreeNodeIteratorHelper_AsEnumerable_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryTreeNodeIterator__"></a> AsEnumerable\(ComWrapper<ICamIpcGeometryTreeNodeIterator\>\)

List all nodes in geometry tree, depth first

```csharp
public static IEnumerable<ComWrapper<ICamIpcGeometryTreeNode>> AsEnumerable(this ComWrapper<ICamIpcGeometryTreeNodeIterator> it)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNodeIterator](CAMIPC.GeomModel.ICamIpcGeometryTreeNodeIterator.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>\>

