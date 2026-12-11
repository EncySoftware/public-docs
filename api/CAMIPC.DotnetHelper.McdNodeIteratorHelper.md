# <a id="CAMIPC_DotnetHelper_McdNodeIteratorHelper"></a> Class McdNodeIteratorHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcMcdNodeIterator](CAMIPC.TechOperation.ICamIpcMcdNodeIterator.md)

```csharp
public static class McdNodeIteratorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[McdNodeIteratorHelper](CAMIPC.DotnetHelper.McdNodeIteratorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_McdNodeIteratorHelper_AsEnumerable_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcMcdNodeIterator__"></a> AsEnumerable\(ComWrapper<ICamIpcMcdNodeIterator\>\)

Enumerate all nodes in the MCD tree in depth-first order.

```csharp
public static IEnumerable<ComWrapper<ICamIpcMcdNode>> AsEnumerable(this ComWrapper<ICamIpcMcdNodeIterator> it)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMcdNodeIterator](CAMIPC.TechOperation.ICamIpcMcdNodeIterator.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMcdNode](CAMIPC.TechOperation.ICamIpcMcdNode.md)\>\>

### <a id="CAMIPC_DotnetHelper_McdNodeIteratorHelper_Current_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcMcdNodeIterator__"></a> Current\(ComWrapper<ICamIpcMcdNodeIterator\>\)

Get the node the iterator currently points at.

```csharp
public static ComWrapper<ICamIpcMcdNode> Current(this ComWrapper<ICamIpcMcdNodeIterator> iteratorCom)
```

#### Parameters

`iteratorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMcdNodeIterator](CAMIPC.TechOperation.ICamIpcMcdNodeIterator.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMcdNode](CAMIPC.TechOperation.ICamIpcMcdNode.md)\>

### <a id="CAMIPC_DotnetHelper_McdNodeIteratorHelper_MoveToChild_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcMcdNodeIterator__"></a> MoveToChild\(ComWrapper<ICamIpcMcdNodeIterator\>\)

Move to the first child of the current node.

```csharp
public static bool MoveToChild(this ComWrapper<ICamIpcMcdNodeIterator> iteratorCom)
```

#### Parameters

`iteratorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMcdNodeIterator](CAMIPC.TechOperation.ICamIpcMcdNodeIterator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_McdNodeIteratorHelper_MoveToParent_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcMcdNodeIterator__"></a> MoveToParent\(ComWrapper<ICamIpcMcdNodeIterator\>\)

Move to the parent of the current node.

```csharp
public static bool MoveToParent(this ComWrapper<ICamIpcMcdNodeIterator> iteratorCom)
```

#### Parameters

`iteratorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMcdNodeIterator](CAMIPC.TechOperation.ICamIpcMcdNodeIterator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_McdNodeIteratorHelper_MoveToSibling_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcMcdNodeIterator__"></a> MoveToSibling\(ComWrapper<ICamIpcMcdNodeIterator\>\)

Move to the next sibling of the current node.

```csharp
public static bool MoveToSibling(this ComWrapper<ICamIpcMcdNodeIterator> iteratorCom)
```

#### Parameters

`iteratorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMcdNodeIterator](CAMIPC.TechOperation.ICamIpcMcdNodeIterator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_McdNodeIteratorHelper_Reset_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcMcdNodeIterator__"></a> Reset\(ComWrapper<ICamIpcMcdNodeIterator\>\)

Reset the iterator back to the root of the tree.

```csharp
public static void Reset(this ComWrapper<ICamIpcMcdNodeIterator> iteratorCom)
```

#### Parameters

`iteratorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMcdNodeIterator](CAMIPC.TechOperation.ICamIpcMcdNodeIterator.md)\>

