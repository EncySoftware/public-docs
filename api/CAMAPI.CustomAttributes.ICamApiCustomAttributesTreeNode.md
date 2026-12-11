# <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode"></a> Interface ICamApiCustomAttributesTreeNode

Namespace: [CAMAPI.CustomAttributes](CAMAPI.CustomAttributes.md)  
Assembly: CAMAPI.CustomAttributes.dll  

```csharp
[Guid("A4036FC3-D90F-4B95-93D9-7E6228381296")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiCustomAttributesTreeNode
```

## Properties

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_Arr"></a> Arr

```csharp
ICamApiCustomAttributesArrayValueIndexer Arr { get; }
```

#### Property Value

 [ICamApiCustomAttributesArrayValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesArrayValueIndexer.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_AsArray"></a> AsArray

```csharp
ICamApiCustomAttributesTreeNodesArray AsArray { get; }
```

#### Property Value

 [ICamApiCustomAttributesTreeNodesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNodesArray.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_Attribute"></a> Attribute

```csharp
ICamApiCustomAttribute Attribute { get; }
```

#### Property Value

 [ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_Bol"></a> Bol

```csharp
ICamApiCustomAttributesBooleanValueIndexer Bol { get; }
```

#### Property Value

 [ICamApiCustomAttributesBooleanValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesBooleanValueIndexer.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_Child"></a> Child

```csharp
ICamApiCustomAttributesTreeNode Child { get; }
```

#### Property Value

 [ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_Flt"></a> Flt

```csharp
ICamApiCustomAttributesFloatValueIndexer Flt { get; }
```

#### Property Value

 [ICamApiCustomAttributesFloatValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesFloatValueIndexer.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_FullName"></a> FullName

```csharp
string FullName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_InstanceID"></a> InstanceID

```csharp
Guid InstanceID { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_Int"></a> Int

```csharp
ICamApiCustomAttributesIntegerValueIndexer Int { get; }
```

#### Property Value

 [ICamApiCustomAttributesIntegerValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesIntegerValueIndexer.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_IsUndefined"></a> IsUndefined

```csharp
bool IsUndefined { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_IsUntyped"></a> IsUntyped

```csharp
bool IsUntyped { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_Name"></a> Name

```csharp
string Name { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_NodeID"></a> NodeID

```csharp
Guid NodeID { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_Parent"></a> Parent

```csharp
ICamApiCustomAttributesTreeNode Parent { get; }
```

#### Property Value

 [ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_Sibling"></a> Sibling

```csharp
ICamApiCustomAttributesTreeNode Sibling { get; }
```

#### Property Value

 [ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_Str"></a> Str

```csharp
ICamApiCustomAttributesStringValueIndexer Str { get; }
```

#### Property Value

 [ICamApiCustomAttributesStringValueIndexer](CAMAPI.CustomAttributes.ICamApiCustomAttributesStringValueIndexer.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_Tree"></a> Tree

```csharp
ICamApiCustomAttributesTree Tree { get; }
```

#### Property Value

 [ICamApiCustomAttributesTree](CAMAPI.CustomAttributes.ICamApiCustomAttributesTree.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_TypeID"></a> TypeID

```csharp
Guid TypeID { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_ValueAsBoolean"></a> ValueAsBoolean

```csharp
bool ValueAsBoolean { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_ValueAsDouble"></a> ValueAsDouble

```csharp
double ValueAsDouble { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_ValueAsInteger"></a> ValueAsInteger

```csharp
int ValueAsInteger { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_ValueAsString"></a> ValueAsString

```csharp
string ValueAsString { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_ValueType"></a> ValueType

```csharp
TCustomAttributeValueType ValueType { get; }
```

#### Property Value

 [TCustomAttributeValueType](CAMAPI.CustomAttributes.TCustomAttributeValueType.md)

## Methods

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_CreateUntypedArrayChild_System_String_"></a> CreateUntypedArrayChild\(string\)

```csharp
ICamApiCustomAttributesArray CreateUntypedArrayChild(string AttributeName)
```

#### Parameters

`AttributeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_CreateUntypedBooleanChild_System_String_"></a> CreateUntypedBooleanChild\(string\)

```csharp
ICamApiBooleanCustomAttribute CreateUntypedBooleanChild(string AttributeName)
```

#### Parameters

`AttributeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiBooleanCustomAttribute](CAMAPI.CustomAttributes.ICamApiBooleanCustomAttribute.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_CreateUntypedCategoryChild_System_String_"></a> CreateUntypedCategoryChild\(string\)

```csharp
ICamApiCustomAttributeCategory CreateUntypedCategoryChild(string AttributeName)
```

#### Parameters

`AttributeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiCustomAttributeCategory](CAMAPI.CustomAttributes.ICamApiCustomAttributeCategory.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_CreateUntypedChild_System_String_System_String_"></a> CreateUntypedChild\(string, string\)

```csharp
ICamApiCustomAttribute CreateUntypedChild(string ClassName, string AttributeName)
```

#### Parameters

`ClassName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AttributeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_CreateUntypedFloatChild_System_String_"></a> CreateUntypedFloatChild\(string\)

```csharp
ICamApiFloatCustomAttribute CreateUntypedFloatChild(string AttributeName)
```

#### Parameters

`AttributeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiFloatCustomAttribute](CAMAPI.CustomAttributes.ICamApiFloatCustomAttribute.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_CreateUntypedIntegerChild_System_String_"></a> CreateUntypedIntegerChild\(string\)

```csharp
ICamApiIntegerCustomAttribute CreateUntypedIntegerChild(string AttributeName)
```

#### Parameters

`AttributeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiIntegerCustomAttribute](CAMAPI.CustomAttributes.ICamApiIntegerCustomAttribute.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_CreateUntypedStringChild_System_String_"></a> CreateUntypedStringChild\(string\)

```csharp
ICamApiStringCustomAttribute CreateUntypedStringChild(string AttributeName)
```

#### Parameters

`AttributeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiStringCustomAttribute](CAMAPI.CustomAttributes.ICamApiStringCustomAttribute.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_FindChild_System_String_"></a> FindChild\(string\)

```csharp
ICamApiCustomAttributesTreeNode FindChild(string FullName)
```

#### Parameters

`FullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_FindChildByInstanceID_System_Guid_System_Boolean_"></a> FindChildByInstanceID\(Guid, bool\)

```csharp
ICamApiCustomAttributesTreeNode FindChildByInstanceID(Guid InstanceID, bool Deep)
```

#### Parameters

`InstanceID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`Deep` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_FindChildByTypeID_System_Guid_System_Boolean_"></a> FindChildByTypeID\(Guid, bool\)

```csharp
ICamApiCustomAttributesTreeNode FindChildByTypeID(Guid TypeID, bool Deep)
```

#### Parameters

`TypeID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`Deep` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)

### <a id="CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_HasChild_System_String_"></a> HasChild\(string\)

```csharp
bool HasChild(string FullName)
```

#### Parameters

`FullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

