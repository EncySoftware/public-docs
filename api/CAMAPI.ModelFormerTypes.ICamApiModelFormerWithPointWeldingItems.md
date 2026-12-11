# <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems"></a> Interface ICamApiModelFormerWithPointWeldingItems

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("5A6AD694-BCA0-4069-8F0B-CF0B28FAB00D")]
public interface ICamApiModelFormerWithPointWeldingItems
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems_ClearanceAngle"></a> ClearanceAngle

```csharp
double ClearanceAngle { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems_ClearanceLength"></a> ClearanceLength

```csharp
double ClearanceLength { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems_ClearanceMotionType"></a> ClearanceMotionType

```csharp
TModelFormerPointWeldingMotionType ClearanceMotionType { get; set; }
```

#### Property Value

 [TModelFormerPointWeldingMotionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingMotionType.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems_ClearancePosType"></a> ClearancePosType

```csharp
TModelFormerPointWeldingPositionType ClearancePosType { get; set; }
```

#### Property Value

 [TModelFormerPointWeldingPositionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingPositionType.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems_EngageAngle"></a> EngageAngle

```csharp
double EngageAngle { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems_EngageLength"></a> EngageLength

```csharp
double EngageLength { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems_EngageMotionType"></a> EngageMotionType

```csharp
TModelFormerPointWeldingMotionType EngageMotionType { get; set; }
```

#### Property Value

 [TModelFormerPointWeldingMotionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingMotionType.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems_EngagePosType"></a> EngagePosType

```csharp
TModelFormerPointWeldingPositionType EngagePosType { get; set; }
```

#### Property Value

 [TModelFormerPointWeldingPositionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingPositionType.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems_FixVX"></a> FixVX

```csharp
bool FixVX { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems_MoveItemCount"></a> MoveItemCount

```csharp
int MoveItemCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems_RetractAngle"></a> RetractAngle

```csharp
double RetractAngle { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems_RetractLength"></a> RetractLength

```csharp
double RetractLength { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems_RetractMotionType"></a> RetractMotionType

```csharp
TModelFormerPointWeldingMotionType RetractMotionType { get; set; }
```

#### Property Value

 [TModelFormerPointWeldingMotionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingMotionType.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems_RetractPosType"></a> RetractPosType

```csharp
TModelFormerPointWeldingPositionType RetractPosType { get; set; }
```

#### Property Value

 [TModelFormerPointWeldingPositionType](CAMAPI.ModelFormerTypes.TModelFormerPointWeldingPositionType.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems_WeldItemCount"></a> WeldItemCount

```csharp
int WeldItemCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems_AddMoveItemAfter_CAMAPI_ModelFormerTypes_ICamApiModelItem_"></a> AddMoveItemAfter\(ICamApiModelItem\)

```csharp
ICamApiPointWeldingMoveItem AddMoveItemAfter(ICamApiModelItem Item)
```

#### Parameters

`Item` [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)

#### Returns

 [ICamApiPointWeldingMoveItem](CAMAPI.ModelFormerTypes.ICamApiPointWeldingMoveItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems_AddMoveItemBefore_CAMAPI_ModelFormerTypes_ICamApiModelItem_"></a> AddMoveItemBefore\(ICamApiModelItem\)

```csharp
ICamApiPointWeldingMoveItem AddMoveItemBefore(ICamApiModelItem Item)
```

#### Parameters

`Item` [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)

#### Returns

 [ICamApiPointWeldingMoveItem](CAMAPI.ModelFormerTypes.ICamApiPointWeldingMoveItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems_AddWeldItemAfter_CAMAPI_ModelFormerTypes_ICamApiModelItem_"></a> AddWeldItemAfter\(ICamApiModelItem\)

```csharp
ICamApiPointWeldingWeldItem AddWeldItemAfter(ICamApiModelItem Item)
```

#### Parameters

`Item` [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)

#### Returns

 [ICamApiPointWeldingWeldItem](CAMAPI.ModelFormerTypes.ICamApiPointWeldingWeldItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems_AddWeldItemBefore_CAMAPI_ModelFormerTypes_ICamApiModelItem_"></a> AddWeldItemBefore\(ICamApiModelItem\)

```csharp
ICamApiPointWeldingWeldItem AddWeldItemBefore(ICamApiModelItem Item)
```

#### Parameters

`Item` [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)

#### Returns

 [ICamApiPointWeldingWeldItem](CAMAPI.ModelFormerTypes.ICamApiPointWeldingWeldItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems_ClearItems"></a> ClearItems\(\)

```csharp
void ClearItems()
```

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems_DeleteItem_CAMAPI_ModelFormerTypes_ICamApiModelItem_"></a> DeleteItem\(ICamApiModelItem\)

```csharp
void DeleteItem(ICamApiModelItem Item)
```

#### Parameters

`Item` [ICamApiModelItem](CAMAPI.ModelFormerTypes.ICamApiModelItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems_GetMoveItem_System_Int32_"></a> GetMoveItem\(int\)

```csharp
ICamApiPointWeldingMoveItem GetMoveItem(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamApiPointWeldingMoveItem](CAMAPI.ModelFormerTypes.ICamApiPointWeldingMoveItem.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPointWeldingItems_GetWeldItem_System_Int32_"></a> GetWeldItem\(int\)

```csharp
ICamApiPointWeldingWeldItem GetWeldItem(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamApiPointWeldingWeldItem](CAMAPI.ModelFormerTypes.ICamApiPointWeldingWeldItem.md)

