# <a id="CAMAPI_DotnetHelper_VisualisationFactoryHelper"></a> Class VisualisationFactoryHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiVisualisationFactory](CAMAPI.ViewPort.ICamApiVisualisationFactory.md).

```csharp
public static class VisualisationFactoryHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[VisualisationFactoryHelper](CAMAPI.DotnetHelper.VisualisationFactoryHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_VisualisationFactoryHelper_CreateCoordinateSystemMarker_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualisationFactory__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewManager__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualObject__"></a> CreateCoordinateSystemMarker\(ComWrapper<ICamApiVisualisationFactory\>, ComWrapper<ICamApiViewManager\>, ComWrapper<ICamApiVisualObject\>?\)

Create a marker of a coordinate system in the manager's scene: three axes with arrows of a constant size on
screen. Place it via the Transform of the returned scene node.

```csharp
public static ComWrapper<ICamApiVisualObject> CreateCoordinateSystemMarker(this ComWrapper<ICamApiVisualisationFactory> factoryCom, ComWrapper<ICamApiViewManager> managerCom, ComWrapper<ICamApiVisualObject>? parent = null)
```

#### Parameters

`factoryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualisationFactory](CAMAPI.ViewPort.ICamApiVisualisationFactory.md)\>

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewManager](CAMAPI.ViewPort.ICamApiViewManager.md)\>

`parent` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)\>?

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)\>

### <a id="CAMAPI_DotnetHelper_VisualisationFactoryHelper_CreateGizmo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualisationFactory__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewManager__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualObject__"></a> CreateGizmo\(ComWrapper<ICamApiVisualisationFactory\>, ComWrapper<ICamApiViewManager\>, ComWrapper<ICamApiVisualObject\>?\)

Create a move/rotate gizmo in the manager's scene, returned as [ICamApiGizmo](CAMAPI.ViewPort.ICamApiGizmo.md) directly.

```csharp
public static ComWrapper<ICamApiGizmo> CreateGizmo(this ComWrapper<ICamApiVisualisationFactory> factoryCom, ComWrapper<ICamApiViewManager> managerCom, ComWrapper<ICamApiVisualObject>? parent = null)
```

#### Parameters

`factoryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualisationFactory](CAMAPI.ViewPort.ICamApiVisualisationFactory.md)\>

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewManager](CAMAPI.ViewPort.ICamApiViewManager.md)\>

`parent` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)\>?

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGizmo](CAMAPI.ViewPort.ICamApiGizmo.md)\>

### <a id="CAMAPI_DotnetHelper_VisualisationFactoryHelper_CreateLinearDimension_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualisationFactory__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewManager__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualObject__"></a> CreateLinearDimension\(ComWrapper<ICamApiVisualisationFactory\>, ComWrapper<ICamApiViewManager\>, ComWrapper<ICamApiVisualObject\>?\)

Create a linear dimension in the manager's scene, returned as [ICamApiLinearDimension](CAMAPI.ViewPort.ICamApiLinearDimension.md) directly; its scene node
comes from AsVisualObject.

```csharp
public static ComWrapper<ICamApiLinearDimension> CreateLinearDimension(this ComWrapper<ICamApiVisualisationFactory> factoryCom, ComWrapper<ICamApiViewManager> managerCom, ComWrapper<ICamApiVisualObject>? parent = null)
```

#### Parameters

`factoryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualisationFactory](CAMAPI.ViewPort.ICamApiVisualisationFactory.md)\>

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewManager](CAMAPI.ViewPort.ICamApiViewManager.md)\>

`parent` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)\>?

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLinearDimension](CAMAPI.ViewPort.ICamApiLinearDimension.md)\>

### <a id="CAMAPI_DotnetHelper_VisualisationFactoryHelper_CreateMeshBuilder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualisationFactory__"></a> CreateMeshBuilder\(ComWrapper<ICamApiVisualisationFactory\>\)

Create an empty mesh builder for bulk geometry construction.

```csharp
public static ComWrapper<ICamApiMeshBuilder> CreateMeshBuilder(this ComWrapper<ICamApiVisualisationFactory> factoryCom)
```

#### Parameters

`factoryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualisationFactory](CAMAPI.ViewPort.ICamApiVisualisationFactory.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMeshBuilder](CAMAPI.ViewPort.ICamApiMeshBuilder.md)\>

### <a id="CAMAPI_DotnetHelper_VisualisationFactoryHelper_CreatePreview_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualisationFactory__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewManager__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualObject__"></a> CreatePreview\(ComWrapper<ICamApiVisualisationFactory\>, ComWrapper<ICamApiViewManager\>, ComWrapper<ICamApiVisualObject\>?\)

Create a renderable visual object in the manager's scene (alias of CreateVisualObject).

```csharp
public static ComWrapper<ICamApiVisualObject> CreatePreview(this ComWrapper<ICamApiVisualisationFactory> factoryCom, ComWrapper<ICamApiViewManager> managerCom, ComWrapper<ICamApiVisualObject>? parent = null)
```

#### Parameters

`factoryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualisationFactory](CAMAPI.ViewPort.ICamApiVisualisationFactory.md)\>

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewManager](CAMAPI.ViewPort.ICamApiViewManager.md)\>

`parent` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)\>?

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)\>

### <a id="CAMAPI_DotnetHelper_VisualisationFactoryHelper_CreateViewManager_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualisationFactory__"></a> CreateViewManager\(ComWrapper<ICamApiVisualisationFactory\>\)

Create a new, empty view manager (its own scene + viewports).

```csharp
public static ComWrapper<ICamApiViewManager> CreateViewManager(this ComWrapper<ICamApiVisualisationFactory> factoryCom)
```

#### Parameters

`factoryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualisationFactory](CAMAPI.ViewPort.ICamApiVisualisationFactory.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewManager](CAMAPI.ViewPort.ICamApiViewManager.md)\>

### <a id="CAMAPI_DotnetHelper_VisualisationFactoryHelper_CreateViewPort_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualisationFactory__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewManager__System_Int64_"></a> CreateViewPort\(ComWrapper<ICamApiVisualisationFactory\>, ComWrapper<ICamApiViewManager\>, long\)

Create a viewport that renders the given manager's scene, hosted in ParentWnd.

```csharp
public static ComWrapper<ICamApiViewPort> CreateViewPort(this ComWrapper<ICamApiVisualisationFactory> factoryCom, ComWrapper<ICamApiViewManager> managerCom, long parentWnd)
```

#### Parameters

`factoryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualisationFactory](CAMAPI.ViewPort.ICamApiVisualisationFactory.md)\>

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewManager](CAMAPI.ViewPort.ICamApiViewManager.md)\>

`parentWnd` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

### <a id="CAMAPI_DotnetHelper_VisualisationFactoryHelper_CreateVisualObject_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualisationFactory__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewManager__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualObject__"></a> CreateVisualObject\(ComWrapper<ICamApiVisualisationFactory\>, ComWrapper<ICamApiViewManager\>, ComWrapper<ICamApiVisualObject\>?\)

Create a renderable visual object (meshes, polylines, hotspots) in the
manager's scene. Returns its scene node; reach content/interactivity via
AsRenderable / AsInteractive.

```csharp
public static ComWrapper<ICamApiVisualObject> CreateVisualObject(this ComWrapper<ICamApiVisualisationFactory> factoryCom, ComWrapper<ICamApiViewManager> managerCom, ComWrapper<ICamApiVisualObject>? parent = null)
```

#### Parameters

`factoryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualisationFactory](CAMAPI.ViewPort.ICamApiVisualisationFactory.md)\>

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewManager](CAMAPI.ViewPort.ICamApiViewManager.md)\>

`parent` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)\>?

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)\>

### <a id="CAMAPI_DotnetHelper_VisualisationFactoryHelper_EnumerateVisualObjects_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualisationFactory__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewManager__"></a> EnumerateVisualObjects\(ComWrapper<ICamApiVisualisationFactory\>, ComWrapper<ICamApiViewManager\>\)

Enumerate the manager's visual objects depth-first. Each yielded wrapper is
disposed once enumeration advances, so do NOT wrap the loop variable in a
using; copy out what you need before the next iteration.

```csharp
public static IEnumerable<ComWrapper<ICamApiVisualObject>> EnumerateVisualObjects(this ComWrapper<ICamApiVisualisationFactory> factoryCom, ComWrapper<ICamApiViewManager> managerCom)
```

#### Parameters

`factoryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualisationFactory](CAMAPI.ViewPort.ICamApiVisualisationFactory.md)\>

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewManager](CAMAPI.ViewPort.ICamApiViewManager.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)\>\>

### <a id="CAMAPI_DotnetHelper_VisualisationFactoryHelper_RemoveVisualObject_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualisationFactory__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewManager__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualObject__"></a> RemoveVisualObject\(ComWrapper<ICamApiVisualisationFactory\>, ComWrapper<ICamApiViewManager\>, ComWrapper<ICamApiVisualObject\>\)

Remove a single visual object from the manager's scene (does not cascade to grouped children).

```csharp
public static void RemoveVisualObject(this ComWrapper<ICamApiVisualisationFactory> factoryCom, ComWrapper<ICamApiViewManager> managerCom, ComWrapper<ICamApiVisualObject> obj)
```

#### Parameters

`factoryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualisationFactory](CAMAPI.ViewPort.ICamApiVisualisationFactory.md)\>

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewManager](CAMAPI.ViewPort.ICamApiViewManager.md)\>

`obj` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)\>

