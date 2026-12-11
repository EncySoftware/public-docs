# <a id="CAMAPI_DotnetHelper_ModelFormerHelper"></a> Class ModelFormerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)

```csharp
public static class ModelFormerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerHelper](CAMAPI.DotnetHelper.ModelFormerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_AddItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__System_String_System_Guid_System_String_"></a> AddItem\(ComWrapper<ICamApiModelFormer\>, string, Guid, string\)

```csharp
public static ComWrapper<ICamApiModelItem> AddItem(this ComWrapper<ICamApiModelFormer> modelFormerCom, string itemID, Guid itemType, string itemTypeName)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

`itemID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`itemType` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`itemTypeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_AddSupportedItemsSelected_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__System_Guid_System_String_"></a> AddSupportedItemsSelected\(ComWrapper<ICamApiModelFormer\>, Guid, string\)

```csharp
public static ComWrapper<ICamApiListModelItem> AddSupportedItemsSelected(this ComWrapper<ICamApiModelFormer> modelFormerCom, Guid itemType, string itemID)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

`itemType` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`itemID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_BeginEdit_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> BeginEdit\(ComWrapper<ICamApiModelFormer\>\)

Open an edit session: remember the items and their properties, so that EndEdit(false) brings them back.
Throws when a session is already open.

```csharp
public static void BeginEdit(this ComWrapper<ICamApiModelFormer> modelFormerCom)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> Clear\(ComWrapper<ICamApiModelFormer\>\)

```csharp
public static void Clear(this ComWrapper<ICamApiModelFormer> modelFormerCom)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> Count\(ComWrapper<ICamApiModelFormer\>\)

```csharp
public static int Count(this ComWrapper<ICamApiModelFormer> modelFormerCom)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_DeleteItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelItem__"></a> DeleteItem\(ComWrapper<ICamApiModelFormer\>, ComWrapper<ICamApiModelItem\>\)

```csharp
public static bool DeleteItem(this ComWrapper<ICamApiModelFormer> modelFormerCom, ComWrapper<ICamApiModelItem> item)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

`item` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_DeleteItemById_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__System_String_"></a> DeleteItemById\(ComWrapper<ICamApiModelFormer\>, string\)

```csharp
public static void DeleteItemById(this ComWrapper<ICamApiModelFormer> modelFormerCom, string itemID)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

`itemID` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_EndEdit_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__System_Boolean_"></a> EndEdit\(ComWrapper<ICamApiModelFormer\>, bool\)

Close the edit session: keep the changes made since BeginEdit, or roll them back when
<code class="paramref">applyChanges</code> is false. Throws when no session is open.

```csharp
public static void EndEdit(this ComWrapper<ICamApiModelFormer> modelFormerCom, bool applyChanges)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

`applyChanges` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_EnumerateItems_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> EnumerateItems\(ComWrapper<ICamApiModelFormer\>\)

Перечисление item'ов former'а как [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md). Каждый wrapper диспозится автоматически
при переходе к следующей итерации или выходе из foreach — caller'у using не нужен.

```csharp
public static IEnumerable<ComWrapper<ICamApiModelItem>> EnumerateItems(this ComWrapper<ICamApiModelFormer> modelFormerCom)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>\>

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_EnumerateSelected__1_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> EnumerateSelected<T\>\(ComWrapper<ICamApiModelFormer\>\)

Перечисление ВЫДЕЛЕННЫХ item'ов нужного типа — то же выделение, к которому применяет
правку форма свойств. Каждый wrapper диспозится автоматически при переходе к следующей
итерации или выходе из foreach — caller'у using не нужен.

```csharp
public static IEnumerable<ComWrapper<T>> EnumerateSelected<T>(this ComWrapper<ICamApiModelFormer> modelFormerCom) where T : class
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<T\>\>

#### Type Parameters

`T` 

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_FillItemsBySupportedItems_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> FillItemsBySupportedItems\(ComWrapper<ICamApiModelFormer\>\)

```csharp
public static bool FillItemsBySupportedItems(this ComWrapper<ICamApiModelFormer> modelFormerCom)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_FindByFullName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__System_String_"></a> FindByFullName\(ComWrapper<ICamApiModelFormer\>, string\)

Find an item by its full hierarchical name (matches ICamApiModelItem.Caption).
For JA items created from geometry the FullName is the same path accepted by
ICamApiGeomModel.FindByFullName (e.g. "Part\Part1.igs\Face6").

```csharp
public static ComWrapper<ICamApiModelItem> FindByFullName(this ComWrapper<ICamApiModelFormer> modelFormerCom, string fullName)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

`fullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_FindItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__System_String_"></a> FindItem\(ComWrapper<ICamApiModelFormer\>, string\)

```csharp
public static ComWrapper<ICamApiModelItem> FindItem(this ComWrapper<ICamApiModelFormer> modelFormerCom, string itemID)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

`itemID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_GetBoundingBox_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__STTypes_TST3DMatrix_"></a> GetBoundingBox\(ComWrapper<ICamApiModelFormer\>, TST3DMatrix\)

```csharp
public static TST3DBox GetBoundingBox(this ComWrapper<ICamApiModelFormer> modelFormerCom, TST3DMatrix lcs)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

`lcs` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [TST3DBox](STTypes.TST3DBox.md)

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_GetFaceList_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__STTypes_TST3DMatrix_"></a> GetFaceList\(ComWrapper<ICamApiModelFormer\>, TST3DMatrix\)

```csharp
public static ComWrapper<ICamApiFaceList> GetFaceList(this ComWrapper<ICamApiModelFormer> modelFormerCom, TST3DMatrix lcs)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

`lcs` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_IsEdited_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> IsEdited\(ComWrapper<ICamApiModelFormer\>\)

An edit session (BeginEdit) is open.

```csharp
public static bool IsEdited(this ComWrapper<ICamApiModelFormer> modelFormerCom)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_Item_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__System_Int32_"></a> Item\(ComWrapper<ICamApiModelFormer\>, int\)

```csharp
public static ComWrapper<ICamApiModelItem> Item(this ComWrapper<ICamApiModelFormer> modelFormerCom, int index)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_Items_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> Items\(ComWrapper<ICamApiModelFormer\>\)

Enumerator for all items in the model former

```csharp
public static IEnumerable<ComWrapper<ICamApiModelItem>> Items(this ComWrapper<ICamApiModelFormer> modelFormerCom)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>\>

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_Items__1_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> Items<T\>\(ComWrapper<ICamApiModelFormer\>\)

Enumerator for all items in the model former

```csharp
public static IEnumerable<ComWrapper<T>> Items<T>(this ComWrapper<ICamApiModelFormer> modelFormerCom) where T : class
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<T\>\>

#### Type Parameters

`T` 

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_LowItemIndex_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> LowItemIndex\(ComWrapper<ICamApiModelFormer\>\)

Index of the most first item in the list. In most cases it is zero, but
can sometimes be -1 if there is a default item in the list.

```csharp
public static int LowItemIndex(this ComWrapper<ICamApiModelFormer> modelFormerCom)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_MakeSupportedItems_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerMakeSupportedItems__"></a> MakeSupportedItems\(ComWrapper<ICamApiModelFormer\>, ComWrapper<ICamApiModelFormerMakeSupportedItems\>\)

Object to fill supported items by callback; the items of the model former are then filled as by
FillItemsBySupportedItems, an error of the filling is thrown

```csharp
public static void MakeSupportedItems(this ComWrapper<ICamApiModelFormer> modelFormerCom, ComWrapper<ICamApiModelFormerMakeSupportedItems> makeSupportedItems)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

Model former

`makeSupportedItems` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerMakeSupportedItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerMakeSupportedItems.md)\>

Callback object

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_SearchInsertItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__System_Guid_System_String_"></a> SearchInsertItem\(ComWrapper<ICamApiModelFormer\>, Guid, string\)

```csharp
public static ComWrapper<ICamApiModelItem> SearchInsertItem(this ComWrapper<ICamApiModelFormer> modelFormerCom, Guid itemType, string itemID)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

`itemType` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`itemID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_SupportedItems_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> SupportedItems\(ComWrapper<ICamApiModelFormer\>\)

Model types, which can be added to the model former

```csharp
public static ComWrapper<ICamApiModelFormerSupportedItems> SupportedItems(this ComWrapper<ICamApiModelFormer> modelFormerCom)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerSupportedItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerSupportedItems.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_TopItemIndex_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> TopItemIndex\(ComWrapper<ICamApiModelFormer\>\)

Index of the last item in the list (Count-1)

```csharp
public static int TopItemIndex(this ComWrapper<ICamApiModelFormer> modelFormerCom)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_TryBeginEdit_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__CAMAPI_ResultStatus_TResultStatus__"></a> TryBeginEdit\(ComWrapper<ICamApiModelFormer\>, out TResultStatus\)

Open an edit session; false with the reason in <code class="paramref">status</code> when a session is already open

```csharp
public static bool TryBeginEdit(this ComWrapper<ICamApiModelFormer> modelFormerCom, out TResultStatus status)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ModelFormerHelper_TryEndEdit_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TryEndEdit\(ComWrapper<ICamApiModelFormer\>, bool, out TResultStatus\)

Close the edit session; false with the reason in <code class="paramref">status</code> when no session is open

```csharp
public static bool TryEndEdit(this ComWrapper<ICamApiModelFormer> modelFormerCom, bool applyChanges, out TResultStatus status)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

`applyChanges` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

