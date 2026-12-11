# <a id="CAMIPC_DotnetHelper_MacroCommandsManagerHelper"></a> Class MacroCommandsManagerHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcMacroCommandsManager](CAMIPC.Macros.ICamIpcMacroCommandsManager.md).

```csharp
public static class MacroCommandsManagerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MacroCommandsManagerHelper](CAMIPC.DotnetHelper.MacroCommandsManagerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_MacroCommandsManagerHelper_AddMachineState_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandsManager__"></a> AddMachineState\(ComWrapper<ICamIpcMacroCommandsManager\>\)

Capture the current machine selection and append it to the recording as macro command(s).

```csharp
public static void AddMachineState(this ComWrapper<ICamIpcMacroCommandsManager> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandsManager](CAMIPC.Macros.ICamIpcMacroCommandsManager.md)\>

### <a id="CAMIPC_DotnetHelper_MacroCommandsManagerHelper_AddRecognizeFeature_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandsManager__"></a> AddRecognizeFeature\(ComWrapper<ICamIpcMacroCommandsManager\>\)

Append a blank "recognize feature by type" step; the feature type and target item are chosen
later in the macro row (no 3D pick required at record time).

```csharp
public static void AddRecognizeFeature(this ComWrapper<ICamIpcMacroCommandsManager> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandsManager](CAMIPC.Macros.ICamIpcMacroCommandsManager.md)\>

### <a id="CAMIPC_DotnetHelper_MacroCommandsManagerHelper_AddStrategyState_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandsManager__"></a> AddStrategyState\(ComWrapper<ICamIpcMacroCommandsManager\>\)

Capture the current operations strategy and append it to the recording as macro command(s).

```csharp
public static void AddStrategyState(this ComWrapper<ICamIpcMacroCommandsManager> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandsManager](CAMIPC.Macros.ICamIpcMacroCommandsManager.md)\>

### <a id="CAMIPC_DotnetHelper_MacroCommandsManagerHelper_AddWorkpieceState_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandsManager__"></a> AddWorkpieceState\(ComWrapper<ICamIpcMacroCommandsManager\>\)

Capture the current workpiece primitive and append it to the recording as macro command(s).

```csharp
public static void AddWorkpieceState(this ComWrapper<ICamIpcMacroCommandsManager> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandsManager](CAMIPC.Macros.ICamIpcMacroCommandsManager.md)\>

### <a id="CAMIPC_DotnetHelper_MacroCommandsManagerHelper_CreateCommandData_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandsManager__CAMAPI_Macros_TMacroCommandType_"></a> CreateCommandData\(ComWrapper<ICamIpcMacroCommandsManager\>, TMacroCommandType\)

Create an empty writable command bag for the given command type.

```csharp
public static ComWrapper<ICamIpcMacroCommandData> CreateCommandData(this ComWrapper<ICamIpcMacroCommandsManager> com, TMacroCommandType commandType)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandsManager](CAMIPC.Macros.ICamIpcMacroCommandsManager.md)\>

`commandType` [TMacroCommandType](CAMAPI.Macros.TMacroCommandType.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandData](CAMIPC.Macros.ICamIpcMacroCommandData.md)\>

### <a id="CAMIPC_DotnetHelper_MacroCommandsManagerHelper_GetCommandSchema_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandsManager__"></a> GetCommandSchema\(ComWrapper<ICamIpcMacroCommandsManager\>\)

Schema service describing the field keys each command type expects (for CreateCommandData/Set*).

```csharp
public static ComWrapper<ICamIpcMacroCommandSchema> GetCommandSchema(this ComWrapper<ICamIpcMacroCommandsManager> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandsManager](CAMIPC.Macros.ICamIpcMacroCommandsManager.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandSchema](CAMIPC.Macros.ICamIpcMacroCommandSchema.md)\>

### <a id="CAMIPC_DotnetHelper_MacroCommandsManagerHelper_IsStarted_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandsManager__"></a> IsStarted\(ComWrapper<ICamIpcMacroCommandsManager\>\)

True while a recording session is active (between Start and Stop). Lets the agent query
the recording state instead of assuming it.

```csharp
public static bool IsStarted(this ComWrapper<ICamIpcMacroCommandsManager> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandsManager](CAMIPC.Macros.ICamIpcMacroCommandsManager.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MacroCommandsManagerHelper_RegisterCommand_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandsManager__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandData__"></a> RegisterCommand\(ComWrapper<ICamIpcMacroCommandsManager\>, ComWrapper<ICamIpcMacroCommandData\>\)

Record a command bag (built via CreateCommandData). Imitates a UI recording hook.

```csharp
public static void RegisterCommand(this ComWrapper<ICamIpcMacroCommandsManager> com, ComWrapper<ICamIpcMacroCommandData> data)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandsManager](CAMIPC.Macros.ICamIpcMacroCommandsManager.md)\>

`data` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandData](CAMIPC.Macros.ICamIpcMacroCommandData.md)\>

### <a id="CAMIPC_DotnetHelper_MacroCommandsManagerHelper_Start_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandsManager__"></a> Start\(ComWrapper<ICamIpcMacroCommandsManager\>\)

```csharp
public static void Start(this ComWrapper<ICamIpcMacroCommandsManager> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandsManager](CAMIPC.Macros.ICamIpcMacroCommandsManager.md)\>

### <a id="CAMIPC_DotnetHelper_MacroCommandsManagerHelper_Stop_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Macros_ICamIpcMacroCommandsManager__"></a> Stop\(ComWrapper<ICamIpcMacroCommandsManager\>\)

```csharp
public static void Stop(this ComWrapper<ICamIpcMacroCommandsManager> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroCommandsManager](CAMIPC.Macros.ICamIpcMacroCommandsManager.md)\>

