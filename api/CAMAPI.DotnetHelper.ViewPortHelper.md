# <a id="CAMAPI_DotnetHelper_ViewPortHelper"></a> Class ViewPortHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)

```csharp
public static class ViewPortHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ViewPortHelper](CAMAPI.DotnetHelper.ViewPortHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ViewPortHelper_AddMouseHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewPort__CAMAPI_ViewPort_ICamApiViewPortMouseHandler_"></a> AddMouseHandler\(ComWrapper<ICamApiViewPort\>, ICamApiViewPortMouseHandler\)

Start sending the mouse events of this viewport to the handler. The viewport
holds the handler until [RemoveMouseHandler(ComWrapper\<ICamApiViewPort\>, ICamApiViewPortMouseHandler)](CAMAPI.DotnetHelper.ViewPortHelper.md#CAMAPI_DotnetHelper_ViewPortHelper_RemoveMouseHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewPort__CAMAPI_ViewPort_ICamApiViewPortMouseHandler_).

```csharp
public static void AddMouseHandler(this ComWrapper<ICamApiViewPort> viewPortCom, ICamApiViewPortMouseHandler handler)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

`handler` [ICamApiViewPortMouseHandler](CAMAPI.ViewPort.ICamApiViewPortMouseHandler.md)

### <a id="CAMAPI_DotnetHelper_ViewPortHelper_GetCube_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewPort__"></a> GetCube\(ComWrapper<ICamApiViewPort\>\)

View cube

```csharp
public static ComWrapper<ICamApiViewCube> GetCube(this ComWrapper<ICamApiViewPort> viewPortCom)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewCube](CAMAPI.ViewCube.ICamApiViewCube.md)\>

### <a id="CAMAPI_DotnetHelper_ViewPortHelper_GetCurrentViewVector_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewPort__"></a> GetCurrentViewVector\(ComWrapper<ICamApiViewPort\>\)

Direction of the view in the global coordinate system: the unit vector
pointing from the scene towards the viewer. In a parallel view it is the
same for the whole viewport; in a perspective view it is the direction
of the ray through the current mouse position.

```csharp
public static TST3DPoint GetCurrentViewVector(this ComWrapper<ICamApiViewPort> viewPortCom)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_ViewPortHelper_GetMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewPort__"></a> GetMatrix\(ComWrapper<ICamApiViewPort\>\)

View port transformation matrix. Setting this property changes the view immediately.

```csharp
public static TST3DMatrix GetMatrix(this ComWrapper<ICamApiViewPort> viewPortCom)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_ViewPortHelper_GetScaleFactor_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewPort__"></a> GetScaleFactor\(ComWrapper<ICamApiViewPort\>\)

View port scale factor

```csharp
public static double GetScaleFactor(this ComWrapper<ICamApiViewPort> viewPortCom)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ViewPortHelper_GetViewBox_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewPort__"></a> GetViewBox\(ComWrapper<ICamApiViewPort\>\)

View port bounding box. Setting this property changes the view immediately.

```csharp
public static TST2DBox GetViewBox(this ComWrapper<ICamApiViewPort> viewPortCom)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

#### Returns

 [TST2DBox](STTypes.TST2DBox.md)

### <a id="CAMAPI_DotnetHelper_ViewPortHelper_GetViewManager_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewPort__"></a> GetViewManager\(ComWrapper<ICamApiViewPort\>\)

The view manager that owns this viewport's scene. All viewports of the
same manager render the same set of visual objects.

```csharp
public static ComWrapper<ICamApiViewManager> GetViewManager(this ComWrapper<ICamApiViewPort> viewPortCom)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewManager](CAMAPI.ViewPort.ICamApiViewManager.md)\>

### <a id="CAMAPI_DotnetHelper_ViewPortHelper_GetViewMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewPort__"></a> GetViewMode\(ComWrapper<ICamApiViewPort\>\)

View port rendering mode

```csharp
public static TViewPortViewMode GetViewMode(this ComWrapper<ICamApiViewPort> viewPortCom)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

#### Returns

 [TViewPortViewMode](CAMAPI.ViewPort.TViewPortViewMode.md)

### <a id="CAMAPI_DotnetHelper_ViewPortHelper_PickGeometryNodes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewPort__System_ReadOnlySpan_STTypes_TST2IPoint__"></a> PickGeometryNodes\(ComWrapper<ICamApiViewPort\>, ReadOnlySpan<TST2IPoint\>\)

Nodes of the geometry model under the points of the viewport, in one call: the points in client
coordinates of the viewport in device pixels. Throws on a refusal. See ICamApiViewPort.PickGeometryNodes.

```csharp
public static ComWrapper<ICamApiGeometryPickResult> PickGeometryNodes(this ComWrapper<ICamApiViewPort> viewPortCom, ReadOnlySpan<TST2IPoint> points)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

`points` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[TST2IPoint](STTypes.TST2IPoint.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryPickResult](CAMAPI.ViewPort.ICamApiGeometryPickResult.md)\>

### <a id="CAMAPI_DotnetHelper_ViewPortHelper_RemoveMouseHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewPort__CAMAPI_ViewPort_ICamApiViewPortMouseHandler_"></a> RemoveMouseHandler\(ComWrapper<ICamApiViewPort\>, ICamApiViewPortMouseHandler\)

Stop sending the mouse events of this viewport to the handler.

```csharp
public static void RemoveMouseHandler(this ComWrapper<ICamApiViewPort> viewPortCom, ICamApiViewPortMouseHandler handler)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

`handler` [ICamApiViewPortMouseHandler](CAMAPI.ViewPort.ICamApiViewPortMouseHandler.md)

### <a id="CAMAPI_DotnetHelper_ViewPortHelper_SaveFaceMap_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewPort__System_String_STTypes_TST3DMatrix_STTypes_TST2DBox_System_Int32_System_Int32_"></a> SaveFaceMap\(ComWrapper<ICamApiViewPort\>, string, TST3DMatrix, TST2DBox, int, int\)

Writes to the file the face map drawn off the screen with the camera given - matrix as Matrix of the viewport,
the edges of the map viewBox, width x height pixels - with the normal and the depth of every pixel; the view
stays as it is. Throws on a refusal. Read the file with [Read(string)](CAMAPI.DotnetHelper.FaceMapFile.md#CAMAPI_DotnetHelper_FaceMapFile_Read_System_String_); see
ICamApiViewPort.SaveFaceMap.

```csharp
public static void SaveFaceMap(this ComWrapper<ICamApiViewPort> viewPortCom, string fileName, TST3DMatrix matrix, TST2DBox viewBox, int width, int height)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`viewBox` [TST2DBox](STTypes.TST2DBox.md)

`width` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`height` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ViewPortHelper_ScreenToWorld_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewPort__System_Int32_System_Int32_System_Boolean_"></a> ScreenToWorld\(ComWrapper<ICamApiViewPort\>, int, int, bool\)

Point of the scene under a point of the viewport, in the global coordinate
system. Hit is false when nothing is drawn there; Point is then a point on
the ray under the screen point. See ICamApiViewPort.ScreenToWorld.

```csharp
public static (bool Hit, TST3DPoint Point) ScreenToWorld(this ComWrapper<ICamApiViewPort> viewPortCom, int x, int y, bool useSnap = false)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

`x` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`y` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`useSnap` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [Hit](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,sttypes.tst3dpoint\-.hit), [TST3DPoint](STTypes.TST3DPoint.md) [Point](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,sttypes.tst3dpoint\-.point)\)

### <a id="CAMAPI_DotnetHelper_ViewPortHelper_SetMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewPort__STTypes_TST3DMatrix_"></a> SetMatrix\(ComWrapper<ICamApiViewPort\>, TST3DMatrix\)

View port transformation matrix. Setting this property changes the view immediately.

```csharp
public static void SetMatrix(this ComWrapper<ICamApiViewPort> viewPortCom, TST3DMatrix value)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

`value` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_ViewPortHelper_SetMatrixFluently_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewPort__STTypes_TST3DMatrix_"></a> SetMatrixFluently\(ComWrapper<ICamApiViewPort\>, TST3DMatrix\)

Set view matrix fluently (with animation).

```csharp
public static void SetMatrixFluently(this ComWrapper<ICamApiViewPort> viewPortCom, TST3DMatrix matrix)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_ViewPortHelper_SetViewBox_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewPort__STTypes_TST2DBox_"></a> SetViewBox\(ComWrapper<ICamApiViewPort\>, TST2DBox\)

View port bounding box. Setting this property changes the view immediately.

```csharp
public static void SetViewBox(this ComWrapper<ICamApiViewPort> viewPortCom, TST2DBox value)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

`value` [TST2DBox](STTypes.TST2DBox.md)

### <a id="CAMAPI_DotnetHelper_ViewPortHelper_SetViewBoxFluently_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewPort__STTypes_TST2DBox_"></a> SetViewBoxFluently\(ComWrapper<ICamApiViewPort\>, TST2DBox\)

Set the view box fluently (with animation).

```csharp
public static void SetViewBoxFluently(this ComWrapper<ICamApiViewPort> viewPortCom, TST2DBox box)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

`box` [TST2DBox](STTypes.TST2DBox.md)

### <a id="CAMAPI_DotnetHelper_ViewPortHelper_ShowValueEditor_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewPort__STTypes_TST3DPoint_System_Double_CAMAPI_ViewPort_ICamApiValueEditorHandler_"></a> ShowValueEditor\(ComWrapper<ICamApiViewPort\>, TST3DPoint, double, ICamApiValueEditorHandler\)

Open the value field at the point of the scene with the initial value selected; what the user
types comes to the handler. Throws when the field cannot open. See ICamApiViewPort.ShowValueEditor.

```csharp
public static void ShowValueEditor(this ComWrapper<ICamApiViewPort> viewPortCom, TST3DPoint point, double initialValue, ICamApiValueEditorHandler handler)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

`point` [TST3DPoint](STTypes.TST3DPoint.md)

`initialValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

`handler` [ICamApiValueEditorHandler](CAMAPI.ViewPort.ICamApiValueEditorHandler.md)

### <a id="CAMAPI_DotnetHelper_ViewPortHelper_TryPickGeometryNodes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewPort__System_ReadOnlySpan_STTypes_TST2IPoint__CAMAPI_ResultStatus_TResultStatus__"></a> TryPickGeometryNodes\(ComWrapper<ICamApiViewPort\>, ReadOnlySpan<TST2IPoint\>, out TResultStatus\)

Nodes of the geometry model under the points of the viewport, in one call. Does not throw: the reason of a
refusal comes in status, and the result is then null.

```csharp
public static ComWrapper<ICamApiGeometryPickResult> TryPickGeometryNodes(this ComWrapper<ICamApiViewPort> viewPortCom, ReadOnlySpan<TST2IPoint> points, out TResultStatus status)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

`points` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[TST2IPoint](STTypes.TST2IPoint.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryPickResult](CAMAPI.ViewPort.ICamApiGeometryPickResult.md)\>

### <a id="CAMAPI_DotnetHelper_ViewPortHelper_TrySaveFaceMap_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewPort__System_String_STTypes_TST3DMatrix_STTypes_TST2DBox_System_Int32_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TrySaveFaceMap\(ComWrapper<ICamApiViewPort\>, string, TST3DMatrix, TST2DBox, int, int, out TResultStatus\)

Writes to the file the face map drawn off the screen with the camera given. Does not throw: the reason of a
refusal comes in status.

```csharp
public static void TrySaveFaceMap(this ComWrapper<ICamApiViewPort> viewPortCom, string fileName, TST3DMatrix matrix, TST2DBox viewBox, int width, int height, out TResultStatus status)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`viewBox` [TST2DBox](STTypes.TST2DBox.md)

`width` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`height` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_DotnetHelper_ViewPortHelper_TryShowValueEditor_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewPort__STTypes_TST3DPoint_System_Double_CAMAPI_ViewPort_ICamApiValueEditorHandler_CAMAPI_ResultStatus_TResultStatus__"></a> TryShowValueEditor\(ComWrapper<ICamApiViewPort\>, TST3DPoint, double, ICamApiValueEditorHandler, out TResultStatus\)

Open the value field at the point of the scene with the initial value selected; what the user
types comes to the handler. Does not throw: the reason of a refusal comes in status.

```csharp
public static void TryShowValueEditor(this ComWrapper<ICamApiViewPort> viewPortCom, TST3DPoint point, double initialValue, ICamApiValueEditorHandler handler, out TResultStatus status)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

`point` [TST3DPoint](STTypes.TST3DPoint.md)

`initialValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

`handler` [ICamApiValueEditorHandler](CAMAPI.ViewPort.ICamApiValueEditorHandler.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_DotnetHelper_ViewPortHelper_TryZoomToBox_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewPort__STTypes_TST3DBox_System_Double_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TryZoomToBox\(ComWrapper<ICamApiViewPort\>, TST3DBox, double, bool, out TResultStatus\)

Fit the view to the box in the global coordinate system. Does not throw: the reason of a refusal comes in
status.

```csharp
public static void TryZoomToBox(this ComWrapper<ICamApiViewPort> viewPortCom, TST3DBox box, double marginPercent, bool fluently, out TResultStatus status)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

`box` [TST3DBox](STTypes.TST3DBox.md)

`marginPercent` [double](https://learn.microsoft.com/dotnet/api/system.double)

`fluently` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_DotnetHelper_ViewPortHelper_ZoomAll_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewPort__System_Boolean_"></a> ZoomAll\(ComWrapper<ICamApiViewPort\>, bool\)

Zoom all

```csharp
public static void ZoomAll(this ComWrapper<ICamApiViewPort> viewPortCom, bool fluently)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

`fluently` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ViewPortHelper_ZoomToBox_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiViewPort__STTypes_TST3DBox_System_Double_System_Boolean_"></a> ZoomToBox\(ComWrapper<ICamApiViewPort\>, TST3DBox, double, bool\)

Fit the view to the box in the global coordinate system; marginPercent widens on each side the view
marginPercent 0 gives, in percent of its size. Throws on a refusal. See ICamApiViewPort.ZoomToBox.

```csharp
public static void ZoomToBox(this ComWrapper<ICamApiViewPort> viewPortCom, TST3DBox box, double marginPercent, bool fluently)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

`box` [TST3DBox](STTypes.TST3DBox.md)

`marginPercent` [double](https://learn.microsoft.com/dotnet/api/system.double)

`fluently` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

