# <a id="SCADIPC_Model_IScadIpcUi"></a> Interface IScadIpcUi

Namespace: [SCADIPC.Model](SCADIPC.Model.md)  
Assembly: SCADIPC.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("633F0C04-64E7-5C99-8FBE-6BFEDA9F1B29")]
public interface IScadIpcUi
```

## Methods

### <a id="SCADIPC_Model_IScadIpcUi_ActivateDrawing_System_Int64_CAMIPC_ExecuteContext_TExecuteContext__"></a> ActivateDrawing\(long, ref TExecuteContext\)

```csharp
void ActivateDrawing(long DrawingId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`DrawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcUi_ActivatePlane_System_Int64_System_Int64_CAMIPC_ExecuteContext_TExecuteContext__"></a> ActivatePlane\(long, long, ref TExecuteContext\)

```csharp
void ActivatePlane(long DrawingId, long PlaneId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`DrawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`PlaneId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcUi_GetHighlighted_System_Int64_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetHighlighted\(long, ref TExecuteContext\)

```csharp
TScadApiObjectRef GetHighlighted(long DrawingId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`DrawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

### <a id="SCADIPC_Model_IScadIpcUi_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcUi_GetSelection_System_Int64_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSelection\(long, int, ref TExecuteContext\)

```csharp
TScadApiObjectRef GetSelection(long DrawingId, int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`DrawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

### <a id="SCADIPC_Model_IScadIpcUi_GetSelectionCount_System_Int64_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSelectionCount\(long, ref TExecuteContext\)

```csharp
int GetSelectionCount(long DrawingId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`DrawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_Model_IScadIpcUi_GetUiContext_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetUiContext\(ref TExecuteContext\)

```csharp
TScadApiUiContext GetUiContext(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiUiContext](SCADAPI.Model.TScadApiUiContext.md)

### <a id="SCADIPC_Model_IScadIpcUi_OpenInspector_System_Int64_SCADAPI_Model_TScadApiObjectRef_CAMIPC_ExecuteContext_TExecuteContext__"></a> OpenInspector\(long, TScadApiObjectRef, ref TExecuteContext\)

```csharp
void OpenInspector(long DrawingId, TScadApiObjectRef Ref, ref TExecuteContext ExecuteContext)
```

#### Parameters

`DrawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Ref` [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcUi_SetHighlighted_System_Int64_SCADAPI_Model_TScadApiObjectRef_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetHighlighted\(long, TScadApiObjectRef, ref TExecuteContext\)

```csharp
void SetHighlighted(long DrawingId, TScadApiObjectRef Ref, ref TExecuteContext ExecuteContext)
```

#### Parameters

`DrawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Ref` [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcUi_SetSelection_System_Int64_SCADAPI_Model_TScadApiObjectRef_SCADAPI_Model_TScadApiSelectionAction_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetSelection\(long, TScadApiObjectRef, TScadApiSelectionAction, ref TExecuteContext\)

```csharp
void SetSelection(long DrawingId, TScadApiObjectRef Ref, TScadApiSelectionAction Action, ref TExecuteContext ExecuteContext)
```

#### Parameters

`DrawingId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`Ref` [TScadApiObjectRef](SCADAPI.Model.TScadApiObjectRef.md)

`Action` [TScadApiSelectionAction](SCADAPI.Model.TScadApiSelectionAction.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

