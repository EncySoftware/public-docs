# <a id="CAMAPI_DotnetHelper_ModelFormerSupportedItemsHelper"></a> Class ModelFormerSupportedItemsHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelFormerSupportedItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerSupportedItems.md)

```csharp
public static class ModelFormerSupportedItemsHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerSupportedItemsHelper](CAMAPI.DotnetHelper.ModelFormerSupportedItemsHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelFormerSupportedItemsHelper_AddItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems__System_String_System_Guid_System_String_System_String_System_String_System_String_System_Boolean_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> AddItem\(ComWrapper<ICamApiModelFormerSupportedItems\>, string, Guid, string, string, string, string, bool, ComWrapper<IST\_XMLPropPointer\>\)

```csharp
public static int AddItem(this ComWrapper<ICamApiModelFormerSupportedItems> supportedItemsCom, string itemId, Guid itemType, string itemTypeName, string itemCaption, string itemHint, string itemIconFile, bool allowDoubleItems, ComWrapper<IST_XMLPropPointer> itemXmlProp)
```

#### Parameters

`supportedItemsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerSupportedItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerSupportedItems.md)\>

`itemId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`itemType` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`itemTypeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`itemCaption` [string](https://learn.microsoft.com/dotnet/api/system.string)

`itemHint` [string](https://learn.microsoft.com/dotnet/api/system.string)

`itemIconFile` [string](https://learn.microsoft.com/dotnet/api/system.string)

`allowDoubleItems` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`itemXmlProp` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ModelFormerSupportedItemsHelper_AllowDoubleItems_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems__System_Int32_"></a> AllowDoubleItems\(ComWrapper<ICamApiModelFormerSupportedItems\>, int\)

```csharp
public static bool AllowDoubleItems(this ComWrapper<ICamApiModelFormerSupportedItems> supportedItemsCom, int index)
```

#### Parameters

`supportedItemsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerSupportedItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerSupportedItems.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ModelFormerSupportedItemsHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems__"></a> Clear\(ComWrapper<ICamApiModelFormerSupportedItems\>\)

```csharp
public static void Clear(this ComWrapper<ICamApiModelFormerSupportedItems> supportedItemsCom)
```

#### Parameters

`supportedItemsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerSupportedItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerSupportedItems.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerSupportedItemsHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems__"></a> Count\(ComWrapper<ICamApiModelFormerSupportedItems\>\)

```csharp
public static int Count(this ComWrapper<ICamApiModelFormerSupportedItems> supportedItemsCom)
```

#### Parameters

`supportedItemsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerSupportedItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerSupportedItems.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ModelFormerSupportedItemsHelper_IndexOfItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems__System_String_"></a> IndexOfItem\(ComWrapper<ICamApiModelFormerSupportedItems\>, string\)

```csharp
public static int IndexOfItem(this ComWrapper<ICamApiModelFormerSupportedItems> supportedItemsCom, string itemId)
```

#### Parameters

`supportedItemsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerSupportedItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerSupportedItems.md)\>

`itemId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ModelFormerSupportedItemsHelper_ItemCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems__System_Int32_"></a> ItemCaption\(ComWrapper<ICamApiModelFormerSupportedItems\>, int\)

```csharp
public static string ItemCaption(this ComWrapper<ICamApiModelFormerSupportedItems> supportedItemsCom, int index)
```

#### Parameters

`supportedItemsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerSupportedItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerSupportedItems.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ModelFormerSupportedItemsHelper_ItemHint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems__System_Int32_"></a> ItemHint\(ComWrapper<ICamApiModelFormerSupportedItems\>, int\)

```csharp
public static string ItemHint(this ComWrapper<ICamApiModelFormerSupportedItems> supportedItemsCom, int index)
```

#### Parameters

`supportedItemsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerSupportedItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerSupportedItems.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ModelFormerSupportedItemsHelper_ItemID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems__System_Int32_"></a> ItemID\(ComWrapper<ICamApiModelFormerSupportedItems\>, int\)

```csharp
public static string ItemID(this ComWrapper<ICamApiModelFormerSupportedItems> supportedItemsCom, int index)
```

#### Parameters

`supportedItemsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerSupportedItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerSupportedItems.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ModelFormerSupportedItemsHelper_ItemIconFile_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems__System_Int32_"></a> ItemIconFile\(ComWrapper<ICamApiModelFormerSupportedItems\>, int\)

```csharp
public static string ItemIconFile(this ComWrapper<ICamApiModelFormerSupportedItems> supportedItemsCom, int index)
```

#### Parameters

`supportedItemsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerSupportedItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerSupportedItems.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ModelFormerSupportedItemsHelper_ItemType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems__System_Int32_"></a> ItemType\(ComWrapper<ICamApiModelFormerSupportedItems\>, int\)

```csharp
public static Guid ItemType(this ComWrapper<ICamApiModelFormerSupportedItems> supportedItemsCom, int index)
```

#### Parameters

`supportedItemsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerSupportedItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerSupportedItems.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_ModelFormerSupportedItemsHelper_ItemTypeName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems__System_Int32_"></a> ItemTypeName\(ComWrapper<ICamApiModelFormerSupportedItems\>, int\)

```csharp
public static string ItemTypeName(this ComWrapper<ICamApiModelFormerSupportedItems> supportedItemsCom, int index)
```

#### Parameters

`supportedItemsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerSupportedItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerSupportedItems.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ModelFormerSupportedItemsHelper_ItemVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems__System_Int32_"></a> ItemVisible\(ComWrapper<ICamApiModelFormerSupportedItems\>, int\)

```csharp
public static bool ItemVisible(this ComWrapper<ICamApiModelFormerSupportedItems> supportedItemsCom, int index)
```

#### Parameters

`supportedItemsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerSupportedItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerSupportedItems.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ModelFormerSupportedItemsHelper_ItemXMLProp_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerSupportedItems__System_Int32_"></a> ItemXMLProp\(ComWrapper<ICamApiModelFormerSupportedItems\>, int\)

```csharp
public static ComWrapper<IST_XMLPropPointer> ItemXMLProp(this ComWrapper<ICamApiModelFormerSupportedItems> supportedItemsCom, int index)
```

#### Parameters

`supportedItemsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerSupportedItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerSupportedItems.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

