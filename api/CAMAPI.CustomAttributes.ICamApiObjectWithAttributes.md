# <a id="CAMAPI_CustomAttributes_ICamApiObjectWithAttributes"></a> Interface ICamApiObjectWithAttributes

Namespace: [CAMAPI.CustomAttributes](CAMAPI.CustomAttributes.md)  
Assembly: CAMAPI.CustomAttributes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("5EABF132-3673-401A-9068-29913670885B")]
public interface ICamApiObjectWithAttributes
```

## Properties

### <a id="CAMAPI_CustomAttributes_ICamApiObjectWithAttributes_Attributes"></a> Attributes

```csharp
ICamApiCustomAttributesTree Attributes { get; }
```

#### Property Value

 [ICamApiCustomAttributesTree](CAMAPI.CustomAttributes.ICamApiCustomAttributesTree.md)

### <a id="CAMAPI_CustomAttributes_ICamApiObjectWithAttributes_AttributesManager"></a> AttributesManager

```csharp
ICamApiCustomAttributesManager AttributesManager { get; }
```

#### Property Value

 [ICamApiCustomAttributesManager](CAMAPI.CustomAttributes.ICamApiCustomAttributesManager.md)

### <a id="CAMAPI_CustomAttributes_ICamApiObjectWithAttributes_AttributesPropStorage"></a> AttributesPropStorage

```csharp
object AttributesPropStorage { get; }
```

#### Property Value

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="CAMAPI_CustomAttributes_ICamApiObjectWithAttributes_TypeCategories_System_Int32_"></a> TypeCategories\[int\]

```csharp
Guid TypeCategories[int Index] { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_CustomAttributes_ICamApiObjectWithAttributes_TypeCategoriesCount"></a> TypeCategoriesCount

```csharp
int TypeCategoriesCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_CustomAttributes_ICamApiObjectWithAttributes_OnAttributeValueChanged_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_"></a> OnAttributeValueChanged\(ICamApiCustomAttributesTreeNode\)

```csharp
void OnAttributeValueChanged(ICamApiCustomAttributesTreeNode node)
```

#### Parameters

`node` [ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)

