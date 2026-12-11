# <a id="CAMAPI_DotnetHelper_ObjectWithAttributesHelper"></a> Class ObjectWithAttributesHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiObjectWithAttributes](CAMAPI.CustomAttributes.ICamApiObjectWithAttributes.md)

```csharp
public static class ObjectWithAttributesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ObjectWithAttributesHelper](CAMAPI.DotnetHelper.ObjectWithAttributesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ObjectWithAttributesHelper_Attributes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiObjectWithAttributes__"></a> Attributes\(ComWrapper<ICamApiObjectWithAttributes\>\)

A tree of the object's attributes.

```csharp
public static ComWrapper<ICamApiCustomAttributesTree> Attributes(this ComWrapper<ICamApiObjectWithAttributes> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiObjectWithAttributes](CAMAPI.CustomAttributes.ICamApiObjectWithAttributes.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTree](CAMAPI.CustomAttributes.ICamApiCustomAttributesTree.md)\>

### <a id="CAMAPI_DotnetHelper_ObjectWithAttributesHelper_AttributesManager_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiObjectWithAttributes__"></a> AttributesManager\(ComWrapper<ICamApiObjectWithAttributes\>\)

A tree of the object's attributes.

```csharp
public static ComWrapper<ICamApiCustomAttributesManager> AttributesManager(this ComWrapper<ICamApiObjectWithAttributes> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiObjectWithAttributes](CAMAPI.CustomAttributes.ICamApiObjectWithAttributes.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesManager](CAMAPI.CustomAttributes.ICamApiCustomAttributesManager.md)\>

### <a id="CAMAPI_DotnetHelper_ObjectWithAttributesHelper_OnAttributeValueChanged_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiObjectWithAttributes__CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNode_"></a> OnAttributeValueChanged\(ComWrapper<ICamApiObjectWithAttributes\>, ICamApiCustomAttributesTreeNode\)

Event raised after attribute value change.

```csharp
public static void OnAttributeValueChanged(this ComWrapper<ICamApiObjectWithAttributes> attr, ICamApiCustomAttributesTreeNode node)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiObjectWithAttributes](CAMAPI.CustomAttributes.ICamApiObjectWithAttributes.md)\>

`node` [ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)

### <a id="CAMAPI_DotnetHelper_ObjectWithAttributesHelper_TypeCategories_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiObjectWithAttributes__System_Int32_"></a> TypeCategories\(ComWrapper<ICamApiObjectWithAttributes\>, int\)

List of categories (their IDs) to which this object belongs.

```csharp
public static Guid TypeCategories(this ComWrapper<ICamApiObjectWithAttributes> attr, int index)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiObjectWithAttributes](CAMAPI.CustomAttributes.ICamApiObjectWithAttributes.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_ObjectWithAttributesHelper_TypeCategoriesCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiObjectWithAttributes__"></a> TypeCategoriesCount\(ComWrapper<ICamApiObjectWithAttributes\>\)

Count of categories to which this object belongs.

```csharp
public static int TypeCategoriesCount(this ComWrapper<ICamApiObjectWithAttributes> attr)
```

#### Parameters

`attr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiObjectWithAttributes](CAMAPI.CustomAttributes.ICamApiObjectWithAttributes.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

