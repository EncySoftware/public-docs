# <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPnPItems"></a> Interface ICamApiModelFormerWithPnPItems

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("A085A48E-76F7-4A71-80AA-CBFC5F233C2E")]
public interface ICamApiModelFormerWithPnPItems
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPnPItems_EndItem"></a> EndItem

```csharp
ICamApiPnPEndItem EndItem { get; }
```

#### Property Value

 [ICamApiPnPEndItem](CAMAPI.ModelFormerTypes.ICamApiPnPEndItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPnPItems_MoveItemCount"></a> MoveItemCount

```csharp
int MoveItemCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPnPItems_PickItem"></a> PickItem

```csharp
ICamApiPnPPickItem PickItem { get; }
```

#### Property Value

 [ICamApiPnPPickItem](CAMAPI.ModelFormerTypes.ICamApiPnPPickItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPnPItems_PlaceItem"></a> PlaceItem

```csharp
ICamApiPnPPlaceItem PlaceItem { get; }
```

#### Property Value

 [ICamApiPnPPlaceItem](CAMAPI.ModelFormerTypes.ICamApiPnPPlaceItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPnPItems_StartItem"></a> StartItem

```csharp
ICamApiPnPStartItem StartItem { get; }
```

#### Property Value

 [ICamApiPnPStartItem](CAMAPI.ModelFormerTypes.ICamApiPnPStartItem.md)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPnPItems_AddMoveItemAfter_CAMAPI_ModelFormerTypes_ICamApiModelItem_"></a> AddMoveItemAfter\(ICamApiModelItem\)

```csharp
ICamApiPnPMoveItem AddMoveItemAfter(ICamApiModelItem Item)
```

#### Parameters

`Item` [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)

#### Returns

 [ICamApiPnPMoveItem](CAMAPI.ModelFormerTypes.ICamApiPnPMoveItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPnPItems_AddMoveItemBefore_CAMAPI_ModelFormerTypes_ICamApiModelItem_"></a> AddMoveItemBefore\(ICamApiModelItem\)

```csharp
ICamApiPnPMoveItem AddMoveItemBefore(ICamApiModelItem Item)
```

#### Parameters

`Item` [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)

#### Returns

 [ICamApiPnPMoveItem](CAMAPI.ModelFormerTypes.ICamApiPnPMoveItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPnPItems_ClearMovePointItems"></a> ClearMovePointItems\(\)

```csharp
void ClearMovePointItems()
```

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPnPItems_DeleteMovePointItem_CAMAPI_ModelFormerTypes_ICamApiModelItem_"></a> DeleteMovePointItem\(ICamApiModelItem\)

```csharp
void DeleteMovePointItem(ICamApiModelItem Item)
```

#### Parameters

`Item` [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPnPItems_GetMoveItem_System_Int32_"></a> GetMoveItem\(int\)

```csharp
ICamApiPnPMoveItem GetMoveItem(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamApiPnPMoveItem](CAMAPI.ModelFormerTypes.ICamApiPnPMoveItem.md)

