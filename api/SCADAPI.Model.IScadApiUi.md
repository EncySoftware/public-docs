# <a id="SCADAPI_Model_IScadApiUi"></a> Interface IScadApiUi

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[Guid("8DDA2519-5CA8-46F2-AD7F-9725E43B67FE")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadApiUi
```

## Methods

### <a id="SCADAPI_Model_IScadApiUi_ActivateDrawing_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> ActivateDrawing\(long, out TResultStatus\)

```csharp
void ActivateDrawing(long DrawingId, out TResultStatus Status)
```

#### Parameters

`DrawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiUi_ActivatePlane_System_Int64_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> ActivatePlane\(long, long, out TResultStatus\)

```csharp
void ActivatePlane(long DrawingId, long PlaneId, out TResultStatus Status)
```

#### Parameters

`DrawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`PlaneId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiUi_GetFilterSelectable_SCADAPI_Model_TScadApiFilterKind_CAMAPI_ResultStatus_TResultStatus__"></a> GetFilterSelectable\(TScadApiFilterKind, out TResultStatus\)

```csharp
bool GetFilterSelectable(TScadApiFilterKind Kind, out TResultStatus Status)
```

#### Parameters

`Kind` [TScadApiFilterKind](SCADAPI.Model.TScadApiFilterKind.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiUi_GetFilterVisible_SCADAPI_Model_TScadApiFilterKind_CAMAPI_ResultStatus_TResultStatus__"></a> GetFilterVisible\(TScadApiFilterKind, out TResultStatus\)

```csharp
bool GetFilterVisible(TScadApiFilterKind Kind, out TResultStatus Status)
```

#### Parameters

`Kind` [TScadApiFilterKind](SCADAPI.Model.TScadApiFilterKind.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiUi_GetHighlighted_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> GetHighlighted\(long, out TResultStatus\)

```csharp
TScadApiObjectRef GetHighlighted(long DrawingId, out TResultStatus Status)
```

#### Parameters

`DrawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

### <a id="SCADAPI_Model_IScadApiUi_GetSelection_System_Int64_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetSelection\(long, int, out TResultStatus\)

```csharp
TScadApiObjectRef GetSelection(long DrawingId, int Index, out TResultStatus Status)
```

#### Parameters

`DrawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

### <a id="SCADAPI_Model_IScadApiUi_GetSelectionCount_System_Int64_CAMAPI_ResultStatus_TResultStatus__"></a> GetSelectionCount\(long, out TResultStatus\)

```csharp
int GetSelectionCount(long DrawingId, out TResultStatus Status)
```

#### Parameters

`DrawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADAPI_Model_IScadApiUi_GetUiContext_CAMAPI_ResultStatus_TResultStatus__"></a> GetUiContext\(out TResultStatus\)

```csharp
TScadApiUiContext GetUiContext(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiUiContext](SCADAPI.Model.TScadApiUiContext.md)

### <a id="SCADAPI_Model_IScadApiUi_OpenInspector_System_Int64_SCADAPI_Model_TScadApiObjectRef_CAMAPI_ResultStatus_TResultStatus__"></a> OpenInspector\(long, TScadApiObjectRef, out TResultStatus\)

```csharp
void OpenInspector(long DrawingId, TScadApiObjectRef Ref, out TResultStatus Status)
```

#### Parameters

`DrawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Ref` [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiUi_SetFilterSelectable_SCADAPI_Model_TScadApiFilterKind_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> SetFilterSelectable\(TScadApiFilterKind, bool, out TResultStatus\)

```csharp
void SetFilterSelectable(TScadApiFilterKind Kind, bool Value, out TResultStatus Status)
```

#### Parameters

`Kind` [TScadApiFilterKind](SCADAPI.Model.TScadApiFilterKind.md)

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiUi_SetFilterVisible_SCADAPI_Model_TScadApiFilterKind_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> SetFilterVisible\(TScadApiFilterKind, bool, out TResultStatus\)

```csharp
void SetFilterVisible(TScadApiFilterKind Kind, bool Value, out TResultStatus Status)
```

#### Parameters

`Kind` [TScadApiFilterKind](SCADAPI.Model.TScadApiFilterKind.md)

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiUi_SetHighlighted_System_Int64_SCADAPI_Model_TScadApiObjectRef_CAMAPI_ResultStatus_TResultStatus__"></a> SetHighlighted\(long, TScadApiObjectRef, out TResultStatus\)

```csharp
void SetHighlighted(long DrawingId, TScadApiObjectRef Ref, out TResultStatus Status)
```

#### Parameters

`DrawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Ref` [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiUi_SetSelection_System_Int64_SCADAPI_Model_TScadApiObjectRef_SCADAPI_Model_TScadApiSelectionAction_CAMAPI_ResultStatus_TResultStatus__"></a> SetSelection\(long, TScadApiObjectRef, TScadApiSelectionAction, out TResultStatus\)

```csharp
void SetSelection(long DrawingId, TScadApiObjectRef Ref, TScadApiSelectionAction Action, out TResultStatus Status)
```

#### Parameters

`DrawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Ref` [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

`Action` [TScadApiSelectionAction](SCADAPI.Model.TScadApiSelectionAction.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

