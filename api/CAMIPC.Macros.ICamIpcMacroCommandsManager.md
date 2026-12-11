# <a id="CAMIPC_Macros_ICamIpcMacroCommandsManager"></a> Interface ICamIpcMacroCommandsManager

Namespace: [CAMIPC.Macros](CAMIPC.Macros.md)  
Assembly: CAMIPC.Macros.dll  

```csharp
[Guid("AFC173BD-8F3E-4608-8B37-0DB85D631027")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMacroCommandsManager
```

## Methods

### <a id="CAMIPC_Macros_ICamIpcMacroCommandsManager_AddMachineState_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddMachineState\(ref TExecuteContext\)

```csharp
void AddMachineState(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Macros_ICamIpcMacroCommandsManager_AddRecognizeFeature_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddRecognizeFeature\(ref TExecuteContext\)

```csharp
void AddRecognizeFeature(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Macros_ICamIpcMacroCommandsManager_AddStrategyState_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddStrategyState\(ref TExecuteContext\)

```csharp
void AddStrategyState(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Macros_ICamIpcMacroCommandsManager_AddWorkpieceState_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddWorkpieceState\(ref TExecuteContext\)

```csharp
void AddWorkpieceState(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Macros_ICamIpcMacroCommandsManager_CreateCommandData_CAMAPI_Macros_TMacroCommandType_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateCommandData\(TMacroCommandType, ref TExecuteContext\)

```csharp
ICamIpcMacroCommandData CreateCommandData(TMacroCommandType CommandType, ref TExecuteContext ExecuteContext)
```

#### Parameters

`CommandType` [TMacroCommandType](CAMAPI.Macros.TMacroCommandType.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMacroCommandData](CAMIPC.Macros.ICamIpcMacroCommandData.md)

### <a id="CAMIPC_Macros_ICamIpcMacroCommandsManager_GetCommandSchema_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCommandSchema\(ref TExecuteContext\)

```csharp
ICamIpcMacroCommandSchema GetCommandSchema(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMacroCommandSchema](CAMIPC.Macros.ICamIpcMacroCommandSchema.md)

### <a id="CAMIPC_Macros_ICamIpcMacroCommandsManager_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Macros_ICamIpcMacroCommandsManager_GetIsStarted_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsStarted\(ref TExecuteContext\)

```csharp
bool GetIsStarted(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Macros_ICamIpcMacroCommandsManager_RegisterCommand_CAMIPC_Macros_ICamIpcMacroCommandData_CAMIPC_ExecuteContext_TExecuteContext__"></a> RegisterCommand\(ICamIpcMacroCommandData, ref TExecuteContext\)

```csharp
void RegisterCommand(ICamIpcMacroCommandData data, ref TExecuteContext ExecuteContext)
```

#### Parameters

`data` [ICamIpcMacroCommandData](CAMIPC.Macros.ICamIpcMacroCommandData.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Macros_ICamIpcMacroCommandsManager_Start_CAMIPC_ExecuteContext_TExecuteContext__"></a> Start\(ref TExecuteContext\)

```csharp
void Start(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Macros_ICamIpcMacroCommandsManager_Stop_CAMIPC_ExecuteContext_TExecuteContext__"></a> Stop\(ref TExecuteContext\)

```csharp
void Stop(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

