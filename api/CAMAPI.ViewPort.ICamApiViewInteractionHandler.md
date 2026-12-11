# <a id="CAMAPI_ViewPort_ICamApiViewInteractionHandler"></a> Interface ICamApiViewInteractionHandler

Namespace: [CAMAPI.ViewPort](CAMAPI.ViewPort.md)  
Assembly: CAMAPI.ViewPort.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("5873FC01-D798-4314-9A76-5F43D3C8DA0A")]
public interface ICamApiViewInteractionHandler
```

## Methods

### <a id="CAMAPI_ViewPort_ICamApiViewInteractionHandler_OnHotSpotDrag_System_Int32_STTypes_TST3DPoint_STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> OnHotSpotDrag\(int, TST3DPoint, TST3DPoint, TST3DPoint\)

```csharp
void OnHotSpotDrag(int SpotId, TST3DPoint P, TST3DPoint RayOrigin, TST3DPoint RayDir)
```

#### Parameters

`SpotId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`P` [TST3DPoint](STTypes.TST3DPoint.md)

`RayOrigin` [TST3DPoint](STTypes.TST3DPoint.md)

`RayDir` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ViewPort_ICamApiViewInteractionHandler_OnHotSpotDragEnd_System_Int32_"></a> OnHotSpotDragEnd\(int\)

```csharp
void OnHotSpotDragEnd(int SpotId)
```

#### Parameters

`SpotId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ViewPort_ICamApiViewInteractionHandler_OnHotSpotDragStart_System_Int32_"></a> OnHotSpotDragStart\(int\)

```csharp
void OnHotSpotDragStart(int SpotId)
```

#### Parameters

`SpotId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ViewPort_ICamApiViewInteractionHandler_OnSelectedChanged_System_Boolean_"></a> OnSelectedChanged\(bool\)

```csharp
void OnSelectedChanged(bool Selected)
```

#### Parameters

`Selected` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

