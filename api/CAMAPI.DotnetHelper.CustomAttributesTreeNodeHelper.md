# <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper"></a> Class CustomAttributesTreeNodeHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)

```csharp
public static class CustomAttributesTreeNodeHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CustomAttributesTreeNodeHelper](CAMAPI.DotnetHelper.CustomAttributesTreeNodeHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_Arr_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__"></a> Arr\(ComWrapper<ICamApiCustomAttributesTreeNode\>\)

Get child node as Array by its full name (divided by dots).

```csharp
public static ComWrapper<ICamApiCustomAttributesArrayValueIndexer> Arr(this ComWrapper<ICamApiCustomAttributesTreeNode> node)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArrayValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesArrayValueIndexer.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_AsArray_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__"></a> AsArray\(ComWrapper<ICamApiCustomAttributesTreeNode\>\)

Cast of this node to array if its type is array exactly, otherwise null.

```csharp
public static ComWrapper<ICamApiCustomAttributesTreeNodesArray> AsArray(this ComWrapper<ICamApiCustomAttributesTreeNode> node)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNodesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNodesArray.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_Attribute_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__"></a> Attribute\(ComWrapper<ICamApiCustomAttributesTreeNode\>\)

Attribute of the node.

```csharp
public static ComWrapper<ICamApiCustomAttribute> Attribute(this ComWrapper<ICamApiCustomAttributesTreeNode> node)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_Bol_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__"></a> Bol\(ComWrapper<ICamApiCustomAttributesTreeNode\>\)

Get or set child node value as Boolean by its full name (divided by dots).

```csharp
public static ComWrapper<ICamApiCustomAttributesBooleanValueIndexer> Bol(this ComWrapper<ICamApiCustomAttributesTreeNode> node)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesBooleanValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesBooleanValueIndexer.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_Child_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__"></a> Child\(ComWrapper<ICamApiCustomAttributesTreeNode\>\)

First child node for this node.

```csharp
public static ComWrapper<ICamApiCustomAttributesTreeNode> Child(this ComWrapper<ICamApiCustomAttributesTreeNode> node)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_CreateUntypedArrayChild_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__System_String_"></a> CreateUntypedArrayChild\(ComWrapper<ICamApiCustomAttributesTreeNode\>, string\)

Creates child instance array attribute that does not have any corresponding type attribute in the libraries.

```csharp
public static ComWrapper<ICamApiCustomAttributesArray> CreateUntypedArrayChild(this ComWrapper<ICamApiCustomAttributesTreeNode> node, string attributeName)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

`attributeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_CreateUntypedBooleanChild_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__System_String_"></a> CreateUntypedBooleanChild\(ComWrapper<ICamApiCustomAttributesTreeNode\>, string\)

Creates child instance attribute with boolean value that does not have any corresponding type attribute in the libraries.

```csharp
public static ComWrapper<ICamApiBooleanCustomAttribute> CreateUntypedBooleanChild(this ComWrapper<ICamApiCustomAttributesTreeNode> node, string attributeName)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

`attributeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBooleanCustomAttribute](CAMAPI.CustomAttributes.ICamApiBooleanCustomAttribute.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_CreateUntypedCategoryChild_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__System_String_"></a> CreateUntypedCategoryChild\(ComWrapper<ICamApiCustomAttributesTreeNode\>, string\)

Creates child instance category attribute that does not have any corresponding type attribute in the libraries.

```csharp
public static ComWrapper<ICamApiCustomAttributeCategory> CreateUntypedCategoryChild(this ComWrapper<ICamApiCustomAttributesTreeNode> node, string attributeName)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

`attributeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeCategory](CAMAPI.CustomAttributes.ICamApiCustomAttributeCategory.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_CreateUntypedChild_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__System_String_System_String_"></a> CreateUntypedChild\(ComWrapper<ICamApiCustomAttributesTreeNode\>, string, string\)

Creates child instance attribute that does not have any corresponding type attribute in the libraries.

```csharp
public static ComWrapper<ICamApiCustomAttribute> CreateUntypedChild(this ComWrapper<ICamApiCustomAttributesTreeNode> node, string className, string attributeName)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

`className` [string](https://learn.microsoft.com/dotnet/api/system.string)

`attributeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_CreateUntypedFloatChild_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__System_String_"></a> CreateUntypedFloatChild\(ComWrapper<ICamApiCustomAttributesTreeNode\>, string\)

Creates child instance attribute with floating number value that does not have any corresponding type attribute in the libraries.

```csharp
public static ComWrapper<ICamApiFloatCustomAttribute> CreateUntypedFloatChild(this ComWrapper<ICamApiCustomAttributesTreeNode> node, string attributeName)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

`attributeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_CreateUntypedIntegerChild_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__System_String_"></a> CreateUntypedIntegerChild\(ComWrapper<ICamApiCustomAttributesTreeNode\>, string\)

Creates child instance attribute with integer number value that does not have any corresponding type attribute in the libraries.

```csharp
public static ComWrapper<ICamApiIntegerCustomAttribute> CreateUntypedIntegerChild(this ComWrapper<ICamApiCustomAttributesTreeNode> node, string attributeName)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

`attributeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_CreateUntypedStringChild_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__System_String_"></a> CreateUntypedStringChild\(ComWrapper<ICamApiCustomAttributesTreeNode\>, string\)

Creates child instance attribute with string value that does not have any corresponding type attribute in the libraries.

```csharp
public static ComWrapper<ICamApiStringCustomAttribute> CreateUntypedStringChild(this ComWrapper<ICamApiCustomAttributesTreeNode> node, string attributeName)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

`attributeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_FindChild_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__System_String_"></a> FindChild\(ComWrapper<ICamApiCustomAttributesTreeNode\>, string\)

Find child node by its full name in tree of nodes (divided by dots).

```csharp
public static ComWrapper<ICamApiCustomAttributesTreeNode> FindChild(this ComWrapper<ICamApiCustomAttributesTreeNode> node, string fullName)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

`fullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_FindChildByInstanceID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__System_Guid_System_Boolean_"></a> FindChildByInstanceID\(ComWrapper<ICamApiCustomAttributesTreeNode\>, Guid, bool\)

Find child node by its InstanceID in tree of nodes. If Deep is true then it will search inside child nodes too.

```csharp
public static ComWrapper<ICamApiCustomAttributesTreeNode> FindChildByInstanceID(this ComWrapper<ICamApiCustomAttributesTreeNode> node, Guid instanceID, bool deep)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

`instanceID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`deep` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_FindChildByTypeID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__System_Guid_System_Boolean_"></a> FindChildByTypeID\(ComWrapper<ICamApiCustomAttributesTreeNode\>, Guid, bool\)

Find child node by its TypeID in tree of nodes. If Deep is true then it will search inside child nodes too.

```csharp
public static ComWrapper<ICamApiCustomAttributesTreeNode> FindChildByTypeID(this ComWrapper<ICamApiCustomAttributesTreeNode> node, Guid typeID, bool deep)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

`typeID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`deep` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_Flt_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__"></a> Flt\(ComWrapper<ICamApiCustomAttributesTreeNode\>\)

Get or set child node value as Floating point number by its full name (divided by dots).

```csharp
public static ComWrapper<ICamApiCustomAttributesFloatValueIndexer> Flt(this ComWrapper<ICamApiCustomAttributesTreeNode> node)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesFloatValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesFloatValueIndexer.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_FullName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__"></a> FullName\(ComWrapper<ICamApiCustomAttributesTreeNode\>\)

Full name of the node inside tree divided by dots.

```csharp
public static string FullName(this ComWrapper<ICamApiCustomAttributesTreeNode> node)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_HasChild_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__System_String_"></a> HasChild\(ComWrapper<ICamApiCustomAttributesTreeNode\>, string\)

Returns true only if there is a child node with specified full name in tree of nodes (divided by dots).

```csharp
public static bool HasChild(this ComWrapper<ICamApiCustomAttributesTreeNode> node, string fullName)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

`fullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_InstanceID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__"></a> InstanceID\(ComWrapper<ICamApiCustomAttributesTreeNode\>\)

Unique identifier of the attribute in the object's attributes collection.

```csharp
public static Guid InstanceID(this ComWrapper<ICamApiCustomAttributesTreeNode> node)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_Int_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__"></a> Int\(ComWrapper<ICamApiCustomAttributesTreeNode\>\)

Get or set child node value as Integer by its full name (divided by dots).

```csharp
public static ComWrapper<ICamApiCustomAttributesIntegerValueIndexer> Int(this ComWrapper<ICamApiCustomAttributesTreeNode> node)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesIntegerValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesIntegerValueIndexer.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_IsUndefined_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__"></a> IsUndefined\(ComWrapper<ICamApiCustomAttributesTreeNode\>\)

The value is True only if the attribute is not defined in any of the libraries connected to the application,
but it was not explicitly created as untyped.

```csharp
public static bool IsUndefined(this ComWrapper<ICamApiCustomAttributesTreeNode> node)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_IsUntyped_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__"></a> IsUntyped\(ComWrapper<ICamApiCustomAttributesTreeNode\>\)

The value is True only if the attribute is explicitly created as untyped (without declaration in any library).

```csharp
public static bool IsUntyped(this ComWrapper<ICamApiCustomAttributesTreeNode> node)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__"></a> Name\(ComWrapper<ICamApiCustomAttributesTreeNode\>\)

Name of attribute inside the node.

```csharp
public static string Name(this ComWrapper<ICamApiCustomAttributesTreeNode> node)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_NodeID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__"></a> NodeID\(ComWrapper<ICamApiCustomAttributesTreeNode\>\)

Unique ID of node.

```csharp
public static Guid NodeID(this ComWrapper<ICamApiCustomAttributesTreeNode> node)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_Parent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__"></a> Parent\(ComWrapper<ICamApiCustomAttributesTreeNode\>\)

Parent node for this node.

```csharp
public static ComWrapper<ICamApiCustomAttributesTreeNode> Parent(this ComWrapper<ICamApiCustomAttributesTreeNode> node)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_SetValueAsBoolean_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__System_Boolean_"></a> SetValueAsBoolean\(ComWrapper<ICamApiCustomAttributesTreeNode\>, bool\)

Value of the attribute as boolean if it has value.

```csharp
public static void SetValueAsBoolean(this ComWrapper<ICamApiCustomAttributesTreeNode> node, bool value)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_SetValueAsDouble_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__System_Double_"></a> SetValueAsDouble\(ComWrapper<ICamApiCustomAttributesTreeNode\>, double\)

Value of the attribute as floating point number if it has value.

```csharp
public static void SetValueAsDouble(this ComWrapper<ICamApiCustomAttributesTreeNode> node, double value)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_SetValueAsInteger_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__System_Int32_"></a> SetValueAsInteger\(ComWrapper<ICamApiCustomAttributesTreeNode\>, int\)

Value of the attribute as integer number if it has value.

```csharp
public static void SetValueAsInteger(this ComWrapper<ICamApiCustomAttributesTreeNode> node, int value)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_SetValueAsString_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__System_String_"></a> SetValueAsString\(ComWrapper<ICamApiCustomAttributesTreeNode\>, string\)

Value of the attribute as string if it has value.

```csharp
public static void SetValueAsString(this ComWrapper<ICamApiCustomAttributesTreeNode> node, string value)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_Sibling_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__"></a> Sibling\(ComWrapper<ICamApiCustomAttributesTreeNode\>\)

Next sibling node for this node.

```csharp
public static ComWrapper<ICamApiCustomAttributesTreeNode> Sibling(this ComWrapper<ICamApiCustomAttributesTreeNode> node)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_Str_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__"></a> Str\(ComWrapper<ICamApiCustomAttributesTreeNode\>\)

Get or set child node value as String by its full name (divided by dots).

```csharp
public static ComWrapper<ICamApiCustomAttributesStringValueIndexer> Str(this ComWrapper<ICamApiCustomAttributesTreeNode> node)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesStringValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesStringValueIndexer.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_Tree_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__"></a> Tree\(ComWrapper<ICamApiCustomAttributesTreeNode\>\)

Owning tree of the node.

```csharp
public static ComWrapper<ICamApiCustomAttributesTree> Tree(this ComWrapper<ICamApiCustomAttributesTreeNode> node)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTree](CAMAPI.CustomAttributes.ICamApiCustomAttributesTree.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_TypeID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__"></a> TypeID\(ComWrapper<ICamApiCustomAttributesTreeNode\>\)

Unique identifier of the attribute in a library of attributes.

```csharp
public static Guid TypeID(this ComWrapper<ICamApiCustomAttributesTreeNode> node)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_ValueAsBoolean_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__"></a> ValueAsBoolean\(ComWrapper<ICamApiCustomAttributesTreeNode\>\)

Value of the attribute as boolean if it has value.

```csharp
public static bool ValueAsBoolean(this ComWrapper<ICamApiCustomAttributesTreeNode> node)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_ValueAsDouble_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__"></a> ValueAsDouble\(ComWrapper<ICamApiCustomAttributesTreeNode\>\)

Value of the attribute as floating point number if it has value.

```csharp
public static double ValueAsDouble(this ComWrapper<ICamApiCustomAttributesTreeNode> node)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_ValueAsInteger_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__"></a> ValueAsInteger\(ComWrapper<ICamApiCustomAttributesTreeNode\>\)

Value of the attribute as integer number if it has value.

```csharp
public static int ValueAsInteger(this ComWrapper<ICamApiCustomAttributesTreeNode> node)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_ValueAsString_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__"></a> ValueAsString\(ComWrapper<ICamApiCustomAttributesTreeNode\>\)

Value of the attribute as string if it has value.

```csharp
public static string ValueAsString(this ComWrapper<ICamApiCustomAttributesTreeNode> node)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodeHelper_ValueType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode__"></a> ValueType\(ComWrapper<ICamApiCustomAttributesTreeNode\>\)

Type of value the attribute has.

```csharp
public static TCustomAttributeValueType ValueType(this ComWrapper<ICamApiCustomAttributesTreeNode> node)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

#### Returns

 [TCustomAttributeValueType](CAMAPI.CustomAttributes.TCustomAttributeValueType.md)

