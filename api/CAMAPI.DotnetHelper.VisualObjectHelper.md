# <a id="CAMAPI_DotnetHelper_VisualObjectHelper"></a> Class VisualObjectHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md) and its aspects
([ICamApiRenderableVO](CAMAPI.ViewPort.ICamApiRenderableVO.md), [ICamApiInteractiveVO](CAMAPI.ViewPort.ICamApiInteractiveVO.md)).

```csharp
public static class VisualObjectHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[VisualObjectHelper](CAMAPI.DotnetHelper.VisualObjectHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_AddHotSpot_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiInteractiveVO__STTypes_TST3DPoint_"></a> AddHotSpot\(ComWrapper<ICamApiInteractiveVO\>, TST3DPoint\)

Add a draggable handle; returns the handle id used in callbacks.

```csharp
public static int AddHotSpot(this ComWrapper<ICamApiInteractiveVO> com, TST3DPoint p)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInteractiveVO](CAMAPI.ViewPort.ICamApiInteractiveVO.md)\>

`p` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_AddInstance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiInstancedVO__STTypes_TST3DMatrix_"></a> AddInstance\(ComWrapper<ICamApiInstancedVO\>, TST3DMatrix\)

Add a placement (a transform on top of the object's own) at which the mesh is drawn again.

```csharp
public static void AddInstance(this ComWrapper<ICamApiInstancedVO> com, TST3DMatrix transform)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInstancedVO](CAMAPI.ViewPort.ICamApiInstancedVO.md)\>

`transform` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_AddLabel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiTextVO__STTypes_TST3DPoint_System_String_"></a> AddLabel\(ComWrapper<ICamApiTextVO\>, TST3DPoint, string\)

Add a text label at a point of the scene. The label faces the screen, keeps
its size at any zoom and is drawn on top of the geometry.

```csharp
public static ComWrapper<ICamApiTextLabel> AddLabel(this ComWrapper<ICamApiTextVO> com, TST3DPoint p, string text)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTextVO](CAMAPI.ViewPort.ICamApiTextVO.md)\>

`p` [TST3DPoint](STTypes.TST3DPoint.md)

`text` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTextLabel](CAMAPI.ViewPort.ICamApiTextLabel.md)\>

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_AddMesh_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiRenderableVO__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMeshBuilder__"></a> AddMesh\(ComWrapper<ICamApiRenderableVO\>, ComWrapper<ICamApiMeshBuilder\>\)

Append a prebuilt mesh in one call using the current color (cached on the GPU).

```csharp
public static void AddMesh(this ComWrapper<ICamApiRenderableVO> com, ComWrapper<ICamApiMeshBuilder> builder)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRenderableVO](CAMAPI.ViewPort.ICamApiRenderableVO.md)\>

`builder` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMeshBuilder](CAMAPI.ViewPort.ICamApiMeshBuilder.md)\>

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_AddPolyline_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiRenderableVO__System_ReadOnlySpan_System_Double__System_Boolean_"></a> AddPolyline\(ComWrapper<ICamApiRenderableVO\>, ReadOnlySpan<double\>, bool\)

Add a whole polyline in one call (X,Y,Z per point), the bulk alternative to
BeginPolyline + per-point AddPolylinePoint + EndPolyline - the fast path for
large contours. closed connects the last point to the first. The span is
pinned for the duration of the call; the kernel copies the data.

```csharp
public static void AddPolyline(this ComWrapper<ICamApiRenderableVO> com, ReadOnlySpan<double> coords, bool closed)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRenderableVO](CAMAPI.ViewPort.ICamApiRenderableVO.md)\>

`coords` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[double](https://learn.microsoft.com/dotnet/api/system.double)\>

`closed` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_AddPolylinePoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiRenderableVO__STTypes_TST3DPoint_"></a> AddPolylinePoint\(ComWrapper<ICamApiRenderableVO\>, TST3DPoint\)

Add a point to the current polyline.

```csharp
public static void AddPolylinePoint(this ComWrapper<ICamApiRenderableVO> com, TST3DPoint p)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRenderableVO](CAMAPI.ViewPort.ICamApiRenderableVO.md)\>

`p` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_AsCustomPass_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualObject__"></a> AsCustomPass\(ComWrapper<ICamApiVisualObject\>\)

Render-pass aspect (overlay / transparency) of this object, or a null wrapper
if it has none (e.g. a gizmo). Shares the source's RCW - do not use past the
source wrapper's lifetime.

```csharp
public static ComWrapper<ICamApiCustomPassVO> AsCustomPass(this ComWrapper<ICamApiVisualObject> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomPassVO](CAMAPI.ViewPort.ICamApiCustomPassVO.md)\>

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_AsGizmo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualObject__"></a> AsGizmo\(ComWrapper<ICamApiVisualObject\>\)

Manipulator aspect of this object, or a null wrapper if it is not a gizmo.
Shares the source's RCW - do not use past the source wrapper's lifetime.

```csharp
public static ComWrapper<ICamApiGizmo> AsGizmo(this ComWrapper<ICamApiVisualObject> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGizmo](CAMAPI.ViewPort.ICamApiGizmo.md)\>

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_AsInstanced_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualObject__"></a> AsInstanced\(ComWrapper<ICamApiVisualObject\>\)

Instancing aspect (draw the object's mesh at several placements) of this
object, or a null wrapper if it has none (e.g. a gizmo). Shares the source's
RCW - do not use past the source wrapper's lifetime.

```csharp
public static ComWrapper<ICamApiInstancedVO> AsInstanced(this ComWrapper<ICamApiVisualObject> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInstancedVO](CAMAPI.ViewPort.ICamApiInstancedVO.md)\>

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_AsInteractive_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualObject__"></a> AsInteractive\(ComWrapper<ICamApiVisualObject\>\)

Interactivity aspect (selection, hotspots) of this object, or a null wrapper
if it has none (e.g. a gizmo). Shares the source's RCW - do not use past the
source wrapper's lifetime.

```csharp
public static ComWrapper<ICamApiInteractiveVO> AsInteractive(this ComWrapper<ICamApiVisualObject> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInteractiveVO](CAMAPI.ViewPort.ICamApiInteractiveVO.md)\>

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_AsMaterial_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualObject__"></a> AsMaterial\(ComWrapper<ICamApiVisualObject\>\)

Material aspect (face lighting model) of this object, or a null wrapper if it
has none (e.g. a gizmo). Shares the source's RCW - do not use past the source
wrapper's lifetime.

```csharp
public static ComWrapper<ICamApiMaterialVO> AsMaterial(this ComWrapper<ICamApiVisualObject> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMaterialVO](CAMAPI.ViewPort.ICamApiMaterialVO.md)\>

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_AsRenderable_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualObject__"></a> AsRenderable\(ComWrapper<ICamApiVisualObject\>\)

Drawable content aspect (color, meshes, polylines) of this object, or a null
wrapper if it has none (e.g. a gizmo). Shares the source's RCW - do not use
past the source wrapper's lifetime.

```csharp
public static ComWrapper<ICamApiRenderableVO> AsRenderable(this ComWrapper<ICamApiVisualObject> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRenderableVO](CAMAPI.ViewPort.ICamApiRenderableVO.md)\>

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_AsShaded_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualObject__"></a> AsShaded\(ComWrapper<ICamApiVisualObject\>\)

Custom-shading aspect (typed uniforms fed to the built-in face shader) of this
object, or a null wrapper if it has none (e.g. a gizmo). Shares the source's
RCW - do not use past the source wrapper's lifetime.

```csharp
public static ComWrapper<ICamApiShadedVO> AsShaded(this ComWrapper<ICamApiVisualObject> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShadedVO](CAMAPI.ViewPort.ICamApiShadedVO.md)\>

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_AsText_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualObject__"></a> AsText\(ComWrapper<ICamApiVisualObject\>\)

Text aspect (labels attached to scene points) of this object, or a null
wrapper if it has none (e.g. a gizmo). Shares the source's RCW - do not use
past the source wrapper's lifetime.

```csharp
public static ComWrapper<ICamApiTextVO> AsText(this ComWrapper<ICamApiVisualObject> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTextVO](CAMAPI.ViewPort.ICamApiTextVO.md)\>

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_AsTextured_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualObject__"></a> AsTextured\(ComWrapper<ICamApiVisualObject\>\)

Texture aspect (image mapped onto faces via UV) of this object, or a null
wrapper if it has none (e.g. a gizmo). Shares the source's RCW - do not use
past the source wrapper's lifetime.

```csharp
public static ComWrapper<ICamApiTexturedVO> AsTextured(this ComWrapper<ICamApiVisualObject> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTexturedVO](CAMAPI.ViewPort.ICamApiTexturedVO.md)\>

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_BeginPolyline_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiRenderableVO__System_Boolean_"></a> BeginPolyline\(ComWrapper<ICamApiRenderableVO\>, bool\)

Begin a polyline (closed connects the last point to the first).

```csharp
public static void BeginPolyline(this ComWrapper<ICamApiRenderableVO> com, bool closed)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRenderableVO](CAMAPI.ViewPort.ICamApiRenderableVO.md)\>

`closed` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiRenderableVO__"></a> Clear\(ComWrapper<ICamApiRenderableVO\>\)

Drop all primitives so the object's content can be rebuilt.

```csharp
public static void Clear(this ComWrapper<ICamApiRenderableVO> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRenderableVO](CAMAPI.ViewPort.ICamApiRenderableVO.md)\>

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_ClearHotSpots_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiInteractiveVO__"></a> ClearHotSpots\(ComWrapper<ICamApiInteractiveVO\>\)

Remove all handles from this object.

```csharp
public static void ClearHotSpots(this ComWrapper<ICamApiInteractiveVO> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInteractiveVO](CAMAPI.ViewPort.ICamApiInteractiveVO.md)\>

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_ClearInstances_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiInstancedVO__"></a> ClearInstances\(ComWrapper<ICamApiInstancedVO\>\)

Remove all instance placements so the object draws once at its own transform.

```csharp
public static void ClearInstances(this ComWrapper<ICamApiInstancedVO> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInstancedVO](CAMAPI.ViewPort.ICamApiInstancedVO.md)\>

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_ClearLabels_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiTextVO__"></a> ClearLabels\(ComWrapper<ICamApiTextVO\>\)

Remove all labels of the object.

```csharp
public static void ClearLabels(this ComWrapper<ICamApiTextVO> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTextVO](CAMAPI.ViewPort.ICamApiTextVO.md)\>

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_EndPolyline_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiRenderableVO__"></a> EndPolyline\(ComWrapper<ICamApiRenderableVO\>\)

Finish the current polyline.

```csharp
public static void EndPolyline(this ComWrapper<ICamApiRenderableVO> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRenderableVO](CAMAPI.ViewPort.ICamApiRenderableVO.md)\>

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_GetInstanceCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiInstancedVO__"></a> GetInstanceCount\(ComWrapper<ICamApiInstancedVO\>\)

Number of instance placements currently added.

```csharp
public static int GetInstanceCount(this ComWrapper<ICamApiInstancedVO> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInstancedVO](CAMAPI.ViewPort.ICamApiInstancedVO.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_GetLineWidth_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiRenderableVO__"></a> GetLineWidth\(ComWrapper<ICamApiRenderableVO\>\)

Width of the object's polylines in pixels of the screen at 100% display scale.

```csharp
public static double GetLineWidth(this ComWrapper<ICamApiRenderableVO> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRenderableVO](CAMAPI.ViewPort.ICamApiRenderableVO.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_GetOffset_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiTextLabel__"></a> GetOffset\(ComWrapper<ICamApiTextLabel\>\)

Shift of the text on screen from its point, in pixels at 100% display scale: right and up.

```csharp
public static (int X, int Y) GetOffset(this ComWrapper<ICamApiTextLabel> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTextLabel](CAMAPI.ViewPort.ICamApiTextLabel.md)\>

#### Returns

 \([int](https://learn.microsoft.com/dotnet/api/system.int32) [X](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.int32,system.int32\-.x), [int](https://learn.microsoft.com/dotnet/api/system.int32) [Y](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.int32,system.int32\-.y)\)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_GetPosition_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiTextLabel__"></a> GetPosition\(ComWrapper<ICamApiTextLabel\>\)

Point of the scene the label is attached to.

```csharp
public static TST3DPoint GetPosition(this ComWrapper<ICamApiTextLabel> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTextLabel](CAMAPI.ViewPort.ICamApiTextLabel.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_GetText_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiTextLabel__"></a> GetText\(ComWrapper<ICamApiTextLabel\>\)

Text of the label; line breaks split it into lines.

```csharp
public static string GetText(this ComWrapper<ICamApiTextLabel> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTextLabel](CAMAPI.ViewPort.ICamApiTextLabel.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_GetTransform_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualObject__"></a> GetTransform\(ComWrapper<ICamApiVisualObject\>\)

Object placement transform.

```csharp
public static TST3DMatrix GetTransform(this ComWrapper<ICamApiVisualObject> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_GetUseSnapOnDrag_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiInteractiveVO__"></a> GetUseSnapOnDrag\(ComWrapper<ICamApiInteractiveVO\>\)

A dragged handle goes to the snapped scene point under the cursor instead of the ground (Z=0) plane.

```csharp
public static bool GetUseSnapOnDrag(this ComWrapper<ICamApiInteractiveVO> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInteractiveVO](CAMAPI.ViewPort.ICamApiInteractiveVO.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_MaterialID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMaterialVO__"></a> MaterialID\(ComWrapper<ICamApiMaterialVO\>\)

Material registry id the lit faces are drawn with; empty when none is set.

```csharp
public static string MaterialID(this ComWrapper<ICamApiMaterialVO> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMaterialVO](CAMAPI.ViewPort.ICamApiMaterialVO.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_SetColor_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiRenderableVO__System_Int32_System_Int32_System_Int32_System_Int32_"></a> SetColor\(ComWrapper<ICamApiRenderableVO\>, int, int, int, int\)

Set the current color (0..255) for subsequent primitives.

```csharp
public static void SetColor(this ComWrapper<ICamApiRenderableVO> com, int r, int g, int b, int a)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRenderableVO](CAMAPI.ViewPort.ICamApiRenderableVO.md)\>

`r` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`g` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`b` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`a` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_SetInteractionHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiInteractiveVO__CAMAPI_ViewPort_ICamApiViewInteractionHandler_"></a> SetInteractionHandler\(ComWrapper<ICamApiInteractiveVO\>, ICamApiViewInteractionHandler\)

Set the handler that receives hotspot drag events (null to detach).

```csharp
public static void SetInteractionHandler(this ComWrapper<ICamApiInteractiveVO> com, ICamApiViewInteractionHandler handler)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInteractiveVO](CAMAPI.ViewPort.ICamApiInteractiveVO.md)\>

`handler` [ICamApiViewInteractionHandler](CAMAPI.ViewPort.ICamApiViewInteractionHandler.md)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_SetLineWidth_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiRenderableVO__System_Double_"></a> SetLineWidth\(ComWrapper<ICamApiRenderableVO\>, double\)

Set the width of the object's polylines in pixels of the screen at 100% display scale; it stays the same at any zoom.

```csharp
public static void SetLineWidth(this ComWrapper<ICamApiRenderableVO> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRenderableVO](CAMAPI.ViewPort.ICamApiRenderableVO.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_SetLit_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMaterialVO__System_Boolean_"></a> SetLit\(ComWrapper<ICamApiMaterialVO\>, bool\)

Face lighting model: true = shaded by scene lights (default), false = flat/unlit.

```csharp
public static void SetLit(this ComWrapper<ICamApiMaterialVO> com, bool value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMaterialVO](CAMAPI.ViewPort.ICamApiMaterialVO.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_SetMaterialID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMaterialVO__System_String_"></a> SetMaterialID\(ComWrapper<ICamApiMaterialVO\>, string\)

Material registry id the lit faces are drawn with ('core/gunmetal'); empty = shading by Preset.

```csharp
public static void SetMaterialID(this ComWrapper<ICamApiMaterialVO> com, string value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMaterialVO](CAMAPI.ViewPort.ICamApiMaterialVO.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_SetOffset_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiTextLabel__System_Int32_System_Int32_"></a> SetOffset\(ComWrapper<ICamApiTextLabel\>, int, int\)

Shift of the text on screen from its point, in pixels at 100% display scale: right and up.

```csharp
public static void SetOffset(this ComWrapper<ICamApiTextLabel> com, int x, int y)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTextLabel](CAMAPI.ViewPort.ICamApiTextLabel.md)\>

`x` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`y` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_SetOverlay_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiCustomPassVO__System_Boolean_"></a> SetOverlay\(ComWrapper<ICamApiCustomPassVO\>, bool\)

Draw the faces on top of the scene with depth testing off.

```csharp
public static void SetOverlay(this ComWrapper<ICamApiCustomPassVO> com, bool value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomPassVO](CAMAPI.ViewPort.ICamApiCustomPassVO.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_SetPosition_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiTextLabel__STTypes_TST3DPoint_"></a> SetPosition\(ComWrapper<ICamApiTextLabel\>, TST3DPoint\)

Point of the scene the label is attached to.

```csharp
public static void SetPosition(this ComWrapper<ICamApiTextLabel> com, TST3DPoint value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTextLabel](CAMAPI.ViewPort.ICamApiTextLabel.md)\>

`value` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_SetPreset_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMaterialVO__CAMAPI_ViewPort_TCamApiMaterialPreset_"></a> SetPreset\(ComWrapper<ICamApiMaterialVO\>, TCamApiMaterialPreset\)

Built-in shading preset for lit faces (Standard by default); ignored when unlit.

```csharp
public static void SetPreset(this ComWrapper<ICamApiMaterialVO> com, TCamApiMaterialPreset value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMaterialVO](CAMAPI.ViewPort.ICamApiMaterialVO.md)\>

`value` [TCamApiMaterialPreset](CAMAPI.ViewPort.TCamApiMaterialPreset.md)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_SetSelectable_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiInteractiveVO__System_Boolean_"></a> SetSelectable\(ComWrapper<ICamApiInteractiveVO\>, bool\)

When set, the object can be picked by clicking its geometry.

```csharp
public static void SetSelectable(this ComWrapper<ICamApiInteractiveVO> com, bool value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInteractiveVO](CAMAPI.ViewPort.ICamApiInteractiveVO.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_SetSpecularWeight_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiShadedVO__System_Double_"></a> SetSpecularWeight\(ComWrapper<ICamApiShadedVO\>, double\)

Specular highlight strength of lit faces: 1.0 default, 0.0 fully diffuse, higher = stronger.

```csharp
public static void SetSpecularWeight(this ComWrapper<ICamApiShadedVO> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShadedVO](CAMAPI.ViewPort.ICamApiShadedVO.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_SetText_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiTextLabel__System_String_"></a> SetText\(ComWrapper<ICamApiTextLabel\>, string\)

Text of the label; line breaks split it into lines.

```csharp
public static void SetText(this ComWrapper<ICamApiTextLabel> com, string value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTextLabel](CAMAPI.ViewPort.ICamApiTextLabel.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_SetTextureFromFile_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiTexturedVO__System_String_"></a> SetTextureFromFile\(ComWrapper<ICamApiTexturedVO\>, string\)

Map an image file (PNG / JPG / BMP / TGA) onto the object's faces via their
UV coordinates; pass an empty path to drop the texture. Textured faces are
drawn unlit, modulated by the current color.

```csharp
public static void SetTextureFromFile(this ComWrapper<ICamApiTexturedVO> com, string filePath)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTexturedVO](CAMAPI.ViewPort.ICamApiTexturedVO.md)\>

`filePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_SetTransform_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualObject__STTypes_TST3DMatrix_"></a> SetTransform\(ComWrapper<ICamApiVisualObject\>, TST3DMatrix\)

Object placement transform.

```csharp
public static void SetTransform(this ComWrapper<ICamApiVisualObject> com, TST3DMatrix value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)\>

`value` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_SetTransparent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiCustomPassVO__System_Boolean_"></a> SetTransparent\(ComWrapper<ICamApiCustomPassVO\>, bool\)

Blend the faces with the framebuffer using the colour alpha.

```csharp
public static void SetTransparent(this ComWrapper<ICamApiCustomPassVO> com, bool value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomPassVO](CAMAPI.ViewPort.ICamApiCustomPassVO.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_SetUseSnapOnDrag_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiInteractiveVO__System_Boolean_"></a> SetUseSnapOnDrag\(ComWrapper<ICamApiInteractiveVO\>, bool\)

Drag handles to the snapped scene point under the cursor (true) or to the ground (Z=0) plane (false, default).

```csharp
public static void SetUseSnapOnDrag(this ComWrapper<ICamApiInteractiveVO> com, bool value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInteractiveVO](CAMAPI.ViewPort.ICamApiInteractiveVO.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_VisualObjectHelper_SetVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiVisualObject__System_Boolean_"></a> SetVisible\(ComWrapper<ICamApiVisualObject\>, bool\)

Object visibility.

```csharp
public static void SetVisible(this ComWrapper<ICamApiVisualObject> com, bool value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

