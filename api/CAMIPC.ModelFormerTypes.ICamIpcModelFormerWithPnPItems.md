# <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPnPItems"></a> Interface ICamIpcModelFormerWithPnPItems

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("E0E308A1-C85D-40CC-9816-069333C86B37")]
public interface ICamIpcModelFormerWithPnPItems
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPnPItems_EndItem"></a> EndItem

```csharp
ICamIpcPnPEndItem EndItem { get; }
```

#### Property Value

 [ICamIpcPnPEndItem](CAMIPC.ModelFormerTypes.ICamIpcPnPEndItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPnPItems_MoveItemCount"></a> MoveItemCount

```csharp
int MoveItemCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPnPItems_PickItem"></a> PickItem

```csharp
ICamIpcPnPPickItem PickItem { get; }
```

#### Property Value

 [ICamIpcPnPPickItem](CAMIPC.ModelFormerTypes.ICamIpcPnPPickItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPnPItems_PlaceItem"></a> PlaceItem

```csharp
ICamIpcPnPPlaceItem PlaceItem { get; }
```

#### Property Value

 [ICamIpcPnPPlaceItem](CAMIPC.ModelFormerTypes.ICamIpcPnPPlaceItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPnPItems_StartItem"></a> StartItem

```csharp
ICamIpcPnPStartItem StartItem { get; }
```

#### Property Value

 [ICamIpcPnPStartItem](CAMIPC.ModelFormerTypes.ICamIpcPnPStartItem.md)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPnPItems_AddMoveItemAfter_CAMIPC_ModelFormerTypes_ICamIpcModelItem_"></a> AddMoveItemAfter\(ICamIpcModelItem\)

```csharp
ICamIpcPnPMoveItem AddMoveItemAfter(ICamIpcModelItem Item)
```

#### Parameters

`Item` [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)

#### Returns

 [ICamIpcPnPMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPnPMoveItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPnPItems_AddMoveItemBefore_CAMIPC_ModelFormerTypes_ICamIpcModelItem_"></a> AddMoveItemBefore\(ICamIpcModelItem\)

```csharp
ICamIpcPnPMoveItem AddMoveItemBefore(ICamIpcModelItem Item)
```

#### Parameters

`Item` [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)

#### Returns

 [ICamIpcPnPMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPnPMoveItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPnPItems_ClearMovePointItems"></a> ClearMovePointItems\(\)

```csharp
void ClearMovePointItems()
```

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPnPItems_DeleteMovePointItem_CAMIPC_ModelFormerTypes_ICamIpcModelItem_"></a> DeleteMovePointItem\(ICamIpcModelItem\)

```csharp
void DeleteMovePointItem(ICamIpcModelItem Item)
```

#### Parameters

`Item` [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPnPItems_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPnPItems_GetMoveItem_System_Int32_"></a> GetMoveItem\(int\)

```csharp
ICamIpcPnPMoveItem GetMoveItem(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamIpcPnPMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPnPMoveItem.md)

