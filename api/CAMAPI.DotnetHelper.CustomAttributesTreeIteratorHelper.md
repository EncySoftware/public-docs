# <a id="CAMAPI_DotnetHelper_CustomAttributesTreeIteratorHelper"></a> Class CustomAttributesTreeIteratorHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCustomAttributesTreeIterator](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeIterator.md)

```csharp
public static class CustomAttributesTreeIteratorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CustomAttributesTreeIteratorHelper](CAMAPI.DotnetHelper.CustomAttributesTreeIteratorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeIteratorHelper_Assign_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeIterator__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeIterator__"></a> Assign\(ComWrapper<ICamApiCustomAttributesTreeIterator\>, ComWrapper<ICamApiCustomAttributesTreeIterator\>\)

Copy state of iterator from another one.

```csharp
public static void Assign(this ComWrapper<ICamApiCustomAttributesTreeIterator> it, ComWrapper<ICamApiCustomAttributesTreeIterator> source)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeIterator](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeIterator.md)\>

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeIterator](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeIterator.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeIteratorHelper_CurrentNode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeIterator__"></a> CurrentNode\(ComWrapper<ICamApiCustomAttributesTreeIterator\>\)

Current node of iterator.

```csharp
public static ComWrapper<ICamApiCustomAttributesTreeNode> CurrentNode(this ComWrapper<ICamApiCustomAttributesTreeIterator> it)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeIterator](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeIterator.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeIteratorHelper_GetCopy_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeIterator__"></a> GetCopy\(ComWrapper<ICamApiCustomAttributesTreeIterator\>\)

Create a new copy of myself with identical state.

```csharp
public static ComWrapper<ICamApiCustomAttributesTreeIterator> GetCopy(this ComWrapper<ICamApiCustomAttributesTreeIterator> it)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeIterator](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeIterator.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeIterator](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeIterator.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeIteratorHelper_HideUndefinedNodes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeIterator__"></a> HideUndefinedNodes\(ComWrapper<ICamApiCustomAttributesTreeIterator\>\)

Skip node of attribute if it is not defined in the one of libraries attached to the application.

```csharp
public static bool HideUndefinedNodes(this ComWrapper<ICamApiCustomAttributesTreeIterator> it)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeIterator](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeIterator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeIteratorHelper_IsEqual_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeIterator__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeIterator__"></a> IsEqual\(ComWrapper<ICamApiCustomAttributesTreeIterator\>, ComWrapper<ICamApiCustomAttributesTreeIterator\>\)

Check if iterators have equal state.

```csharp
public static bool IsEqual(this ComWrapper<ICamApiCustomAttributesTreeIterator> it, ComWrapper<ICamApiCustomAttributesTreeIterator> other)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeIterator](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeIterator.md)\>

`other` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeIterator](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeIterator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeIteratorHelper_MoveToChild_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeIterator__"></a> MoveToChild\(ComWrapper<ICamApiCustomAttributesTreeIterator\>\)

Change CurrentNode to child of current node.
Returns false if no child inside and does not change current node.

```csharp
public static bool MoveToChild(this ComWrapper<ICamApiCustomAttributesTreeIterator> it)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeIterator](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeIterator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeIteratorHelper_MoveToParent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeIterator__"></a> MoveToParent\(ComWrapper<ICamApiCustomAttributesTreeIterator\>\)

Change CurrentNode to parent of current node.
Returns false if no parent above and does not change current node.

```csharp
public static bool MoveToParent(this ComWrapper<ICamApiCustomAttributesTreeIterator> it)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeIterator](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeIterator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeIteratorHelper_MoveToSibling_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeIterator__"></a> MoveToSibling\(ComWrapper<ICamApiCustomAttributesTreeIterator\>\)

Change CurrentNode to next sibling of current node.
Returns false if no sibling nodes and does not change current node.

```csharp
public static bool MoveToSibling(this ComWrapper<ICamApiCustomAttributesTreeIterator> it)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeIterator](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeIterator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeIteratorHelper_SetHideUndefinedNodes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeIterator__System_Boolean_"></a> SetHideUndefinedNodes\(ComWrapper<ICamApiCustomAttributesTreeIterator\>, bool\)

Skip node of attribute if it is not defined in the one of libraries attached to the application.

```csharp
public static void SetHideUndefinedNodes(this ComWrapper<ICamApiCustomAttributesTreeIterator> it, bool value)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeIterator](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeIterator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

