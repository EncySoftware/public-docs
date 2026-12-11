# <a id="CAMIPC_ApplicationMainForm_ICamIpcVisibilityManager"></a> Interface ICamIpcVisibilityManager

Namespace: [CAMIPC.ApplicationMainForm](CAMIPC.ApplicationMainForm.md)  
Assembly: CAMIPC.ApplicationMainForm.dll  

```csharp
[Guid("6FCAD4A9-BF89-4822-A1FB-A286B32BD050")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcVisibilityManager
```

## Methods

### <a id="CAMIPC_ApplicationMainForm_ICamIpcVisibilityManager_GetActiveCSVisible_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetActiveCSVisible\(ref TExecuteContext\)

```csharp
bool GetActiveCSVisible(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcVisibilityManager_GetGroundPlaneVisible_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetGroundPlaneVisible\(ref TExecuteContext\)

```csharp
bool GetGroundPlaneVisible(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcVisibilityManager_GetMachineCSHidden_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMachineCSHidden\(ref TExecuteContext\)

```csharp
bool GetMachineCSHidden(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcVisibilityManager_GetModelItemEditingMode_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetModelItemEditingMode\(ref TExecuteContext\)

```csharp
bool GetModelItemEditingMode(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcVisibilityManager_GetObjectVisibility_CAMAPI_ApplicationMainForm_TMainWorkMode_CAMAPI_ApplicationMainForm_TWorkObject_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetObjectVisibility\(TMainWorkMode, TWorkObject, ref TExecuteContext\)

```csharp
bool GetObjectVisibility(TMainWorkMode Mode, TWorkObject ObjectType, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Mode` [TMainWorkMode](CAMAPI.ApplicationMainForm.TMainWorkMode.md)

`ObjectType` [TWorkObject](CAMAPI.ApplicationMainForm.TWorkObject.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcVisibilityManager_SetActiveCSVisible_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetActiveCSVisible\(bool, ref TExecuteContext\)

```csharp
void SetActiveCSVisible(bool Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcVisibilityManager_SetGroundPlaneVisible_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetGroundPlaneVisible\(bool, ref TExecuteContext\)

```csharp
void SetGroundPlaneVisible(bool Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcVisibilityManager_SetMachineCSHidden_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetMachineCSHidden\(bool, ref TExecuteContext\)

```csharp
void SetMachineCSHidden(bool Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcVisibilityManager_SetModelItemEditingMode_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetModelItemEditingMode\(bool, ref TExecuteContext\)

```csharp
void SetModelItemEditingMode(bool Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcVisibilityManager_SetObjectVisibility_CAMAPI_ApplicationMainForm_TMainWorkMode_CAMAPI_ApplicationMainForm_TWorkObject_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetObjectVisibility\(TMainWorkMode, TWorkObject, bool, ref TExecuteContext\)

```csharp
void SetObjectVisibility(TMainWorkMode Mode, TWorkObject ObjectType, bool IsVisible, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Mode` [TMainWorkMode](CAMAPI.ApplicationMainForm.TMainWorkMode.md)

`ObjectType` [TWorkObject](CAMAPI.ApplicationMainForm.TWorkObject.md)

`IsVisible` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

