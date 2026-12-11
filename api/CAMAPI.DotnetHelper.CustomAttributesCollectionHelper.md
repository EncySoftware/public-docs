# <a id="CAMAPI_DotnetHelper_CustomAttributesCollectionHelper"></a> Class CustomAttributesCollectionHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCustomAttributesCollection](CAMAPI.CustomAttributes.ICamApiCustomAttributesCollection.md)

```csharp
public static class CustomAttributesCollectionHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CustomAttributesCollectionHelper](CAMAPI.DotnetHelper.CustomAttributesCollectionHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CustomAttributesCollectionHelper_AddAttribute_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesCollection__CAMAPI_CustomAttributes_ICamApiCustomAttribute_"></a> AddAttribute\(ComWrapper<ICamApiCustomAttributesCollection\>, ICamApiCustomAttribute\)

Add attribute to the collection.

```csharp
public static int AddAttribute(this ComWrapper<ICamApiCustomAttributesCollection> collection, ICamApiCustomAttribute attribute)
```

#### Parameters

`collection` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesCollection](CAMAPI.CustomAttributes.ICamApiCustomAttributesCollection.md)\>

`attribute` [ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CustomAttributesCollectionHelper_Attribute_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesCollection__System_Int32_"></a> Attribute\(ComWrapper<ICamApiCustomAttributesCollection\>, int\)

Get attribute by index.

```csharp
public static ComWrapper<ICamApiCustomAttribute> Attribute(this ComWrapper<ICamApiCustomAttributesCollection> collection, int index)
```

#### Parameters

`collection` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesCollection](CAMAPI.CustomAttributes.ICamApiCustomAttributesCollection.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesCollectionHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesCollection__"></a> Count\(ComWrapper<ICamApiCustomAttributesCollection\>\)

Count of attributes inside collection.

```csharp
public static int Count(this ComWrapper<ICamApiCustomAttributesCollection> collection)
```

#### Parameters

`collection` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesCollection](CAMAPI.CustomAttributes.ICamApiCustomAttributesCollection.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CustomAttributesCollectionHelper_IndexOfAttributeID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesCollection__System_Guid_"></a> IndexOfAttributeID\(ComWrapper<ICamApiCustomAttributesCollection\>, Guid\)

Get attribute index by ID.

```csharp
public static int IndexOfAttributeID(this ComWrapper<ICamApiCustomAttributesCollection> collection, Guid attributeID)
```

#### Parameters

`collection` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesCollection](CAMAPI.CustomAttributes.ICamApiCustomAttributesCollection.md)\>

`attributeID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CustomAttributesCollectionHelper_IndexOfAttributeTypeID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesCollection__System_Guid_"></a> IndexOfAttributeTypeID\(ComWrapper<ICamApiCustomAttributesCollection\>, Guid\)

Get attribute index by typeID.

```csharp
public static int IndexOfAttributeTypeID(this ComWrapper<ICamApiCustomAttributesCollection> collection, Guid typeID)
```

#### Parameters

`collection` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesCollection](CAMAPI.CustomAttributes.ICamApiCustomAttributesCollection.md)\>

`typeID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CustomAttributesCollectionHelper_RemoveAttribute_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesCollection__System_Int32_"></a> RemoveAttribute\(ComWrapper<ICamApiCustomAttributesCollection\>, int\)

Remove attribute from the collection.

```csharp
public static void RemoveAttribute(this ComWrapper<ICamApiCustomAttributesCollection> collection, int index)
```

#### Parameters

`collection` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesCollection](CAMAPI.CustomAttributes.ICamApiCustomAttributesCollection.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

