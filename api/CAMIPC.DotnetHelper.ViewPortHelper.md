# <a id="CAMIPC_DotnetHelper_ViewPortHelper"></a> Class ViewPortHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcViewPort](CAMIPC.ViewPort.ICamIpcViewPort.md)

```csharp
public static class ViewPortHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ViewPortHelper](CAMIPC.DotnetHelper.ViewPortHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ViewPortHelper_GetCurrentViewVector_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ViewPort_ICamIpcViewPort__"></a> GetCurrentViewVector\(ComWrapper<ICamIpcViewPort\>\)

Direction of the view in the global coordinate system: the unit vector
pointing from the scene towards the viewer. In a parallel view it is the
same for the whole viewport; in a perspective view it is the direction
of the ray through the current mouse position.

```csharp
public static TST3DPoint GetCurrentViewVector(this ComWrapper<ICamIpcViewPort> viewPortCom)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcViewPort](CAMIPC.ViewPort.ICamIpcViewPort.md)\>

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_DotnetHelper_ViewPortHelper_PickGeometryNodes_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ViewPort_ICamIpcViewPort__System_ReadOnlySpan_STTypes_TST2IPoint__"></a> PickGeometryNodes\(ComWrapper<ICamIpcViewPort\>, ReadOnlySpan<TST2IPoint\>\)

Nodes of the geometry model under the points of the viewport, in one call: the points in client
coordinates of the viewport in device pixels. Throws on a refusal. See ICamIpcViewPort.PickGeometryNodes.

```csharp
public static ComWrapper<ICamIpcGeometryPickResult> PickGeometryNodes(this ComWrapper<ICamIpcViewPort> viewPortCom, ReadOnlySpan<TST2IPoint> points)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcViewPort](CAMIPC.ViewPort.ICamIpcViewPort.md)\>

`points` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[TST2IPoint](STTypes.TST2IPoint.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryPickResult](CAMIPC.ViewPort.ICamIpcGeometryPickResult.md)\>

### <a id="CAMIPC_DotnetHelper_ViewPortHelper_SaveFaceMap_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ViewPort_ICamIpcViewPort__System_String_STTypes_TST3DMatrix_STTypes_TST2DBox_System_Int32_System_Int32_"></a> SaveFaceMap\(ComWrapper<ICamIpcViewPort\>, string, TST3DMatrix, TST2DBox, int, int\)

Writes to the file on the computer of the application the face map drawn off the screen with the camera given -
matrix as GetMatrix gives it, the edges of the map viewBox, width x height pixels - with the normal and the depth
of every pixel; the view stays as it is. Throws on a refusal. Read the file with [Read(string)](CAMAPI.DotnetHelper.FaceMapFile.md#CAMAPI_DotnetHelper_FaceMapFile_Read_System_String_);
see ICamIpcViewPort.SaveFaceMap.

```csharp
public static void SaveFaceMap(this ComWrapper<ICamIpcViewPort> viewPortCom, string fileName, TST3DMatrix matrix, TST2DBox viewBox, int width, int height)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcViewPort](CAMIPC.ViewPort.ICamIpcViewPort.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`viewBox` [TST2DBox](STTypes.TST2DBox.md)

`width` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`height` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ViewPortHelper_ScreenToWorld_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ViewPort_ICamIpcViewPort__System_Int32_System_Int32_System_Boolean_"></a> ScreenToWorld\(ComWrapper<ICamIpcViewPort\>, int, int, bool\)

Point of the scene under a point of the viewport, in the global coordinate
system. Hit is false when nothing is drawn there; Point is then a point on
the ray under the screen point. See ICamIpcViewPort.ScreenToWorld.

```csharp
public static (bool Hit, TST3DPoint Point) ScreenToWorld(this ComWrapper<ICamIpcViewPort> viewPortCom, int x, int y, bool useSnap = false)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcViewPort](CAMIPC.ViewPort.ICamIpcViewPort.md)\>

`x` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`y` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`useSnap` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [Hit](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,sttypes.tst3dpoint\-.hit), [TST3DPoint](STTypes.TST3DPoint.md) [Point](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,sttypes.tst3dpoint\-.point)\)

### <a id="CAMIPC_DotnetHelper_ViewPortHelper_ShowValueEditor_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ViewPort_ICamIpcViewPort__STTypes_TST3DPoint_System_Double_System_String_CAMIPC_EventHandler_ICamIpcEventHandler_CAMIPC_EventHandler_ICamIpcEventListener_"></a> ShowValueEditor\(ComWrapper<ICamIpcViewPort\>, TST3DPoint, double, string, ICamIpcEventHandler, ICamIpcEventListener?\)

Open the value field at the point of the scene with the initial value selected; the handler, which
implements ICamIpcHandlerValueEditor, gets the events of this field through the listener (the default
one when null). Throws when the field cannot open. See ICamIpcViewPort.ShowValueEditor.

```csharp
public static void ShowValueEditor(this ComWrapper<ICamIpcViewPort> viewPortCom, TST3DPoint point, double initialValue, string handlerIdent, ICamIpcEventHandler handler, ICamIpcEventListener? listener = null)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcViewPort](CAMIPC.ViewPort.ICamIpcViewPort.md)\>

`point` [TST3DPoint](STTypes.TST3DPoint.md)

`initialValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`handler` [ICamIpcEventHandler](CAMIPC.EventHandler.ICamIpcEventHandler.md)

`listener` [ICamIpcEventListener](CAMIPC.EventHandler.ICamIpcEventListener.md)?

### <a id="CAMIPC_DotnetHelper_ViewPortHelper_TryPickGeometryNodes_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ViewPort_ICamIpcViewPort__System_ReadOnlySpan_STTypes_TST2IPoint__CAMAPI_ResultStatus_TResultStatus__"></a> TryPickGeometryNodes\(ComWrapper<ICamIpcViewPort\>, ReadOnlySpan<TST2IPoint\>, out TResultStatus\)

Nodes of the geometry model under the points of the viewport, in one call. Does not throw: the reason of a
refusal comes in status, and the result is then null.

```csharp
public static ComWrapper<ICamIpcGeometryPickResult> TryPickGeometryNodes(this ComWrapper<ICamIpcViewPort> viewPortCom, ReadOnlySpan<TST2IPoint> points, out TResultStatus status)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcViewPort](CAMIPC.ViewPort.ICamIpcViewPort.md)\>

`points` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[TST2IPoint](STTypes.TST2IPoint.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryPickResult](CAMIPC.ViewPort.ICamIpcGeometryPickResult.md)\>

### <a id="CAMIPC_DotnetHelper_ViewPortHelper_TrySaveFaceMap_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ViewPort_ICamIpcViewPort__System_String_STTypes_TST3DMatrix_STTypes_TST2DBox_System_Int32_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TrySaveFaceMap\(ComWrapper<ICamIpcViewPort\>, string, TST3DMatrix, TST2DBox, int, int, out TResultStatus\)

Writes to the file the face map drawn off the screen with the camera given. Does not throw: the reason of a
refusal comes in status.

```csharp
public static void TrySaveFaceMap(this ComWrapper<ICamIpcViewPort> viewPortCom, string fileName, TST3DMatrix matrix, TST2DBox viewBox, int width, int height, out TResultStatus status)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcViewPort](CAMIPC.ViewPort.ICamIpcViewPort.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

`viewBox` [TST2DBox](STTypes.TST2DBox.md)

`width` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`height` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_DotnetHelper_ViewPortHelper_TryShowValueEditor_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ViewPort_ICamIpcViewPort__STTypes_TST3DPoint_System_Double_System_String_CAMIPC_EventHandler_ICamIpcEventHandler_CAMIPC_EventHandler_ICamIpcEventListener_CAMAPI_ResultStatus_TResultStatus__"></a> TryShowValueEditor\(ComWrapper<ICamIpcViewPort\>, TST3DPoint, double, string, ICamIpcEventHandler, ICamIpcEventListener?, out TResultStatus\)

Open the value field at the point of the scene with the initial value selected. Does not throw:
the reason of a refusal comes in status.

```csharp
public static void TryShowValueEditor(this ComWrapper<ICamIpcViewPort> viewPortCom, TST3DPoint point, double initialValue, string handlerIdent, ICamIpcEventHandler handler, ICamIpcEventListener? listener, out TResultStatus status)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcViewPort](CAMIPC.ViewPort.ICamIpcViewPort.md)\>

`point` [TST3DPoint](STTypes.TST3DPoint.md)

`initialValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`handler` [ICamIpcEventHandler](CAMIPC.EventHandler.ICamIpcEventHandler.md)

`listener` [ICamIpcEventListener](CAMIPC.EventHandler.ICamIpcEventListener.md)?

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_DotnetHelper_ViewPortHelper_TryZoomToBox_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ViewPort_ICamIpcViewPort__STTypes_TST3DBox_System_Double_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TryZoomToBox\(ComWrapper<ICamIpcViewPort\>, TST3DBox, double, bool, out TResultStatus\)

Fit the view to the box in the global coordinate system. Does not throw: the reason of a refusal comes in
status.

```csharp
public static void TryZoomToBox(this ComWrapper<ICamIpcViewPort> viewPortCom, TST3DBox box, double marginPercent, bool fluently, out TResultStatus status)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcViewPort](CAMIPC.ViewPort.ICamIpcViewPort.md)\>

`box` [TST3DBox](STTypes.TST3DBox.md)

`marginPercent` [double](https://learn.microsoft.com/dotnet/api/system.double)

`fluently` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_DotnetHelper_ViewPortHelper_ZoomToBox_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ViewPort_ICamIpcViewPort__STTypes_TST3DBox_System_Double_System_Boolean_"></a> ZoomToBox\(ComWrapper<ICamIpcViewPort\>, TST3DBox, double, bool\)

Fit the view to the box in the global coordinate system; marginPercent widens on each side the view
marginPercent 0 gives, in percent of its size. Throws on a refusal. See ICamIpcViewPort.ZoomToBox.

```csharp
public static void ZoomToBox(this ComWrapper<ICamIpcViewPort> viewPortCom, TST3DBox box, double marginPercent, bool fluently)
```

#### Parameters

`viewPortCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcViewPort](CAMIPC.ViewPort.ICamIpcViewPort.md)\>

`box` [TST3DBox](STTypes.TST3DBox.md)

`marginPercent` [double](https://learn.microsoft.com/dotnet/api/system.double)

`fluently` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

