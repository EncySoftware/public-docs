# <a id="CAMAPI_DotnetHelper_GeometryTreeNodeIteratorHelper"></a> Class GeometryTreeNodeIteratorHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper functions for [ICAMAPIGeometryTreeNodeIterator](CAMAPI.GeomModel.ICAMAPIGeometryTreeNodeIterator.md)

```csharp
public static class GeometryTreeNodeIteratorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[GeometryTreeNodeIteratorHelper](CAMAPI.DotnetHelper.GeometryTreeNodeIteratorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeIteratorHelper_AsEnumerable_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNodeIterator__"></a> AsEnumerable\(ComWrapper<ICAMAPIGeometryTreeNodeIterator\>\)

List all nodes in geometry tree, depth first

```csharp
public static IEnumerable<ComWrapper<ICAMAPIGeometryTreeNode>> AsEnumerable(this ComWrapper<ICAMAPIGeometryTreeNodeIterator> it)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNodeIterator](CAMAPI.GeomModel.ICAMAPIGeometryTreeNodeIterator.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>\>

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeIteratorHelper_Current_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNodeIterator__"></a> Current\(ComWrapper<ICAMAPIGeometryTreeNodeIterator\>\)

Get current geometry tree node

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> Current(this ComWrapper<ICAMAPIGeometryTreeNodeIterator> iteratorCom)
```

#### Parameters

`iteratorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNodeIterator](CAMAPI.GeomModel.ICAMAPIGeometryTreeNodeIterator.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeIteratorHelper_MoveToChild_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNodeIterator__"></a> MoveToChild\(ComWrapper<ICAMAPIGeometryTreeNodeIterator\>\)

Get next geometry tree node in depth-first order

```csharp
public static bool MoveToChild(this ComWrapper<ICAMAPIGeometryTreeNodeIterator> iteratorCom)
```

#### Parameters

`iteratorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNodeIterator](CAMAPI.GeomModel.ICAMAPIGeometryTreeNodeIterator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeIteratorHelper_MoveToParent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNodeIterator__"></a> MoveToParent\(ComWrapper<ICAMAPIGeometryTreeNodeIterator\>\)

Get parent geometry tree node

```csharp
public static bool MoveToParent(this ComWrapper<ICAMAPIGeometryTreeNodeIterator> iteratorCom)
```

#### Parameters

`iteratorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNodeIterator](CAMAPI.GeomModel.ICAMAPIGeometryTreeNodeIterator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeIteratorHelper_MoveToSibling_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNodeIterator__"></a> MoveToSibling\(ComWrapper<ICAMAPIGeometryTreeNodeIterator\>\)

Get next geometry tree node in breadth-first order

```csharp
public static bool MoveToSibling(this ComWrapper<ICAMAPIGeometryTreeNodeIterator> iteratorCom)
```

#### Parameters

`iteratorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNodeIterator](CAMAPI.GeomModel.ICAMAPIGeometryTreeNodeIterator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GeometryTreeNodeIteratorHelper_Reset_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNodeIterator__"></a> Reset\(ComWrapper<ICAMAPIGeometryTreeNodeIterator\>\)

Reset iterator to the root of geometry tree

```csharp
public static void Reset(this ComWrapper<ICAMAPIGeometryTreeNodeIterator> iteratorCom)
```

#### Parameters

`iteratorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNodeIterator](CAMAPI.GeomModel.ICAMAPIGeometryTreeNodeIterator.md)\>

