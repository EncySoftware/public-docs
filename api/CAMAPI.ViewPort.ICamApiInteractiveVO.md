# <a id="CAMAPI_ViewPort_ICamApiInteractiveVO"></a> Interface ICamApiInteractiveVO

Namespace: [CAMAPI.ViewPort](CAMAPI.ViewPort.md)  
Assembly: CAMAPI.ViewPort.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("B2F8D5C3-AE49-4A7B-9D26-3C8F1E0B5A42")]
public interface ICamApiInteractiveVO
```

## Properties

### <a id="CAMAPI_ViewPort_ICamApiInteractiveVO_Selectable"></a> Selectable

```csharp
bool Selectable { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ViewPort_ICamApiInteractiveVO_UseSnapOnDrag"></a> UseSnapOnDrag

```csharp
bool UseSnapOnDrag { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMAPI_ViewPort_ICamApiInteractiveVO_AddHotSpot_STTypes_TST3DPoint_"></a> AddHotSpot\(TST3DPoint\)

```csharp
int AddHotSpot(TST3DPoint P)
```

#### Parameters

`P` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ViewPort_ICamApiInteractiveVO_AddHotSpotShaped_STTypes_TST3DPoint_CAMAPI_ViewPort_ICamApiMeshBuilder_System_Boolean_System_Boolean_System_Boolean_"></a> AddHotSpotShaped\(TST3DPoint, ICamApiMeshBuilder, bool, bool, bool\)

```csharp
int AddHotSpotShaped(TST3DPoint P, ICamApiMeshBuilder Shape, bool ScreenScaled, bool Rigid, bool Decorative)
```

#### Parameters

`P` [TST3DPoint](STTypes.TST3DPoint.md)

`Shape` [ICamApiMeshBuilder](CAMAPI.ViewPort.ICamApiMeshBuilder.md)

`ScreenScaled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Rigid` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Decorative` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ViewPort_ICamApiInteractiveVO_ClearHotSpots"></a> ClearHotSpots\(\)

```csharp
void ClearHotSpots()
```

### <a id="CAMAPI_ViewPort_ICamApiInteractiveVO_SetInteractionHandler_CAMAPI_ViewPort_ICamApiViewInteractionHandler_"></a> SetInteractionHandler\(ICamApiViewInteractionHandler\)

```csharp
void SetInteractionHandler(ICamApiViewInteractionHandler Handler)
```

#### Parameters

`Handler` [ICamApiViewInteractionHandler](CAMAPI.ViewPort.ICamApiViewInteractionHandler.md)

### <a id="CAMAPI_ViewPort_ICamApiInteractiveVO_UpdateHotSpotShaped_System_Int32_STTypes_TST3DPoint_CAMAPI_ViewPort_ICamApiMeshBuilder_System_Boolean_System_Boolean_System_Boolean_"></a> UpdateHotSpotShaped\(int, TST3DPoint, ICamApiMeshBuilder, bool, bool, bool\)

```csharp
void UpdateHotSpotShaped(int Id, TST3DPoint P, ICamApiMeshBuilder Shape, bool ScreenScaled, bool Rigid, bool Decorative)
```

#### Parameters

`Id` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`P` [TST3DPoint](STTypes.TST3DPoint.md)

`Shape` [ICamApiMeshBuilder](CAMAPI.ViewPort.ICamApiMeshBuilder.md)

`ScreenScaled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Rigid` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Decorative` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

