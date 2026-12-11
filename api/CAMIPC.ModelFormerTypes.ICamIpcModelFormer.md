# <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormer"></a> Interface ICamIpcModelFormer

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("FB0AD4D1-87FC-4A44-9B34-CDB8F8199D9B")]
public interface ICamIpcModelFormer
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormer_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormer_IsEdited"></a> IsEdited

```csharp
bool IsEdited { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormer_Item_System_Int32_"></a> Item\[int\]

```csharp
ICamIpcModelItem Item[int i] { get; }
```

#### Property Value

 [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormer_SupportedItems"></a> SupportedItems

```csharp
ICamIpcModelFormerSupportedItems SupportedItems { get; }
```

#### Property Value

 [ICamIpcModelFormerSupportedItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerSupportedItems.md)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormer_AddItem_System_String_System_Guid_System_String_"></a> AddItem\(string, Guid, string\)

```csharp
ICamIpcModelItem AddItem(string ItemID, Guid ItemType, string ItemTypeName)
```

#### Parameters

`ItemID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ItemType` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`ItemTypeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormer_AddSupportedItemsSelected_System_Guid_System_String_"></a> AddSupportedItemsSelected\(Guid, string\)

```csharp
ICamIpcListModelItem AddSupportedItemsSelected(Guid ItemType, string ItemID)
```

#### Parameters

`ItemType` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`ItemID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamIpcListModelItem](CAMIPC.ModelFormerTypes.ICamIpcListModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormer_BeginEdit_CAMIPC_ExecuteContext_TExecuteContext__"></a> BeginEdit\(ref TExecuteContext\)

```csharp
void BeginEdit(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormer_Clear"></a> Clear\(\)

```csharp
void Clear()
```

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormer_DeleteItem_CAMIPC_ModelFormerTypes_ICamIpcModelItem_"></a> DeleteItem\(ICamIpcModelItem\)

```csharp
bool DeleteItem(ICamIpcModelItem mi)
```

#### Parameters

`mi` [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormer_DeleteItemById_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> DeleteItemById\(string, ref TExecuteContext\)

```csharp
void DeleteItemById(string ItemID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ItemID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormer_EndEdit_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> EndEdit\(bool, ref TExecuteContext\)

```csharp
void EndEdit(bool ApplyChanges, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ApplyChanges` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormer_FillItemsBySupportedItems"></a> FillItemsBySupportedItems\(\)

```csharp
bool FillItemsBySupportedItems()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormer_FindByFullName_System_String_"></a> FindByFullName\(string\)

```csharp
ICamIpcModelItem FindByFullName(string FullName)
```

#### Parameters

`FullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormer_FindItem_System_String_"></a> FindItem\(string\)

```csharp
ICamIpcModelItem FindItem(string ItemID)
```

#### Parameters

`ItemID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormer_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormer_MakeSupportedItems_CAMIPC_ModelFormerTypes_ICamIpcModelFormerMakeSupportedItems_CAMIPC_ExecuteContext_TExecuteContext__"></a> MakeSupportedItems\(ICamIpcModelFormerMakeSupportedItems, ref TExecuteContext\)

```csharp
void MakeSupportedItems(ICamIpcModelFormerMakeSupportedItems MakeSupportedItems, ref TExecuteContext ExecuteContext)
```

#### Parameters

`MakeSupportedItems` [ICamIpcModelFormerMakeSupportedItems](CAMIPC.ModelFormerTypes.ICamIpcModelFormerMakeSupportedItems.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormer_SearchInsertItem_System_Guid_System_String_"></a> SearchInsertItem\(Guid, string\)

```csharp
ICamIpcModelItem SearchInsertItem(Guid ItemType, string ItemID)
```

#### Parameters

`ItemType` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`ItemID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)

