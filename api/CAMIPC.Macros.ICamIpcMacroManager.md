# <a id="CAMIPC_Macros_ICamIpcMacroManager"></a> Interface ICamIpcMacroManager

Namespace: [CAMIPC.Macros](CAMIPC.Macros.md)  
Assembly: CAMIPC.Macros.dll  

```csharp
[Guid("30C9A939-8A15-4714-9F4B-88075A502305")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMacroManager
```

## Methods

### <a id="CAMIPC_Macros_ICamIpcMacroManager_AddMacro_CAMIPC_Macros_ICamIpcMacroInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddMacro\(ICamIpcMacroInfo, ref TExecuteContext\)

```csharp
void AddMacro(ICamIpcMacroInfo macro, ref TExecuteContext ExecuteContext)
```

#### Parameters

`macro` [ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Macros_ICamIpcMacroManager_CreateMacroInstance_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateMacroInstance\(ref TExecuteContext\)

```csharp
ICamIpcMacroInfo CreateMacroInstance(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)

### <a id="CAMIPC_Macros_ICamIpcMacroManager_Execute_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> Execute\(string, string, ref TExecuteContext\)

```csharp
void Execute(string Id, string Params, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Params` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Macros_ICamIpcMacroManager_ExportMacro_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> ExportMacro\(string, string, ref TExecuteContext\)

```csharp
void ExportMacro(string Id, string TargetPath, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`TargetPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Macros_ICamIpcMacroManager_GetCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCount\(ref TExecuteContext\)

```csharp
int GetCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Macros_ICamIpcMacroManager_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroManager_GetMacro_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMacro\(int, ref TExecuteContext\)

```csharp
ICamIpcMacroInfo GetMacro(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)

### <a id="CAMIPC_Macros_ICamIpcMacroManager_GetMacroBuilder_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMacroBuilder\(ref TExecuteContext\)

```csharp
ICamIpcMacroBuilder GetMacroBuilder(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMacroBuilder](CAMIPC.Macros.ICamIpcMacroBuilder.md)

### <a id="CAMIPC_Macros_ICamIpcMacroManager_GetMacroById_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMacroById\(string, ref TExecuteContext\)

```csharp
ICamIpcMacroInfo GetMacroById(string Id, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)

### <a id="CAMIPC_Macros_ICamIpcMacroManager_ImportMacro_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> ImportMacro\(string, ref TExecuteContext\)

```csharp
ICamIpcMacroInfo ImportMacro(string SourcePath, ref TExecuteContext ExecuteContext)
```

#### Parameters

`SourcePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)

### <a id="CAMIPC_Macros_ICamIpcMacroManager_NotifyMacroStep_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> NotifyMacroStep\(int, ref TExecuteContext\)

```csharp
void NotifyMacroStep(int stepIndex, ref TExecuteContext ExecuteContext)
```

#### Parameters

`stepIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Macros_ICamIpcMacroManager_OpenInEditor_CAMIPC_Macros_ICamIpcMacroInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> OpenInEditor\(ICamIpcMacroInfo, ref TExecuteContext\)

```csharp
void OpenInEditor(ICamIpcMacroInfo macro, ref TExecuteContext ExecuteContext)
```

#### Parameters

`macro` [ICamIpcMacroInfo](CAMIPC.Macros.ICamIpcMacroInfo.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Macros_ICamIpcMacroManager_RemoveMacro_System_String_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> RemoveMacro\(string, bool, ref TExecuteContext\)

```csharp
void RemoveMacro(string Id, bool DeleteSources, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Id` [string](https://learn.microsoft.com/dotnet/api/system.string)

`DeleteSources` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

