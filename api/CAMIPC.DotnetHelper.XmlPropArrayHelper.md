# <a id="CAMIPC_DotnetHelper_XmlPropArrayHelper"></a> Class XmlPropArrayHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcXmlPropArray](CAMIPC.XmlProp.ICamIpcXmlPropArray.md)

```csharp
public static class XmlPropArrayHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[XmlPropArrayHelper](CAMIPC.DotnetHelper.XmlPropArrayHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_XmlPropArrayHelper_AddItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropArray__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__"></a> AddItem\(ComWrapper<ICamIpcXmlPropArray\>, ComWrapper<ICamIpcXmlPropPointer\>\)

Append an item to the array and return its index.

```csharp
public static int AddItem(this ComWrapper<ICamIpcXmlPropArray> arrayCom, ComWrapper<ICamIpcXmlPropPointer> itemCom)
```

#### Parameters

`arrayCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropArray](CAMIPC.XmlProp.ICamIpcXmlPropArray.md)\>

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_XmlPropArrayHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropArray__"></a> Clear\(ComWrapper<ICamIpcXmlPropArray\>\)

Remove every item from the array.

```csharp
public static void Clear(this ComWrapper<ICamIpcXmlPropArray> arrayCom)
```

#### Parameters

`arrayCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropArray](CAMIPC.XmlProp.ICamIpcXmlPropArray.md)\>

### <a id="CAMIPC_DotnetHelper_XmlPropArrayHelper_CreateNewItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropArray__System_String_"></a> CreateNewItem\(ComWrapper<ICamIpcXmlPropArray\>, string\)

Create a new item of the given type, if items of this type are allowed in the array.

```csharp
public static ComWrapper<ICamIpcXmlPropPointer> CreateNewItem(this ComWrapper<ICamIpcXmlPropArray> arrayCom, string id)
```

#### Parameters

`arrayCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropArray](CAMIPC.XmlProp.ICamIpcXmlPropArray.md)\>

`id` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

### <a id="CAMIPC_DotnetHelper_XmlPropArrayHelper_Delete_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropArray__System_Int32_"></a> Delete\(ComWrapper<ICamIpcXmlPropArray\>, int\)

Delete the item at the given index.

```csharp
public static void Delete(this ComWrapper<ICamIpcXmlPropArray> arrayCom, int index)
```

#### Parameters

`arrayCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropArray](CAMIPC.XmlProp.ICamIpcXmlPropArray.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_XmlPropArrayHelper_ExtractItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropArray__System_Int32_"></a> ExtractItem\(ComWrapper<ICamIpcXmlPropArray\>, int\)

Remove the item at the given index from the array and return it.

```csharp
public static ComWrapper<ICamIpcXmlPropPointer> ExtractItem(this ComWrapper<ICamIpcXmlPropArray> arrayCom, int index)
```

#### Parameters

`arrayCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropArray](CAMIPC.XmlProp.ICamIpcXmlPropArray.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

### <a id="CAMIPC_DotnetHelper_XmlPropArrayHelper_IndexOf_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropArray__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__"></a> IndexOf\(ComWrapper<ICamIpcXmlPropArray\>, ComWrapper<ICamIpcXmlPropPointer\>\)

Index of the item in the array, or -1 when it is not there.

```csharp
public static int IndexOf(this ComWrapper<ICamIpcXmlPropArray> arrayCom, ComWrapper<ICamIpcXmlPropPointer> itemCom)
```

#### Parameters

`arrayCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropArray](CAMIPC.XmlProp.ICamIpcXmlPropArray.md)\>

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_XmlPropArrayHelper_Insert_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropArray__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropPointer__System_Int32_"></a> Insert\(ComWrapper<ICamIpcXmlPropArray\>, ComWrapper<ICamIpcXmlPropPointer\>, int\)

Insert an item at the given index, shifting subsequent elements.

```csharp
public static void Insert(this ComWrapper<ICamIpcXmlPropArray> arrayCom, ComWrapper<ICamIpcXmlPropPointer> itemCom, int index)
```

#### Parameters

`arrayCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropArray](CAMIPC.XmlProp.ICamIpcXmlPropArray.md)\>

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_XmlPropArrayHelper_InstanceId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropArray__"></a> InstanceId\(ComWrapper<ICamIpcXmlPropArray\>\)

Unique identifier of the instance, as used in IPC messages.

```csharp
public static string InstanceId(this ComWrapper<ICamIpcXmlPropArray> arrayCom)
```

#### Parameters

`arrayCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropArray](CAMIPC.XmlProp.ICamIpcXmlPropArray.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_XmlPropArrayHelper_Itm_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropArray__System_Int32_"></a> Itm\(ComWrapper<ICamIpcXmlPropArray\>, int\)

Array element by index.

```csharp
public static ComWrapper<ICamIpcXmlPropPointer> Itm(this ComWrapper<ICamIpcXmlPropArray> arrayCom, int index)
```

#### Parameters

`arrayCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropArray](CAMIPC.XmlProp.ICamIpcXmlPropArray.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)\>

### <a id="CAMIPC_DotnetHelper_XmlPropArrayHelper_SetTopItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropArray__System_Int32_"></a> SetTopItem\(ComWrapper<ICamIpcXmlPropArray\>, int\)

Set the index of the last array item.

```csharp
public static void SetTopItem(this ComWrapper<ICamIpcXmlPropArray> arrayCom, int value)
```

#### Parameters

`arrayCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropArray](CAMIPC.XmlProp.ICamIpcXmlPropArray.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_XmlPropArrayHelper_TopItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_XmlProp_ICamIpcXmlPropArray__"></a> TopItem\(ComWrapper<ICamIpcXmlPropArray\>\)

Index of the last array item.

```csharp
public static int TopItem(this ComWrapper<ICamIpcXmlPropArray> arrayCom)
```

#### Parameters

`arrayCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcXmlPropArray](CAMIPC.XmlProp.ICamIpcXmlPropArray.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

