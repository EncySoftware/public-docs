# <a id="CAMAPI_DotnetHelper_McdNodeIteratorHelper"></a> Class McdNodeIteratorHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMcdNodeIterator](CAMAPI.TechOperation.ICamApiMcdNodeIterator.md)

```csharp
public static class McdNodeIteratorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[McdNodeIteratorHelper](CAMAPI.DotnetHelper.McdNodeIteratorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_McdNodeIteratorHelper_AsEnumerable_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiMcdNodeIterator__"></a> AsEnumerable\(ComWrapper<ICamApiMcdNodeIterator\>\)

Enumerate all nodes in the MCD tree in depth-first order.

```csharp
public static IEnumerable<ComWrapper<ICamApiMcdNode>> AsEnumerable(this ComWrapper<ICamApiMcdNodeIterator> it)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMcdNodeIterator](CAMAPI.TechOperation.ICamApiMcdNodeIterator.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMcdNode](CAMAPI.TechOperation.ICamApiMcdNode.md)\>\>

### <a id="CAMAPI_DotnetHelper_McdNodeIteratorHelper_Current_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiMcdNodeIterator__"></a> Current\(ComWrapper<ICamApiMcdNodeIterator\>\)

Get the node the iterator currently points at.

```csharp
public static ComWrapper<ICamApiMcdNode> Current(this ComWrapper<ICamApiMcdNodeIterator> iteratorCom)
```

#### Parameters

`iteratorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMcdNodeIterator](CAMAPI.TechOperation.ICamApiMcdNodeIterator.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMcdNode](CAMAPI.TechOperation.ICamApiMcdNode.md)\>

### <a id="CAMAPI_DotnetHelper_McdNodeIteratorHelper_MoveToChild_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiMcdNodeIterator__"></a> MoveToChild\(ComWrapper<ICamApiMcdNodeIterator\>\)

Move to the first child of the current node.

```csharp
public static bool MoveToChild(this ComWrapper<ICamApiMcdNodeIterator> iteratorCom)
```

#### Parameters

`iteratorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMcdNodeIterator](CAMAPI.TechOperation.ICamApiMcdNodeIterator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_McdNodeIteratorHelper_MoveToParent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiMcdNodeIterator__"></a> MoveToParent\(ComWrapper<ICamApiMcdNodeIterator\>\)

Move to the parent of the current node.

```csharp
public static bool MoveToParent(this ComWrapper<ICamApiMcdNodeIterator> iteratorCom)
```

#### Parameters

`iteratorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMcdNodeIterator](CAMAPI.TechOperation.ICamApiMcdNodeIterator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_McdNodeIteratorHelper_MoveToSibling_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiMcdNodeIterator__"></a> MoveToSibling\(ComWrapper<ICamApiMcdNodeIterator\>\)

Move to the next sibling of the current node.

```csharp
public static bool MoveToSibling(this ComWrapper<ICamApiMcdNodeIterator> iteratorCom)
```

#### Parameters

`iteratorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMcdNodeIterator](CAMAPI.TechOperation.ICamApiMcdNodeIterator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_McdNodeIteratorHelper_Reset_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiMcdNodeIterator__"></a> Reset\(ComWrapper<ICamApiMcdNodeIterator\>\)

Reset the iterator back to the root of the tree.

```csharp
public static void Reset(this ComWrapper<ICamApiMcdNodeIterator> iteratorCom)
```

#### Parameters

`iteratorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMcdNodeIterator](CAMAPI.TechOperation.ICamApiMcdNodeIterator.md)\>

