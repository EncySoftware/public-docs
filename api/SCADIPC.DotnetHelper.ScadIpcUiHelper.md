# <a id="SCADIPC_DotnetHelper_ScadIpcUiHelper"></a> Class ScadIpcUiHelper

Namespace: [SCADIPC.DotnetHelper](SCADIPC.DotnetHelper.md)  
Assembly: SCADIPC.DotnetHelper.dll  

Helpers of [IScadIpcUi](SCADIPC.Model.IScadIpcUi.md). Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md).

```csharp
public static class ScadIpcUiHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ScadIpcUiHelper](SCADIPC.DotnetHelper.ScadIpcUiHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADIPC_DotnetHelper_ScadIpcUiHelper_ActivateDrawing_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcUi__System_Int64_"></a> ActivateDrawing\(ComWrapper<IScadIpcUi\>, long\)

Activate an existing drawing in the active CAM project.

```csharp
public static void ActivateDrawing(this ComWrapper<IScadIpcUi> source, long drawingId)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcUi](SCADIPC.Model.IScadIpcUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcUiHelper_ActivatePlane_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcUi__System_Int64_System_Int64_"></a> ActivatePlane\(ComWrapper<IScadIpcUi\>, long, long\)

Activate a drawing and its plane. PlaneId = -1 selects Space.

```csharp
public static void ActivatePlane(this ComWrapper<IScadIpcUi> source, long drawingId, long planeId)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcUi](SCADIPC.Model.IScadIpcUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_DotnetHelper_ScadIpcUiHelper_GetHighlighted_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcUi__System_Int64_"></a> GetHighlighted\(ComWrapper<IScadIpcUi\>, long\)

Read the highlight in this drawing. Both object-reference IDs are
            -1 if it is inactive or no object is highlighted.

```csharp
public static TScadApiObjectRef GetHighlighted(this ComWrapper<IScadIpcUi> source, long drawingId)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcUi](SCADIPC.Model.IScadIpcUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcUiHelper_GetSelection_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcUi__System_Int64_System_Int32_"></a> GetSelection\(ComWrapper<IScadIpcUi\>, long, int\)

Read a selected object by zero-based index in an active drawing.
            The returned address belongs to DrawingId.

```csharp
public static TScadApiObjectRef GetSelection(this ComWrapper<IScadIpcUi> source, long drawingId, int index)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcUi](SCADIPC.Model.IScadIpcUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcUiHelper_GetSelectionCount_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcUi__System_Int64_"></a> GetSelectionCount\(ComWrapper<IScadIpcUi\>, long\)

Read the selection count; zero if this drawing is not active.

```csharp
public static int GetSelectionCount(this ComWrapper<IScadIpcUi> source, long drawingId)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcUi](SCADIPC.Model.IScadIpcUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcUiHelper_GetUiContext_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcUi__"></a> GetUiContext\(ComWrapper<IScadIpcUi\>\)

Read the active SCAD context in the active CAM project. Both IDs
            are -1 when no drawing is active; PlaneId is -1 for the Space control.

```csharp
public static TScadApiUiContext GetUiContext(this ComWrapper<IScadIpcUi> source)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcUi](SCADIPC.Model.IScadIpcUi.md)\>

#### Returns

 [TScadApiUiContext](SCADAPI.Model.TScadApiUiContext.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcUiHelper_OpenInspector_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcUi__System_Int64_SCADAPI_Model_TScadApiObjectRef_"></a> OpenInspector\(ComWrapper<IScadIpcUi\>, long, TScadApiObjectRef\)

Activate the object's drawing and owner, then load the native inspector.

```csharp
public static void OpenInspector(this ComWrapper<IScadIpcUi> source, long drawingId, TScadApiObjectRef @ref)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcUi](SCADIPC.Model.IScadIpcUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ref` [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcUiHelper_SetHighlighted_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcUi__System_Int64_SCADAPI_Model_TScadApiObjectRef_"></a> SetHighlighted\(ComWrapper<IScadIpcUi\>, long, TScadApiObjectRef\)

Highlight an object in the specified drawing. ObjectId = -1 clears
            its highlight without activating an inactive drawing.

```csharp
public static void SetHighlighted(this ComWrapper<IScadIpcUi> source, long drawingId, TScadApiObjectRef @ref)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcUi](SCADIPC.Model.IScadIpcUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ref` [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcUiHelper_SetSelection_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcUi__System_Int64_SCADAPI_Model_TScadApiObjectRef_SCADAPI_Model_TScadApiSelectionAction_"></a> SetSelection\(ComWrapper<IScadIpcUi\>, long, TScadApiObjectRef, TScadApiSelectionAction\)

Change native selection in the specified drawing. Clear ignores Ref;
            other actions address an object by its drawing-local plane and object IDs.

```csharp
public static void SetSelection(this ComWrapper<IScadIpcUi> source, long drawingId, TScadApiObjectRef @ref, TScadApiSelectionAction action)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcUi](SCADIPC.Model.IScadIpcUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ref` [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

`action` [TScadApiSelectionAction](SCADAPI.Model.TScadApiSelectionAction.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcUiHelper_TryActivateDrawing_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcUi__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryActivateDrawing\(ComWrapper<IScadIpcUi\>, long, out TResultStatus\)

```csharp
public static void TryActivateDrawing(this ComWrapper<IScadIpcUi> source, long drawingId, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcUi](SCADIPC.Model.IScadIpcUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcUiHelper_TryActivatePlane_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcUi__System_Int64_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryActivatePlane\(ComWrapper<IScadIpcUi\>, long, long, out TResultStatus\)

```csharp
public static void TryActivatePlane(this ComWrapper<IScadIpcUi> source, long drawingId, long planeId, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcUi](SCADIPC.Model.IScadIpcUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`planeId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcUiHelper_TryGetHighlighted_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcUi__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetHighlighted\(ComWrapper<IScadIpcUi\>, long, out TResultStatus\)

```csharp
public static TScadApiObjectRef TryGetHighlighted(this ComWrapper<IScadIpcUi> source, long drawingId, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcUi](SCADIPC.Model.IScadIpcUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcUiHelper_TryGetSelection_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcUi__System_Int64_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSelection\(ComWrapper<IScadIpcUi\>, long, int, out TResultStatus\)

```csharp
public static TScadApiObjectRef TryGetSelection(this ComWrapper<IScadIpcUi> source, long drawingId, int index, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcUi](SCADIPC.Model.IScadIpcUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcUiHelper_TryGetSelectionCount_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcUi__System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> TryGetSelectionCount\(ComWrapper<IScadIpcUi\>, long, out TResultStatus\)

```csharp
public static int TryGetSelectionCount(this ComWrapper<IScadIpcUi> source, long drawingId, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcUi](SCADIPC.Model.IScadIpcUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_DotnetHelper_ScadIpcUiHelper_TryGetUiContext_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcUi__CAMAPI_ResultStatus_TResultStatus__"></a> TryGetUiContext\(ComWrapper<IScadIpcUi\>, out TResultStatus\)

```csharp
public static TScadApiUiContext TryGetUiContext(this ComWrapper<IScadIpcUi> source, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcUi](SCADIPC.Model.IScadIpcUi.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiUiContext](SCADAPI.Model.TScadApiUiContext.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcUiHelper_TryOpenInspector_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcUi__System_Int64_SCADAPI_Model_TScadApiObjectRef_CAMAPI_ResultStatus_TResultStatus__"></a> TryOpenInspector\(ComWrapper<IScadIpcUi\>, long, TScadApiObjectRef, out TResultStatus\)

```csharp
public static void TryOpenInspector(this ComWrapper<IScadIpcUi> source, long drawingId, TScadApiObjectRef @ref, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcUi](SCADIPC.Model.IScadIpcUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ref` [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcUiHelper_TrySetHighlighted_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcUi__System_Int64_SCADAPI_Model_TScadApiObjectRef_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetHighlighted\(ComWrapper<IScadIpcUi\>, long, TScadApiObjectRef, out TResultStatus\)

```csharp
public static void TrySetHighlighted(this ComWrapper<IScadIpcUi> source, long drawingId, TScadApiObjectRef @ref, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcUi](SCADIPC.Model.IScadIpcUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ref` [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADIPC_DotnetHelper_ScadIpcUiHelper_TrySetSelection_CAMAPI_DotnetHelper_ComWrapper_SCADIPC_Model_IScadIpcUi__System_Int64_SCADAPI_Model_TScadApiObjectRef_SCADAPI_Model_TScadApiSelectionAction_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetSelection\(ComWrapper<IScadIpcUi\>, long, TScadApiObjectRef, TScadApiSelectionAction, out TResultStatus\)

```csharp
public static void TrySetSelection(this ComWrapper<IScadIpcUi> source, long drawingId, TScadApiObjectRef @ref, TScadApiSelectionAction action, out TResultStatus status)
```

#### Parameters

`source` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadIpcUi](SCADIPC.Model.IScadIpcUi.md)\>

`drawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ref` [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

`action` [TScadApiSelectionAction](SCADAPI.Model.TScadApiSelectionAction.md)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

