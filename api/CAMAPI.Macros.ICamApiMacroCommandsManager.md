# <a id="CAMAPI_Macros_ICamApiMacroCommandsManager"></a> Interface ICamApiMacroCommandsManager

Namespace: [CAMAPI.Macros](CAMAPI.Macros.md)  
Assembly: CAMAPI.Macros.dll  

```csharp
[Guid("1F6CAE66-4666-46C0-AFCD-1CF6171DEE5C")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiMacroCommandsManager
```

## Properties

### <a id="CAMAPI_Macros_ICamApiMacroCommandsManager_IsStarted"></a> IsStarted

```csharp
bool IsStarted { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMAPI_Macros_ICamApiMacroCommandsManager_AddMachineState_CAMAPI_ResultStatus_TResultStatus__"></a> AddMachineState\(out TResultStatus\)

```csharp
void AddMachineState(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Macros_ICamApiMacroCommandsManager_AddOperationsState_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> AddOperationsState\(string, out TResultStatus\)

```csharp
void AddOperationsState(string OperationIds, out TResultStatus ret)
```

#### Parameters

`OperationIds` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Macros_ICamApiMacroCommandsManager_AddRecognizeFeature_CAMAPI_ResultStatus_TResultStatus__"></a> AddRecognizeFeature\(out TResultStatus\)

```csharp
void AddRecognizeFeature(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Macros_ICamApiMacroCommandsManager_AddStrategyState_CAMAPI_ResultStatus_TResultStatus__"></a> AddStrategyState\(out TResultStatus\)

```csharp
void AddStrategyState(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Macros_ICamApiMacroCommandsManager_AddWorkpieceState_CAMAPI_ResultStatus_TResultStatus__"></a> AddWorkpieceState\(out TResultStatus\)

```csharp
void AddWorkpieceState(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Macros_ICamApiMacroCommandsManager_CreateCommandData_CAMAPI_Macros_TMacroCommandType_"></a> CreateCommandData\(TMacroCommandType\)

```csharp
ICamApiMacroCommandDataBuilder CreateCommandData(TMacroCommandType CommandType)
```

#### Parameters

`CommandType` [TMacroCommandType](CAMAPI.Macros.TMacroCommandType.md)

#### Returns

 [ICamApiMacroCommandDataBuilder](CAMAPI.Macros.ICamApiMacroCommandDataBuilder.md)

### <a id="CAMAPI_Macros_ICamApiMacroCommandsManager_GetCommandSchema"></a> GetCommandSchema\(\)

```csharp
ICamApiMacroCommandSchema GetCommandSchema()
```

#### Returns

 [ICamApiMacroCommandSchema](CAMAPI.Macros.ICamApiMacroCommandSchema.md)

### <a id="CAMAPI_Macros_ICamApiMacroCommandsManager_RegisterCommand_CAMAPI_Macros_ICamApiMacroCommandData_"></a> RegisterCommand\(ICamApiMacroCommandData\)

```csharp
void RegisterCommand(ICamApiMacroCommandData data)
```

#### Parameters

`data` [ICamApiMacroCommandData](CAMAPI.Macros.ICamApiMacroCommandData.md)

### <a id="CAMAPI_Macros_ICamApiMacroCommandsManager_Start_CAMAPI_ResultStatus_TResultStatus__"></a> Start\(out TResultStatus\)

```csharp
void Start(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Macros_ICamApiMacroCommandsManager_Stop_CAMAPI_ResultStatus_TResultStatus__"></a> Stop\(out TResultStatus\)

```csharp
void Stop(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

