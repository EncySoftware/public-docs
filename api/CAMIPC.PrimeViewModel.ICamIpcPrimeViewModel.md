# <a id="CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel"></a> Interface ICamIpcPrimeViewModel

Namespace: [CAMIPC.PrimeViewModel](CAMIPC.PrimeViewModel.md)  
Assembly: CAMIPC.PrimeViewModel.dll  

```csharp
[Guid("6789551F-CB34-4B60-A0E6-FAD56D88FE18")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcPrimeViewModel
```

## Properties

### <a id="CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel_ProcessId"></a> ProcessId

```csharp
int ProcessId { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel_ApplicationBelongs_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> ApplicationBelongs\(int, ref TExecuteContext\)

```csharp
bool ApplicationBelongs(int ProcessId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ProcessId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel_ApplyInterfaceTranslation_System_String_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> ApplyInterfaceTranslation\(string, string, string, ref TExecuteContext\)

```csharp
string ApplyInterfaceTranslation(string App, string Key, string Translation, ref TExecuteContext ExecuteContext)
```

#### Parameters

`App` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Translation` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel_Close_CAMIPC_ExecuteContext_TExecuteContext__"></a> Close\(ref TExecuteContext\)

```csharp
void Close(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel_CloseApplication_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> CloseApplication\(int, ref TExecuteContext\)

```csharp
void CloseApplication(int ProcessId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ProcessId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel_CreateApplication_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateApplication\(string, ref TExecuteContext\)

```csharp
int CreateApplication(string Args, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Args` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel_EnterBlockPrjChange_System_Int64_"></a> EnterBlockPrjChange\(long\)

```csharp
void EnterBlockPrjChange(long AppId)
```

#### Parameters

`AppId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel_EnterModalState_System_Int64_"></a> EnterModalState\(long\)

```csharp
void EnterModalState(long AppId)
```

#### Parameters

`AppId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel_GetApplicationsList_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetApplicationsList\(ref TExecuteContext\)

```csharp
IListInteger GetApplicationsList(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListInteger](CAMAPI.Generic.List.IListInteger.md)

### <a id="CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel_GetInterfaceTextsAt_System_Int32_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInterfaceTextsAt\(int, int, ref TExecuteContext\)

```csharp
string GetInterfaceTextsAt(int X, int Y, ref TExecuteContext ExecuteContext)
```

#### Parameters

`X` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Y` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel_GetRecentProjects"></a> GetRecentProjects\(\)

```csharp
string GetRecentProjects()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel_GetUiStateJson_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetUiStateJson\(ref TExecuteContext\)

```csharp
string GetUiStateJson(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel_KillApplication_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> KillApplication\(int, ref TExecuteContext\)

```csharp
void KillApplication(int ProcessId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ProcessId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel_LeaveBlockPrjChange_System_Int64_"></a> LeaveBlockPrjChange\(long\)

```csharp
void LeaveBlockPrjChange(long AppId)
```

#### Parameters

`AppId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel_LeaveModalState_System_Int64_"></a> LeaveModalState\(long\)

```csharp
void LeaveModalState(long AppId)
```

#### Parameters

`AppId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel_ParkStartPageMainWindow_System_Int64_System_Int64_CAMIPC_ExecuteContext_TExecuteContext__"></a> ParkStartPageMainWindow\(long, long, ref TExecuteContext\)

```csharp
void ParkStartPageMainWindow(long StartPageAppId, long MainWindowId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`StartPageAppId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`MainWindowId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel_PressSaveMenuItem_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> PressSaveMenuItem\(string, ref TExecuteContext\)

```csharp
void PressSaveMenuItem(string Caption, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel_ShowApplication_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> ShowApplication\(int, ref TExecuteContext\)

```csharp
void ShowApplication(int ProcessId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ProcessId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel_StartPageOpenComponentWindow_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> StartPageOpenComponentWindow\(string, ref TExecuteContext\)

```csharp
bool StartPageOpenComponentWindow(string ContentType, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ContentType` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel_StartPageOpenProject_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> StartPageOpenProject\(string, ref TExecuteContext\)

```csharp
void StartPageOpenProject(string ProjectFile, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ProjectFile` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

