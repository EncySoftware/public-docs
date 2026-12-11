# <a id="CAMAPI_DotnetHelper_CustomAttributesTreeHelper"></a> Class CustomAttributesTreeHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCustomAttributesTree](CAMAPI.CustomAttributes.ICamApiCustomAttributesTree.md)

```csharp
public static class CustomAttributesTreeHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CustomAttributesTreeHelper](CAMAPI.DotnetHelper.CustomAttributesTreeHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeHelper_Arr_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTree__"></a> Arr\(ComWrapper<ICamApiCustomAttributesTree\>\)

Get child node as Array by its full name (divided by dots).

```csharp
public static ComWrapper<ICamApiCustomAttributesArrayValueIndexer> Arr(this ComWrapper<ICamApiCustomAttributesTree> tree)
```

#### Parameters

`tree` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTree](CAMAPI.CustomAttributes.ICamApiCustomAttributesTree.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArrayValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesArrayValueIndexer.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeHelper_AsArray_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTree__"></a> AsArray\(ComWrapper<ICamApiCustomAttributesTree\>\)

Cast of this node to array if its type is array exactly, otherwise null.

```csharp
public static ComWrapper<ICamApiCustomAttributesTreeNodesArray> AsArray(this ComWrapper<ICamApiCustomAttributesTree> tree)
```

#### Parameters

`tree` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTree](CAMAPI.CustomAttributes.ICamApiCustomAttributesTree.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNodesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNodesArray.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeHelper_Bol_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTree__"></a> Bol\(ComWrapper<ICamApiCustomAttributesTree\>\)

Get or set child node value as Boolean by its full name (divided by dots).

```csharp
public static ComWrapper<ICamApiCustomAttributesBooleanValueIndexer> Bol(this ComWrapper<ICamApiCustomAttributesTree> tree)
```

#### Parameters

`tree` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTree](CAMAPI.CustomAttributes.ICamApiCustomAttributesTree.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesBooleanValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesBooleanValueIndexer.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeHelper_ClearAllUndefinedAttributes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTree__"></a> ClearAllUndefinedAttributes\(ComWrapper<ICamApiCustomAttributesTree\>\)

Delete all attributes from the object that are not defined in any of the libraries attached to the application.
Returns true if at least one of attributes deleted, otherwise false.

```csharp
public static bool ClearAllUndefinedAttributes(this ComWrapper<ICamApiCustomAttributesTree> tree)
```

#### Parameters

`tree` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTree](CAMAPI.CustomAttributes.ICamApiCustomAttributesTree.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeHelper_CreateIterator_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTree__"></a> CreateIterator\(ComWrapper<ICamApiCustomAttributesTree\>\)

Creates new attributes tree iterator which points to root.

```csharp
public static ComWrapper<ICamApiCustomAttributesTreeIterator> CreateIterator(this ComWrapper<ICamApiCustomAttributesTree> tree)
```

#### Parameters

`tree` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTree](CAMAPI.CustomAttributes.ICamApiCustomAttributesTree.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeIterator](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeIterator.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeHelper_FindNodeByInstanceID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTree__System_Guid_System_Boolean_"></a> FindNodeByInstanceID\(ComWrapper<ICamApiCustomAttributesTree\>, Guid, bool\)

Find node by its InstanceID in tree of nodes. If Deep is true then it will search inside child nodes too.

```csharp
public static ComWrapper<ICamApiCustomAttributesTreeNode> FindNodeByInstanceID(this ComWrapper<ICamApiCustomAttributesTree> tree, Guid instanceID, bool deep)
```

#### Parameters

`tree` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTree](CAMAPI.CustomAttributes.ICamApiCustomAttributesTree.md)\>

`instanceID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`deep` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeHelper_FindNodeByName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTree__System_String_"></a> FindNodeByName\(ComWrapper<ICamApiCustomAttributesTree\>, string\)

Find node by its full name in tree of nodes (divided by dots).

```csharp
public static ComWrapper<ICamApiCustomAttributesTreeNode> FindNodeByName(this ComWrapper<ICamApiCustomAttributesTree> tree, string fullName)
```

#### Parameters

`tree` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTree](CAMAPI.CustomAttributes.ICamApiCustomAttributesTree.md)\>

`fullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeHelper_FindNodeByTypeID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTree__System_Guid_System_Boolean_"></a> FindNodeByTypeID\(ComWrapper<ICamApiCustomAttributesTree\>, Guid, bool\)

Find node by its TypeID in tree of nodes. If Deep is true then it will search inside child nodes too.

```csharp
public static ComWrapper<ICamApiCustomAttributesTreeNode> FindNodeByTypeID(this ComWrapper<ICamApiCustomAttributesTree> tree, Guid typeID, bool deep)
```

#### Parameters

`tree` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTree](CAMAPI.CustomAttributes.ICamApiCustomAttributesTree.md)\>

`typeID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`deep` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeHelper_Flt_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTree__"></a> Flt\(ComWrapper<ICamApiCustomAttributesTree\>\)

Get or set child node value as Floating point number by its full name (divided by dots).

```csharp
public static ComWrapper<ICamApiCustomAttributesFloatValueIndexer> Flt(this ComWrapper<ICamApiCustomAttributesTree> tree)
```

#### Parameters

`tree` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTree](CAMAPI.CustomAttributes.ICamApiCustomAttributesTree.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesFloatValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesFloatValueIndexer.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeHelper_HasNode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTree__System_String_"></a> HasNode\(ComWrapper<ICamApiCustomAttributesTree\>, string\)

Returns true only if there is a node with specified full name in tree of nodes (divided by dots).

```csharp
public static bool HasNode(this ComWrapper<ICamApiCustomAttributesTree> tree, string fullName)
```

#### Parameters

`tree` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTree](CAMAPI.CustomAttributes.ICamApiCustomAttributesTree.md)\>

`fullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeHelper_Int_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTree__"></a> Int\(ComWrapper<ICamApiCustomAttributesTree\>\)

Get or set child node value as Integer by its full name (divided by dots).

```csharp
public static ComWrapper<ICamApiCustomAttributesIntegerValueIndexer> Int(this ComWrapper<ICamApiCustomAttributesTree> tree)
```

#### Parameters

`tree` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTree](CAMAPI.CustomAttributes.ICamApiCustomAttributesTree.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesIntegerValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesIntegerValueIndexer.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeHelper_Root_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTree__"></a> Root\(ComWrapper<ICamApiCustomAttributesTree\>\)

Root node of the tree.

```csharp
public static ComWrapper<ICamApiCustomAttributesTreeNode> Root(this ComWrapper<ICamApiCustomAttributesTree> tree)
```

#### Parameters

`tree` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTree](CAMAPI.CustomAttributes.ICamApiCustomAttributesTree.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeHelper_Str_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTree__"></a> Str\(ComWrapper<ICamApiCustomAttributesTree\>\)

Get or set child node value as String by its full name (divided by dots).

```csharp
public static ComWrapper<ICamApiCustomAttributesStringValueIndexer> Str(this ComWrapper<ICamApiCustomAttributesTree> tree)
```

#### Parameters

`tree` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTree](CAMAPI.CustomAttributes.ICamApiCustomAttributesTree.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesStringValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesStringValueIndexer.md)\>

