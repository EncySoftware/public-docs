# <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems"></a> Interface ICamIpcModelFormerWithPointWeldingItems

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("308E82C2-6CAE-4476-9E13-93B2CAD308A5")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcModelFormerWithPointWeldingItems
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems_ClearanceAngle"></a> ClearanceAngle

```csharp
double ClearanceAngle { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems_ClearanceLength"></a> ClearanceLength

```csharp
double ClearanceLength { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems_ClearanceMotionType"></a> ClearanceMotionType

```csharp
TModelFormerPointWeldingMotionType ClearanceMotionType { get; set; }
```

#### Property Value

 [TModelFormerPointWeldingMotionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingMotionType.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems_ClearancePosType"></a> ClearancePosType

```csharp
TModelFormerPointWeldingPositionType ClearancePosType { get; set; }
```

#### Property Value

 [TModelFormerPointWeldingPositionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingPositionType.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems_EngageAngle"></a> EngageAngle

```csharp
double EngageAngle { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems_EngageLength"></a> EngageLength

```csharp
double EngageLength { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems_EngageMotionType"></a> EngageMotionType

```csharp
TModelFormerPointWeldingMotionType EngageMotionType { get; set; }
```

#### Property Value

 [TModelFormerPointWeldingMotionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingMotionType.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems_EngagePosType"></a> EngagePosType

```csharp
TModelFormerPointWeldingPositionType EngagePosType { get; set; }
```

#### Property Value

 [TModelFormerPointWeldingPositionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingPositionType.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems_FixVX"></a> FixVX

```csharp
bool FixVX { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems_MoveItemCount"></a> MoveItemCount

```csharp
int MoveItemCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems_RetractAngle"></a> RetractAngle

```csharp
double RetractAngle { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems_RetractLength"></a> RetractLength

```csharp
double RetractLength { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems_RetractMotionType"></a> RetractMotionType

```csharp
TModelFormerPointWeldingMotionType RetractMotionType { get; set; }
```

#### Property Value

 [TModelFormerPointWeldingMotionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingMotionType.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems_RetractPosType"></a> RetractPosType

```csharp
TModelFormerPointWeldingPositionType RetractPosType { get; set; }
```

#### Property Value

 [TModelFormerPointWeldingPositionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingPositionType.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems_WeldItemCount"></a> WeldItemCount

```csharp
int WeldItemCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems_AddMoveItemAfter_CAMIPC_ModelFormerTypes_ICamIpcModelItem_"></a> AddMoveItemAfter\(ICamIpcModelItem\)

```csharp
ICamIpcPointWeldingMoveItem AddMoveItemAfter(ICamIpcModelItem Item)
```

#### Parameters

`Item` [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)

#### Returns

 [ICamIpcPointWeldingMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingMoveItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems_AddMoveItemBefore_CAMIPC_ModelFormerTypes_ICamIpcModelItem_"></a> AddMoveItemBefore\(ICamIpcModelItem\)

```csharp
ICamIpcPointWeldingMoveItem AddMoveItemBefore(ICamIpcModelItem Item)
```

#### Parameters

`Item` [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)

#### Returns

 [ICamIpcPointWeldingMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingMoveItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems_AddWeldItemAfter_CAMIPC_ModelFormerTypes_ICamIpcModelItem_"></a> AddWeldItemAfter\(ICamIpcModelItem\)

```csharp
ICamIpcPointWeldingWeldItem AddWeldItemAfter(ICamIpcModelItem Item)
```

#### Parameters

`Item` [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)

#### Returns

 [ICamIpcPointWeldingWeldItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingWeldItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems_AddWeldItemBefore_CAMIPC_ModelFormerTypes_ICamIpcModelItem_"></a> AddWeldItemBefore\(ICamIpcModelItem\)

```csharp
ICamIpcPointWeldingWeldItem AddWeldItemBefore(ICamIpcModelItem Item)
```

#### Parameters

`Item` [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)

#### Returns

 [ICamIpcPointWeldingWeldItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingWeldItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems_ClearItems"></a> ClearItems\(\)

```csharp
void ClearItems()
```

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems_DeleteItem_CAMIPC_ModelFormerTypes_ICamIpcModelItem_"></a> DeleteItem\(ICamIpcModelItem\)

```csharp
void DeleteItem(ICamIpcModelItem Item)
```

#### Parameters

`Item` [ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems_GetMoveItem_System_Int32_"></a> GetMoveItem\(int\)

```csharp
ICamIpcPointWeldingMoveItem GetMoveItem(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamIpcPointWeldingMoveItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingMoveItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithPointWeldingItems_GetWeldItem_System_Int32_"></a> GetWeldItem\(int\)

```csharp
ICamIpcPointWeldingWeldItem GetWeldItem(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamIpcPointWeldingWeldItem](CAMIPC.ModelFormerTypes.ICamIpcPointWeldingWeldItem.md)

