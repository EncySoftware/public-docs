# <a id="CAMAPI_ViewPort_ICamApiVisualisationFactory"></a> Interface ICamApiVisualisationFactory

Namespace: [CAMAPI.ViewPort](CAMAPI.ViewPort.md)  
Assembly: CAMAPI.ViewPort.dll  

```csharp
[Guid("48D10F9F-1B03-4441-9828-E56B8E35BBD8")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiVisualisationFactory
```

## Methods

### <a id="CAMAPI_ViewPort_ICamApiVisualisationFactory_CreateCoordinateSystemMarker_CAMAPI_ViewPort_ICamApiViewManager_CAMAPI_ViewPort_ICamApiVisualObject_"></a> CreateCoordinateSystemMarker\(ICamApiViewManager, ICamApiVisualObject\)

```csharp
ICamApiVisualObject CreateCoordinateSystemMarker(ICamApiViewManager ViewManager, ICamApiVisualObject Parent)
```

#### Parameters

`ViewManager` [ICamApiViewManager](CAMAPI.ViewPort.ICamApiViewManager.md)

`Parent` [ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)

#### Returns

 [ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)

### <a id="CAMAPI_ViewPort_ICamApiVisualisationFactory_CreateGizmo_CAMAPI_ViewPort_ICamApiViewManager_CAMAPI_ViewPort_ICamApiVisualObject_"></a> CreateGizmo\(ICamApiViewManager, ICamApiVisualObject\)

```csharp
ICamApiGizmo CreateGizmo(ICamApiViewManager ViewManager, ICamApiVisualObject Parent)
```

#### Parameters

`ViewManager` [ICamApiViewManager](CAMAPI.ViewPort.ICamApiViewManager.md)

`Parent` [ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)

#### Returns

 [ICamApiGizmo](CAMAPI.ViewPort.ICamApiGizmo.md)

### <a id="CAMAPI_ViewPort_ICamApiVisualisationFactory_CreateLinearDimension_CAMAPI_ViewPort_ICamApiViewManager_CAMAPI_ViewPort_ICamApiVisualObject_"></a> CreateLinearDimension\(ICamApiViewManager, ICamApiVisualObject\)

```csharp
ICamApiLinearDimension CreateLinearDimension(ICamApiViewManager ViewManager, ICamApiVisualObject Parent)
```

#### Parameters

`ViewManager` [ICamApiViewManager](CAMAPI.ViewPort.ICamApiViewManager.md)

`Parent` [ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)

#### Returns

 [ICamApiLinearDimension](CAMAPI.ViewPort.ICamApiLinearDimension.md)

### <a id="CAMAPI_ViewPort_ICamApiVisualisationFactory_CreateMeshBuilder"></a> CreateMeshBuilder\(\)

```csharp
ICamApiMeshBuilder CreateMeshBuilder()
```

#### Returns

 [ICamApiMeshBuilder](CAMAPI.ViewPort.ICamApiMeshBuilder.md)

### <a id="CAMAPI_ViewPort_ICamApiVisualisationFactory_CreateViewManager"></a> CreateViewManager\(\)

```csharp
ICamApiViewManager CreateViewManager()
```

#### Returns

 [ICamApiViewManager](CAMAPI.ViewPort.ICamApiViewManager.md)

### <a id="CAMAPI_ViewPort_ICamApiVisualisationFactory_CreateViewPort_CAMAPI_ViewPort_ICamApiViewManager_System_Int64_"></a> CreateViewPort\(ICamApiViewManager, long\)

```csharp
ICamApiViewPort CreateViewPort(ICamApiViewManager ViewManager, long ParentWnd)
```

#### Parameters

`ViewManager` [ICamApiViewManager](CAMAPI.ViewPort.ICamApiViewManager.md)

`ParentWnd` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)

### <a id="CAMAPI_ViewPort_ICamApiVisualisationFactory_CreateVisualObject_CAMAPI_ViewPort_ICamApiViewManager_CAMAPI_ViewPort_ICamApiVisualObject_"></a> CreateVisualObject\(ICamApiViewManager, ICamApiVisualObject\)

```csharp
ICamApiVisualObject CreateVisualObject(ICamApiViewManager ViewManager, ICamApiVisualObject Parent)
```

#### Parameters

`ViewManager` [ICamApiViewManager](CAMAPI.ViewPort.ICamApiViewManager.md)

`Parent` [ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)

#### Returns

 [ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)

### <a id="CAMAPI_ViewPort_ICamApiVisualisationFactory_GetVisualObjects_CAMAPI_ViewPort_ICamApiViewManager_"></a> GetVisualObjects\(ICamApiViewManager\)

```csharp
ICamApiVisualObjectIterator GetVisualObjects(ICamApiViewManager ViewManager)
```

#### Parameters

`ViewManager` [ICamApiViewManager](CAMAPI.ViewPort.ICamApiViewManager.md)

#### Returns

 [ICamApiVisualObjectIterator](CAMAPI.ViewPort.ICamApiVisualObjectIterator.md)

### <a id="CAMAPI_ViewPort_ICamApiVisualisationFactory_RemoveVisualObject_CAMAPI_ViewPort_ICamApiViewManager_CAMAPI_ViewPort_ICamApiVisualObject_"></a> RemoveVisualObject\(ICamApiViewManager, ICamApiVisualObject\)

```csharp
void RemoveVisualObject(ICamApiViewManager ViewManager, ICamApiVisualObject Obj)
```

#### Parameters

`ViewManager` [ICamApiViewManager](CAMAPI.ViewPort.ICamApiViewManager.md)

`Obj` [ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)

