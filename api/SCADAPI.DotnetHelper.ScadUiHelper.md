# <a id="SCADAPI_DotnetHelper_ScadUiHelper"></a> Class ScadUiHelper

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

SCAD UI services for the active CAM project. Call on the main thread.

```csharp
public static class ScadUiHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadUiHelper](SCADAPI.DotnetHelper.ScadUiHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_ActivateDrawing_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__System_Int64_"></a> ActivateDrawing\(ComWrapper<IScadApiUi\>, long\)

Make a drawing active; this intentionally changes the SCAD UI context.

```csharp
public static void ActivateDrawing(this ComWrapper<IScadApiUi> source, long drawingId)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_ActivatePlane_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__System_Int64_System_Int64_"></a> ActivatePlane\(ComWrapper<IScadApiUi\>, long, long\)

Make a plane active. Pass -1 to activate the drawing's Space control.

```csharp
public static void ActivatePlane(this ComWrapper<IScadApiUi> source, long drawingId, long planeId)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_ClearHighlighted_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__System_Int64_"></a> ClearHighlighted\(ComWrapper<IScadApiUi\>, long\)

Clear this drawing's highlight without activating an inactive drawing.

```csharp
public static void ClearHighlighted(this ComWrapper<IScadApiUi> source, long drawingId)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_ClearSelection_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__System_Int64_"></a> ClearSelection\(ComWrapper<IScadApiUi\>, long\)

Activate the specified drawing and clear its native selection.

```csharp
public static void ClearSelection(this ComWrapper<IScadApiUi> source, long drawingId)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_GetFilterSelectable_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__SCADAPI_Model_TScadApiFilterKind_"></a> GetFilterSelectable\(ComWrapper<IScadApiUi\>, TScadApiFilterKind\)

Read the current runtime Select filters selectable state.

```csharp
public static bool GetFilterSelectable(this ComWrapper<IScadApiUi> source, TScadApiFilterKind kind)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`kind` [TScadApiFilterKind](SCADAPI.Model.TScadApiFilterKind.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_GetFilterVisible_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__SCADAPI_Model_TScadApiFilterKind_"></a> GetFilterVisible\(ComWrapper<IScadApiUi\>, TScadApiFilterKind\)

Read the current runtime Select filters visible state.

```csharp
public static bool GetFilterVisible(this ComWrapper<IScadApiUi> source, TScadApiFilterKind kind)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`kind` [TScadApiFilterKind](SCADAPI.Model.TScadApiFilterKind.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_GetHighlighted_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__System_Int64_"></a> GetHighlighted\(ComWrapper<IScadApiUi\>, long\)

Read the drawing's highlight; both IDs are -1 when no object is highlighted.

```csharp
public static TScadApiObjectRef GetHighlighted(this ComWrapper<IScadApiUi> source, long drawingId)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_GetSelection_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__System_Int64_System_Int32_"></a> GetSelection\(ComWrapper<IScadApiUi\>, long, int\)

Read a selected object in the active drawing by zero-based index.

```csharp
public static TScadApiObjectRef GetSelection(this ComWrapper<IScadApiUi> source, long drawingId, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_GetSelectionCount_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__System_Int64_"></a> GetSelectionCount\(ComWrapper<IScadApiUi\>, long\)

Read the selection count; zero if the specified drawing is inactive.

```csharp
public static int GetSelectionCount(this ComWrapper<IScadApiUi> source, long drawingId)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_GetUiContext_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__"></a> GetUiContext\(ComWrapper<IScadApiUi\>\)

Read the active drawing and 2D plane. PlaneId is -1 when no plane is active.

```csharp
public static TScadApiUiContext GetUiContext(this ComWrapper<IScadApiUi> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

#### Returns

 [TScadApiUiContext](SCADAPI.Model.TScadApiUiContext.md)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_OpenInspector_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__System_Int64_SCADAPI_Model_TScadApiObjectRef_"></a> OpenInspector\(ComWrapper<IScadApiUi\>, long, TScadApiObjectRef\)

Activate the object owner and load the native SCAD inspector.

```csharp
public static void OpenInspector(this ComWrapper<IScadApiUi> source, long drawingId, TScadApiObjectRef reference)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`reference` [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_SetFilterSelectable_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__SCADAPI_Model_TScadApiFilterKind_System_Boolean_"></a> SetFilterSelectable\(ComWrapper<IScadApiUi\>, TScadApiFilterKind, bool\)

Change the current runtime Select filters selectable state.

```csharp
public static void SetFilterSelectable(this ComWrapper<IScadApiUi> source, TScadApiFilterKind kind, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`kind` [TScadApiFilterKind](SCADAPI.Model.TScadApiFilterKind.md)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_SetFilterVisible_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__SCADAPI_Model_TScadApiFilterKind_System_Boolean_"></a> SetFilterVisible\(ComWrapper<IScadApiUi\>, TScadApiFilterKind, bool\)

Change the current runtime Select filters visible state.

```csharp
public static void SetFilterVisible(this ComWrapper<IScadApiUi> source, TScadApiFilterKind kind, bool value)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`kind` [TScadApiFilterKind](SCADAPI.Model.TScadApiFilterKind.md)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_SetHighlighted_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__System_Int64_SCADAPI_Model_TScadApiObjectRef_"></a> SetHighlighted\(ComWrapper<IScadApiUi\>, long, TScadApiObjectRef\)

Highlight an object addressed within the specified drawing.

```csharp
public static void SetHighlighted(this ComWrapper<IScadApiUi> source, long drawingId, TScadApiObjectRef reference)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`reference` [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_SetSelection_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__System_Int64_SCADAPI_Model_TScadApiObjectRef_SCADAPI_Model_TScadApiSelectionAction_"></a> SetSelection\(ComWrapper<IScadApiUi\>, long, TScadApiObjectRef, TScadApiSelectionAction\)

Change native selection using an address local to the specified drawing.

```csharp
public static void SetSelection(this ComWrapper<IScadApiUi> source, long drawingId, TScadApiObjectRef reference, TScadApiSelectionAction action)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`reference` [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

`action` [TScadApiSelectionAction](SCADAPI.Model.TScadApiSelectionAction.md)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_TryActivateDrawing_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryActivateDrawing\(ComWrapper<IScadApiUi\>, long, out TResultStatus\)

Activate a drawing in the active CAM project and return the operation status.

```csharp
public static void TryActivateDrawing(this ComWrapper<IScadApiUi> source, long drawingId, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_TryActivatePlane_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__System_Int64_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryActivatePlane\(ComWrapper<IScadApiUi\>, long, long, out TResultStatus\)

Activate the specified drawing and plane and return the operation status.

```csharp
public static void TryActivatePlane(this ComWrapper<IScadApiUi> source, long drawingId, long planeId, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_TryGetFilterSelectable_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__SCADAPI_Model_TScadApiFilterKind_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFilterSelectable\(ComWrapper<IScadApiUi\>, TScadApiFilterKind, out TResultStatus\)

Read the current runtime Select filters selectable state and return the operation status.

```csharp
public static bool TryGetFilterSelectable(this ComWrapper<IScadApiUi> source, TScadApiFilterKind kind, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`kind` [TScadApiFilterKind](SCADAPI.Model.TScadApiFilterKind.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_TryGetFilterVisible_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__SCADAPI_Model_TScadApiFilterKind_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetFilterVisible\(ComWrapper<IScadApiUi\>, TScadApiFilterKind, out TResultStatus\)

Read the current runtime Select filters visible state and return the operation status.

```csharp
public static bool TryGetFilterVisible(this ComWrapper<IScadApiUi> source, TScadApiFilterKind kind, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`kind` [TScadApiFilterKind](SCADAPI.Model.TScadApiFilterKind.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_TryGetHighlighted_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetHighlighted\(ComWrapper<IScadApiUi\>, long, out TResultStatus\)

Read the drawing's highlight and return the operation status.

```csharp
public static TScadApiObjectRef TryGetHighlighted(this ComWrapper<IScadApiUi> source, long drawingId, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_TryGetSelection_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__System_Int64_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSelection\(ComWrapper<IScadApiUi\>, long, int, out TResultStatus\)

Read a selected object and return the operation status.

```csharp
public static TScadApiObjectRef TryGetSelection(this ComWrapper<IScadApiUi> source, long drawingId, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_TryGetSelectionCount_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSelectionCount\(ComWrapper<IScadApiUi\>, long, out TResultStatus\)

Read the selection count and return the operation status.

```csharp
public static int TryGetSelectionCount(this ComWrapper<IScadApiUi> source, long drawingId, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_TryGetUiContext_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetUiContext\(ComWrapper<IScadApiUi\>, out TResultStatus\)

Read the active SCAD context and return the operation status.

```csharp
public static TScadApiUiContext TryGetUiContext(this ComWrapper<IScadApiUi> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiUiContext](SCADAPI.Model.TScadApiUiContext.md)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_TryOpenInspector_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__System_Int64_SCADAPI_Model_TScadApiObjectRef_CAMAPI_ResultStatus_TResultStatus__"></a> TryOpenInspector\(ComWrapper<IScadApiUi\>, long, TScadApiObjectRef, out TResultStatus\)

Activate the owner, load the native inspector and return the operation status.

```csharp
public static void TryOpenInspector(this ComWrapper<IScadApiUi> source, long drawingId, TScadApiObjectRef reference, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`reference` [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_TrySetFilterSelectable_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__SCADAPI_Model_TScadApiFilterKind_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFilterSelectable\(ComWrapper<IScadApiUi\>, TScadApiFilterKind, bool, out TResultStatus\)

Change the current runtime Select filters selectable state and return the operation status.

```csharp
public static void TrySetFilterSelectable(this ComWrapper<IScadApiUi> source, TScadApiFilterKind kind, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`kind` [TScadApiFilterKind](SCADAPI.Model.TScadApiFilterKind.md)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_TrySetFilterVisible_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__SCADAPI_Model_TScadApiFilterKind_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetFilterVisible\(ComWrapper<IScadApiUi\>, TScadApiFilterKind, bool, out TResultStatus\)

Change the current runtime Select filters visible state and return the operation status.

```csharp
public static void TrySetFilterVisible(this ComWrapper<IScadApiUi> source, TScadApiFilterKind kind, bool value, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`kind` [TScadApiFilterKind](SCADAPI.Model.TScadApiFilterKind.md)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_TrySetHighlighted_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__System_Int64_SCADAPI_Model_TScadApiObjectRef_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetHighlighted\(ComWrapper<IScadApiUi\>, long, TScadApiObjectRef, out TResultStatus\)

Change the drawing's highlight and return the operation status.

```csharp
public static void TrySetHighlighted(this ComWrapper<IScadApiUi> source, long drawingId, TScadApiObjectRef reference, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`reference` [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_DotnetHelper_ScadUiHelper_TrySetSelection_CAMAPI_DotnetHelper_ComWrapper_SCADAPI_Model_IScadApiUi__System_Int64_SCADAPI_Model_TScadApiObjectRef_SCADAPI_Model_TScadApiSelectionAction_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetSelection\(ComWrapper<IScadApiUi\>, long, TScadApiObjectRef, TScadApiSelectionAction, out TResultStatus\)

Change native selection and return the operation status.

```csharp
public static void TrySetSelection(this ComWrapper<IScadApiUi> source, long drawingId, TScadApiObjectRef reference, TScadApiSelectionAction action, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiUi](SCADAPI.Model.IScadApiUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`reference` [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

`action` [TScadApiSelectionAction](SCADAPI.Model.TScadApiSelectionAction.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

