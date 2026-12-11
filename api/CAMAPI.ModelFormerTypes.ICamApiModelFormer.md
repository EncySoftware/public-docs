# <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormer"></a> Interface ICamApiModelFormer

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[Guid("5E407027-CD32-4702-B8DA-B899A8B2EE38")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiModelFormer
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormer_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormer_IsEdited"></a> IsEdited

```csharp
bool IsEdited { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormer_Item_System_Int32_"></a> Item\[int\]

```csharp
ICamApiModelItem Item[int Index] { get; }
```

#### Property Value

 [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormer_LowItemIndex"></a> LowItemIndex

```csharp
int LowItemIndex { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormer_SupportedItems"></a> SupportedItems

```csharp
ICamApiModelFormerSupportedItems SupportedItems { get; }
```

#### Property Value

 [ICamApiModelFormerSupportedItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerSupportedItems.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormer_TopItemIndex"></a> TopItemIndex

```csharp
int TopItemIndex { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormer_AddItem_System_String_System_Guid_System_String_"></a> AddItem\(string, Guid, string\)

```csharp
ICamApiModelItem AddItem(string ItemID, Guid ItemType, string ItemTypeName)
```

#### Parameters

`ItemID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ItemType` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`ItemTypeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormer_AddSupportedItemsSelected_System_Guid_System_String_"></a> AddSupportedItemsSelected\(Guid, string\)

```csharp
ICamApiListModelItem AddSupportedItemsSelected(Guid ItemType, string ItemID)
```

#### Parameters

`ItemType` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`ItemID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormer_BeginEdit_CAMAPI_ResultStatus_TResultStatus__"></a> BeginEdit\(out TResultStatus\)

```csharp
void BeginEdit(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormer_Clear"></a> Clear\(\)

```csharp
void Clear()
```

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormer_DeleteItem_CAMAPI_ModelFormerTypes_ICamApiModelItem_"></a> DeleteItem\(ICamApiModelItem\)

```csharp
bool DeleteItem(ICamApiModelItem Item)
```

#### Parameters

`Item` [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormer_DeleteItemById_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> DeleteItemById\(string, out TResultStatus\)

```csharp
void DeleteItemById(string ItemID, out TResultStatus ret)
```

#### Parameters

`ItemID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormer_EndEdit_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> EndEdit\(bool, out TResultStatus\)

```csharp
void EndEdit(bool ApplyChanges, out TResultStatus ret)
```

#### Parameters

`ApplyChanges` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormer_FillItemsBySupportedItems"></a> FillItemsBySupportedItems\(\)

```csharp
bool FillItemsBySupportedItems()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormer_FindByFullName_System_String_"></a> FindByFullName\(string\)

```csharp
ICamApiModelItem FindByFullName(string FullName)
```

#### Parameters

`FullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormer_FindItem_System_String_"></a> FindItem\(string\)

```csharp
ICamApiModelItem FindItem(string ItemID)
```

#### Parameters

`ItemID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormer_GetBoundingBox_STTypes_TST3DMatrix_"></a> GetBoundingBox\(TST3DMatrix\)

```csharp
TST3DBox GetBoundingBox(TST3DMatrix LCS)
```

#### Parameters

`LCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [TST3DBox](STTypes.TST3DBox.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormer_GetFaceList_STTypes_TST3DMatrix__"></a> GetFaceList\(ref TST3DMatrix\)

```csharp
ICamApiFaceList GetFaceList(ref TST3DMatrix LCS)
```

#### Parameters

`LCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormer_MakeSupportedItems_CAMAPI_ModelFormerTypes_ICamApiModelFormerMakeSupportedItems_CAMAPI_ResultStatus_TResultStatus__"></a> MakeSupportedItems\(ICamApiModelFormerMakeSupportedItems, out TResultStatus\)

```csharp
void MakeSupportedItems(ICamApiModelFormerMakeSupportedItems MakeSupportedItems, out TResultStatus ret)
```

#### Parameters

`MakeSupportedItems` [ICamApiModelFormerMakeSupportedItems](CAMAPI.ModelFormerTypes.ICamApiModelFormerMakeSupportedItems.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormer_SearchInsertItem_System_Guid_System_String_"></a> SearchInsertItem\(Guid, string\)

```csharp
ICamApiModelItem SearchInsertItem(Guid ItemType, string ItemID)
```

#### Parameters

`ItemType` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`ItemID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)

