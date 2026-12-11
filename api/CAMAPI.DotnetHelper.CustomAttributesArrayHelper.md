# <a id="CAMAPI_DotnetHelper_CustomAttributesArrayHelper"></a> Class CustomAttributesArrayHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)

```csharp
public static class CustomAttributesArrayHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CustomAttributesArrayHelper](CAMAPI.DotnetHelper.CustomAttributesArrayHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CustomAttributesArrayHelper_AddItemAt_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesArray__System_Guid_System_Guid_System_Int32_"></a> AddItemAt\(ComWrapper<ICamApiCustomAttributesArray\>, Guid, Guid, int\)

Add atribute to the array at the end.

```csharp
public static int AddItemAt(this ComWrapper<ICamApiCustomAttributesArray> arr, Guid instanceID, Guid typeID, int atIndex)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

COM wrapper.

`instanceID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

ID of item instance to add.

`typeID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

ID of item type.

`atIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Desired index in array. '-1' means the end.

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

Resulting item index. '-1' if no item added.

### <a id="CAMAPI_DotnetHelper_CustomAttributesArrayHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesArray__"></a> Count\(ComWrapper<ICamApiCustomAttributesArray\>\)

Count of attributes in the array.

```csharp
public static int Count(this ComWrapper<ICamApiCustomAttributesArray> arr)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CustomAttributesArrayHelper_DefaultAttributeType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesArray__"></a> DefaultAttributeType\(ComWrapper<ICamApiCustomAttributesArray\>\)

If defined non empty DefaultAttributeType then the user can change count of items inside array in window, otherwise not.
An attribute of this type will be created.

```csharp
public static ComWrapper<ICamApiCustomAttribute> DefaultAttributeType(this ComWrapper<ICamApiCustomAttributesArray> arr)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesArrayHelper_DefaultTypeID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesArray__"></a> DefaultTypeID\(ComWrapper<ICamApiCustomAttributesArray\>\)

If defined non empty DefaultTypeID (or DefaultAttributeType) then the user can change count of items inside array in window, otherwise not.
An attribute of this type will be created.

```csharp
public static Guid DefaultTypeID(this ComWrapper<ICamApiCustomAttributesArray> arr)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributesArrayHelper_Description_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesArray__"></a> Description\(ComWrapper<ICamApiCustomAttributesArray\>\)

Detailed description of attribute visible for user.

```csharp
public static string Description(this ComWrapper<ICamApiCustomAttributesArray> arr)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributesArrayHelper_IndexOfInstanceID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesArray__System_Guid_"></a> IndexOfInstanceID\(ComWrapper<ICamApiCustomAttributesArray\>, Guid\)

Returns an index of the item inside this array by its InstanceID. Result is -1 if no such item inside.

```csharp
public static int IndexOfInstanceID(this ComWrapper<ICamApiCustomAttributesArray> arr, Guid instanceID)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

`instanceID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CustomAttributesArrayHelper_IndexOfTypeID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesArray__System_Guid_"></a> IndexOfTypeID\(ComWrapper<ICamApiCustomAttributesArray\>, Guid\)

Returns an index of the item inside this array by its TypeID. Result is -1 if no such item inside.

```csharp
public static int IndexOfTypeID(this ComWrapper<ICamApiCustomAttributesArray> arr, Guid typeID)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

`typeID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CustomAttributesArrayHelper_InstanceID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesArray__"></a> InstanceID\(ComWrapper<ICamApiCustomAttributesArray\>\)

Unique identifier of the attribute in the object's attributes collection.

```csharp
public static Guid InstanceID(this ComWrapper<ICamApiCustomAttributesArray> arr)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributesArrayHelper_IsUntyped_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesArray__"></a> IsUntyped\(ComWrapper<ICamApiCustomAttributesArray\>\)

The value is True only if the attribute is explicitly created as untyped (without declaration in any library).

```csharp
public static bool IsUntyped(this ComWrapper<ICamApiCustomAttributesArray> arr)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributesArrayHelper_ItemInstanceID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesArray__System_Int32_"></a> ItemInstanceID\(ComWrapper<ICamApiCustomAttributesArray\>, int\)

Get or set child attribute by index in array (0..Count-1). For types it should be TypeID, for instances - InstanceID.

```csharp
public static Guid ItemInstanceID(this ComWrapper<ICamApiCustomAttributesArray> arr, int index)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributesArrayHelper_ItemTypeID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesArray__System_Int32_"></a> ItemTypeID\(ComWrapper<ICamApiCustomAttributesArray\>, int\)

Get or set child attribute by index in array (0..Count-1). For types it should be TypeID, for instances - InstanceID.

```csharp
public static Guid ItemTypeID(this ComWrapper<ICamApiCustomAttributesArray> arr, int index)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributesArrayHelper_MoveItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesArray__System_Int32_System_Int32_"></a> MoveItem\(ComWrapper<ICamApiCustomAttributesArray\>, int, int\)

Move atribute from one position to another inside the array.

```csharp
public static bool MoveItem(this ComWrapper<ICamApiCustomAttributesArray> arr, int fromIndex, int toIndex)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

`fromIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`toIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributesArrayHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesArray__"></a> Name\(ComWrapper<ICamApiCustomAttributesArray\>\)

Name of attribute visible for user.

```csharp
public static string Name(this ComWrapper<ICamApiCustomAttributesArray> arr)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributesArrayHelper_ParentInstanceID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesArray__"></a> ParentInstanceID\(ComWrapper<ICamApiCustomAttributesArray\>\)

Unique identifier of the attribute's parent in the object's attributes collection.

```csharp
public static Guid ParentInstanceID(this ComWrapper<ICamApiCustomAttributesArray> arr)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributesArrayHelper_RemoveItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesArray__System_Int32_"></a> RemoveItem\(ComWrapper<ICamApiCustomAttributesArray\>, int\)

Remove atribute from the array.

```csharp
public static bool RemoveItem(this ComWrapper<ICamApiCustomAttributesArray> arr, int index)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributesArrayHelper_SetDefaultAttributeType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesArray__CAMAPI_CustomAttributes_ICamApiCustomAttribute_"></a> SetDefaultAttributeType\(ComWrapper<ICamApiCustomAttributesArray\>, ICamApiCustomAttribute\)

If defined non empty DefaultAttributeType then the user can change count of items inside array in window, otherwise not.
An attribute of this type will be created.

```csharp
public static void SetDefaultAttributeType(this ComWrapper<ICamApiCustomAttributesArray> arr, ICamApiCustomAttribute value)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

`value` [ICamApiCustomAttribute](CAMAPI.CustomAttributes.ICamApiCustomAttribute.md)

### <a id="CAMAPI_DotnetHelper_CustomAttributesArrayHelper_SetDescription_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesArray__System_String_"></a> SetDescription\(ComWrapper<ICamApiCustomAttributesArray\>, string\)

Detailed description of attribute visible for user.

```csharp
public static void SetDescription(this ComWrapper<ICamApiCustomAttributesArray> arr, string value)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributesArrayHelper_SetName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesArray__System_String_"></a> SetName\(ComWrapper<ICamApiCustomAttributesArray\>, string\)

Name of attribute visible for user.

```csharp
public static void SetName(this ComWrapper<ICamApiCustomAttributesArray> arr, string value)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributesArrayHelper_SetTransparent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesArray__System_Boolean_"></a> SetTransparent\(ComWrapper<ICamApiCustomAttributesArray\>, bool\)

If transparent is False then the category itself will be invisible, but children attributes will be shown at parent level directly.

```csharp
public static void SetTransparent(this ComWrapper<ICamApiCustomAttributesArray> arr, bool value)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributesArrayHelper_SetTypeCategoryID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesArray__System_Guid_"></a> SetTypeCategoryID\(ComWrapper<ICamApiCustomAttributesArray\>, Guid\)

TypeID of parent category inside which the attribute should appear.

```csharp
public static void SetTypeCategoryID(this ComWrapper<ICamApiCustomAttributesArray> arr, Guid value)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

`value` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributesArrayHelper_Transparent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesArray__"></a> Transparent\(ComWrapper<ICamApiCustomAttributesArray\>\)

If transparent is False then the category itself will be invisible, but children attributes will be shown at parent level directly.

```csharp
public static bool Transparent(this ComWrapper<ICamApiCustomAttributesArray> arr)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributesArrayHelper_TypeCategoryID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesArray__"></a> TypeCategoryID\(ComWrapper<ICamApiCustomAttributesArray\>\)

TypeID of parent category inside which the attribute should appear.

```csharp
public static Guid TypeCategoryID(this ComWrapper<ICamApiCustomAttributesArray> arr)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributesArrayHelper_TypeID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesArray__"></a> TypeID\(ComWrapper<ICamApiCustomAttributesArray\>\)

Unique identifier of the attribute in a library of attributes.

```csharp
public static Guid TypeID(this ComWrapper<ICamApiCustomAttributesArray> arr)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributesArrayHelper_ValueType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesArray__"></a> ValueType\(ComWrapper<ICamApiCustomAttributesArray\>\)

Type of value the attribute has.

```csharp
public static TCustomAttributeValueType ValueType(this ComWrapper<ICamApiCustomAttributesArray> arr)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesArray.md)\>

#### Returns

 [TCustomAttributeValueType](CAMAPI.CustomAttributes.TCustomAttributeValueType.md)

