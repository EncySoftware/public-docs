# <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodesArrayHelper"></a> Class CustomAttributesTreeNodesArrayHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCustomAttributesTreeNodesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNodesArray.md)

```csharp
public static class CustomAttributesTreeNodesArrayHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CustomAttributesTreeNodesArrayHelper](CAMAPI.DotnetHelper.CustomAttributesTreeNodesArrayHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodesArrayHelper_AddNewItemOfTypeID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNodesArray__System_Guid_System_Int32_"></a> AddNewItemOfTypeID\(ComWrapper<ICamApiCustomAttributesTreeNodesArray\>, Guid, int\)

Add new atribute of the given type ID to the array at specified index.

```csharp
public static int AddNewItemOfTypeID(this ComWrapper<ICamApiCustomAttributesTreeNodesArray> arr, Guid typeID, int insertAtIndex)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNodesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNodesArray.md)\>

COM wrapper.

`typeID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

Type ID of the attribute to add.

`insertAtIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Index of desired position, '-1' means the end.

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

Resulting item index. '-1' if no item added.

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodesArrayHelper_AddNewItemOfTypeName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNodesArray__System_String_System_Int32_"></a> AddNewItemOfTypeName\(ComWrapper<ICamApiCustomAttributesTreeNodesArray\>, string, int\)

Add new atribute of the given type name to the array at specified index.

```csharp
public static int AddNewItemOfTypeName(this ComWrapper<ICamApiCustomAttributesTreeNodesArray> arr, string typeName, int insertAtIndex)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNodesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNodesArray.md)\>

COM wrapper.

`typeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

Type name of the attribute to add.

`insertAtIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Index of desired position, '-1' means the end.

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

Resulting item index. '-1' if no item added.

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodesArrayHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNodesArray__"></a> Count\(ComWrapper<ICamApiCustomAttributesTreeNodesArray\>\)

Count of nodes inside the array.

```csharp
public static int Count(this ComWrapper<ICamApiCustomAttributesTreeNodesArray> arr)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNodesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNodesArray.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodesArrayHelper_DefaultTypeID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNodesArray__"></a> DefaultTypeID\(ComWrapper<ICamApiCustomAttributesTreeNodesArray\>\)

If defined non empty DefaultTypeID then the user can change count of items inside array in window, otherwise not.

```csharp
public static Guid DefaultTypeID(this ComWrapper<ICamApiCustomAttributesTreeNodesArray> arr)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNodesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNodesArray.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodesArrayHelper_IndexOfInstanceID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNodesArray__System_Guid_"></a> IndexOfInstanceID\(ComWrapper<ICamApiCustomAttributesTreeNodesArray\>, Guid\)

Returns an index of the item inside this array by its InstanceID. Result is -1 if no such item inside.

```csharp
public static int IndexOfInstanceID(this ComWrapper<ICamApiCustomAttributesTreeNodesArray> arr, Guid instanceID)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNodesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNodesArray.md)\>

`instanceID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodesArrayHelper_IndexOfTypeID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNodesArray__System_Guid_"></a> IndexOfTypeID\(ComWrapper<ICamApiCustomAttributesTreeNodesArray\>, Guid\)

Returns an index of the item inside this array by its TypeID. Result is -1 if no such item inside.

```csharp
public static int IndexOfTypeID(this ComWrapper<ICamApiCustomAttributesTreeNodesArray> arr, Guid typeID)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNodesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNodesArray.md)\>

`typeID` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodesArrayHelper_Item_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNodesArray__System_Int32_"></a> Item\(ComWrapper<ICamApiCustomAttributesTreeNodesArray\>, int\)

Get item of the array by index (0..Count-1).

```csharp
public static ComWrapper<ICamApiCustomAttributesTreeNode> Item(this ComWrapper<ICamApiCustomAttributesTreeNodesArray> arr, int index)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNodesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNodesArray.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNode](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodesArrayHelper_MoveItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNodesArray__System_Int32_System_Int32_"></a> MoveItem\(ComWrapper<ICamApiCustomAttributesTreeNodesArray\>, int, int\)

Move atribute from one position to another inside the array.

```csharp
public static bool MoveItem(this ComWrapper<ICamApiCustomAttributesTreeNodesArray> arr, int fromIndex, int toIndex)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNodesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNodesArray.md)\>

`fromIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`toIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodesArrayHelper_RemoveItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNodesArray__System_Int32_"></a> RemoveItem\(ComWrapper<ICamApiCustomAttributesTreeNodesArray\>, int\)

Remove atribute at index from the array.

```csharp
public static bool RemoveItem(this ComWrapper<ICamApiCustomAttributesTreeNodesArray> arr, int index)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNodesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNodesArray.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_CustomAttributesTreeNodesArrayHelper_SetCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributesTreeNodesArray__System_Int32_"></a> SetCount\(ComWrapper<ICamApiCustomAttributesTreeNodesArray\>, int\)

Count of nodes inside the array.

```csharp
public static void SetCount(this ComWrapper<ICamApiCustomAttributesTreeNodesArray> arr, int value)
```

#### Parameters

`arr` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesTreeNodesArray](CAMAPI.CustomAttributes.ICamApiCustomAttributesTreeNodesArray.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

