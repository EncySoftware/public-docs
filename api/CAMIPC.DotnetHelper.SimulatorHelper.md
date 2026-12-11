# <a id="CAMIPC_DotnetHelper_SimulatorHelper"></a> Class SimulatorHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)

```csharp
public static class SimulatorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SimulatorHelper](CAMIPC.DotnetHelper.SimulatorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_BreakOnEndOfOperation_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__"></a> BreakOnEndOfOperation\(ComWrapper<ICamIpcSimulator\>\)

Should simulator break simulation on the end of operation

```csharp
public static bool BreakOnEndOfOperation(this ComWrapper<ICamIpcSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_BreakOnErrors_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__"></a> BreakOnErrors\(ComWrapper<ICamIpcSimulator\>\)

Should simulator break simulation on errors

```csharp
public static bool BreakOnErrors(this ComWrapper<ICamIpcSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_BreakOnStopCommand_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__"></a> BreakOnStopCommand\(ComWrapper<ICamIpcSimulator\>\)

Should simulator break simulation on special STOP command

```csharp
public static bool BreakOnStopCommand(this ComWrapper<ICamIpcSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_Channel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__System_Int32_"></a> Channel\(ComWrapper<ICamIpcSimulator\>, int\)

Channel by zero-based index in range [0..ChannelCount-1].

```csharp
public static ComWrapper<ICamIpcMcdChannel> Channel(this ComWrapper<ICamIpcSimulator> simulatorCom, int index)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMcdChannel](CAMIPC.Simulator.ICamIpcMcdChannel.md)\>

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_ChannelCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__"></a> ChannelCount\(ComWrapper<ICamIpcSimulator\>\)

Number of execution channels in the simulator (always at least 1).

```csharp
public static int ChannelCount(this ComWrapper<ICamIpcSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_CheckGouges_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__"></a> CheckGouges\(ComWrapper<ICamIpcSimulator\>\)

Should simulator check for gouges

```csharp
public static bool CheckGouges(this ComWrapper<ICamIpcSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_CheckHiddenNodesCollisions_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__"></a> CheckHiddenNodesCollisions\(ComWrapper<ICamIpcSimulator\>\)

Should simulator check for collisions with hidden machine nodes (deepest detection level).
Setting this to true also enables CheckMachineCollisions and CheckHolderCollisions.

```csharp
public static bool CheckHiddenNodesCollisions(this ComWrapper<ICamIpcSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_CheckHolderCollisions_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__"></a> CheckHolderCollisions\(ComWrapper<ICamIpcSimulator\>\)

Should simulator check for holder collisions.
Setting this to false also disables CheckMachineCollisions and CheckHiddenNodesCollisions.

```csharp
public static bool CheckHolderCollisions(this ComWrapper<ICamIpcSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_CheckMachineCollisions_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__"></a> CheckMachineCollisions\(ComWrapper<ICamIpcSimulator\>\)

Should simulator check for machine collisions.
Setting this to true also enables CheckHolderCollisions.
Setting this to false also disables CheckHiddenNodesCollisions.

```csharp
public static bool CheckMachineCollisions(this ComWrapper<ICamIpcSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_CompensationCurveVisible_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__"></a> CompensationCurveVisible\(ComWrapper<ICamIpcSimulator\>\)

Whether tool compensation curve is shown in the simulation viewport

```csharp
public static bool CompensationCurveVisible(this ComWrapper<ICamIpcSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_FastSimulateAllOperations_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__"></a> FastSimulateAllOperations\(ComWrapper<ICamIpcSimulator\>\)

Calculate simulation results for all operations in the project

```csharp
public static void FastSimulateAllOperations(this ComWrapper<ICamIpcSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_FastSimulateCurrentOperation_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__"></a> FastSimulateCurrentOperation\(ComWrapper<ICamIpcSimulator\>\)

Calculate simulation results for the current operation

```csharp
public static void FastSimulateCurrentOperation(this ComWrapper<ICamIpcSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_FastSimulateUpToCurrentOperation_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__"></a> FastSimulateUpToCurrentOperation\(ComWrapper<ICamIpcSimulator\>\)

Calculate simulation results from the first operation to the current operation (inclusive)

```csharp
public static void FastSimulateUpToCurrentOperation(this ComWrapper<ICamIpcSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_GoToNextError_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__"></a> GoToNextError\(ComWrapper<ICamIpcSimulator\>\)

Activate the next simulation error: the next CLDATA command with an error,
or the next operation that has errors. If no further error exists, the active node is unchanged.

```csharp
public static void GoToNextError(this ComWrapper<ICamIpcSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_GoToPrevError_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__"></a> GoToPrevError\(ComWrapper<ICamIpcSimulator\>\)

Activate the previous simulation error: the previous CLDATA command with an error,
or the previous operation that has errors. If no prior error exists, the active node is unchanged.

```csharp
public static void GoToPrevError(this ComWrapper<ICamIpcSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_MultiChannelMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__"></a> MultiChannelMode\(ComWrapper<ICamIpcSimulator\>\)

Whether the multi-channel simulation mode is enabled.

```csharp
public static bool MultiChannelMode(this ComWrapper<ICamIpcSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_RapidScalePower_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__"></a> RapidScalePower\(ComWrapper<ICamIpcSimulator\>\)

Rapid motion scale as a power of 2: 0 = x1, 1 = x2, ..., 7 = x128

```csharp
public static int RapidScalePower(this ComWrapper<ICamIpcSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_RegisterHandler_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__System_String_CAMIPC_EventHandler_ICamIpcEventHandler_CAMIPC_EventHandler_ICamIpcEventListener_"></a> RegisterHandler\(ComWrapper<ICamIpcSimulator\>, string, ICamIpcEventHandler, ICamIpcEventListener\)

Register handler for events of the simulator: [ICamIpcHandlerSimulatorStarted](CAMIPC.Simulator.ICamIpcHandlerSimulatorStarted.md) and
[ICamIpcHandlerSimulatorStopped](CAMIPC.Simulator.ICamIpcHandlerSimulatorStopped.md). Only a synchronous handler is accepted: GetTimeOut of its
interfaces returns 0 or more. Calls of the handler to CAM wait while the application waits for a blocking
call of its own

```csharp
public static void RegisterHandler(this ComWrapper<ICamIpcSimulator> simulatorCom, string handlerIdent, ICamIpcEventHandler handler, ICamIpcEventListener listener)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`handler` [ICamIpcEventHandler](CAMIPC.EventHandler.ICamIpcEventHandler.md)

`listener` [ICamIpcEventListener](CAMIPC.EventHandler.ICamIpcEventListener.md)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_ResetSimulationResults_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__"></a> ResetSimulationResults\(ComWrapper<ICamIpcSimulator\>\)

Stop current simulation and delete all simulation results

```csharp
public static void ResetSimulationResults(this ComWrapper<ICamIpcSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_SaveMachiningResultToSTL_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_PartStage_ICamIpcPartStage__System_String_"></a> SaveMachiningResultToSTL\(ComWrapper<ICamIpcSimulator\>, ComWrapper<ICamIpcPartStage\>?, string\)

Save result of simulation to the STL file

```csharp
public static void SaveMachiningResultToSTL(this ComWrapper<ICamIpcSimulator> simulatorCom, ComWrapper<ICamIpcPartStage>? partStage, string fileName)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

[Simulator](CAMIPC.Simulator.md)

`partStage` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPartStage](CAMIPC.PartStage.ICamIpcPartStage.md)\>?

Part stage (not used currently)

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

Full path to result STL file. Will be overwritten if exists

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_SetBreakOnEndOfOperation_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__System_Boolean_"></a> SetBreakOnEndOfOperation\(ComWrapper<ICamIpcSimulator\>, bool\)

Should simulator break simulation on the end of operation

```csharp
public static void SetBreakOnEndOfOperation(this ComWrapper<ICamIpcSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_SetBreakOnErrors_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__System_Boolean_"></a> SetBreakOnErrors\(ComWrapper<ICamIpcSimulator\>, bool\)

Should simulator break simulation on errors

```csharp
public static void SetBreakOnErrors(this ComWrapper<ICamIpcSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_SetBreakOnStopCommand_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__System_Boolean_"></a> SetBreakOnStopCommand\(ComWrapper<ICamIpcSimulator\>, bool\)

Should simulator break simulation on special STOP command

```csharp
public static void SetBreakOnStopCommand(this ComWrapper<ICamIpcSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_SetCheckGouges_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__System_Boolean_"></a> SetCheckGouges\(ComWrapper<ICamIpcSimulator\>, bool\)

Should simulator check for gouges

```csharp
public static void SetCheckGouges(this ComWrapper<ICamIpcSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_SetCheckHiddenNodesCollisions_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__System_Boolean_"></a> SetCheckHiddenNodesCollisions\(ComWrapper<ICamIpcSimulator\>, bool\)

Should simulator check for collisions with hidden machine nodes (deepest detection level).
Setting this to true also enables CheckMachineCollisions and CheckHolderCollisions.

```csharp
public static void SetCheckHiddenNodesCollisions(this ComWrapper<ICamIpcSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_SetCheckHolderCollisions_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__System_Boolean_"></a> SetCheckHolderCollisions\(ComWrapper<ICamIpcSimulator\>, bool\)

Should simulator check for holder collisions.
Setting this to false also disables CheckMachineCollisions and CheckHiddenNodesCollisions.

```csharp
public static void SetCheckHolderCollisions(this ComWrapper<ICamIpcSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_SetCheckMachineCollisions_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__System_Boolean_"></a> SetCheckMachineCollisions\(ComWrapper<ICamIpcSimulator\>, bool\)

Should simulator check for machine collisions.
Setting this to true also enables CheckHolderCollisions.
Setting this to false also disables CheckHiddenNodesCollisions.

```csharp
public static void SetCheckMachineCollisions(this ComWrapper<ICamIpcSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_SetCompensationCurveVisible_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__System_Boolean_"></a> SetCompensationCurveVisible\(ComWrapper<ICamIpcSimulator\>, bool\)

Whether tool compensation curve is shown in the simulation viewport

```csharp
public static void SetCompensationCurveVisible(this ComWrapper<ICamIpcSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_SetMultiChannelMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__System_Boolean_"></a> SetMultiChannelMode\(ComWrapper<ICamIpcSimulator\>, bool\)

Set whether the multi-channel simulation mode is enabled.

```csharp
public static void SetMultiChannelMode(this ComWrapper<ICamIpcSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_SetRapidScalePower_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__System_Int32_"></a> SetRapidScalePower\(ComWrapper<ICamIpcSimulator\>, int\)

Rapid motion scale as a power of 2: 0 = x1, 1 = x2, ..., 7 = x128

```csharp
public static void SetRapidScalePower(this ComWrapper<ICamIpcSimulator> simulatorCom, int value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_SetSimulationMethod_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__CAMIPC_Simulator_TCamIpcSimulationMethod_"></a> SetSimulationMethod\(ComWrapper<ICamIpcSimulator\>, TCamIpcSimulationMethod\)

Simulation method (solid / voxel 3D / voxel 5D)

```csharp
public static void SetSimulationMethod(this ComWrapper<ICamIpcSimulator> simulatorCom, TCamIpcSimulationMethod value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

`value` [TCamIpcSimulationMethod](CAMIPC.Simulator.TCamIpcSimulationMethod.md)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_SetSimulationSpeedPercent_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__System_Int32_"></a> SetSimulationSpeedPercent\(ComWrapper<ICamIpcSimulator\>, int\)

Speed of smooth simulation in percents (0-100)

```csharp
public static void SetSimulationSpeedPercent(this ComWrapper<ICamIpcSimulator> simulatorCom, int value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_SetSmoothSimulationEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__System_Boolean_"></a> SetSmoothSimulationEnabled\(ComWrapper<ICamIpcSimulator\>, bool\)

Smooth simulation mode: when true, toolpath is painted continuously along the trajectory;
when false, simulation advances per block

```csharp
public static void SetSmoothSimulationEnabled(this ComWrapper<ICamIpcSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_SimulationMethod_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__"></a> SimulationMethod\(ComWrapper<ICamIpcSimulator\>\)

Simulation method (solid / voxel 3D / voxel 5D)

```csharp
public static TCamIpcSimulationMethod SimulationMethod(this ComWrapper<ICamIpcSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

#### Returns

 [TCamIpcSimulationMethod](CAMIPC.Simulator.TCamIpcSimulationMethod.md)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_SimulationSpeedPercent_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__"></a> SimulationSpeedPercent\(ComWrapper<ICamIpcSimulator\>\)

Speed of smooth simulation in percents (0-100)

```csharp
public static int SimulationSpeedPercent(this ComWrapper<ICamIpcSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_SmoothSimulationEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__"></a> SmoothSimulationEnabled\(ComWrapper<ICamIpcSimulator\>\)

Smooth simulation mode: when true, toolpath is painted continuously along the trajectory;
when false, simulation advances per block

```csharp
public static bool SmoothSimulationEnabled(this ComWrapper<ICamIpcSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_SmoothSimulationStart_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__"></a> SmoothSimulationStart\(ComWrapper<ICamIpcSimulator\>\)

Smoothly start simulation from the current operation up to the end

```csharp
public static void SmoothSimulationStart(this ComWrapper<ICamIpcSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_SmoothSimulationStepBackward_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__"></a> SmoothSimulationStepBackward\(ComWrapper<ICamIpcSimulator\>\)

Execute previous command in smooth simulation mode

```csharp
public static void SmoothSimulationStepBackward(this ComWrapper<ICamIpcSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_SmoothSimulationStepForward_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__"></a> SmoothSimulationStepForward\(ComWrapper<ICamIpcSimulator\>\)

Execute next command in smooth simulation mode

```csharp
public static void SmoothSimulationStepForward(this ComWrapper<ICamIpcSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_SmoothSimulationStop_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__"></a> SmoothSimulationStop\(ComWrapper<ICamIpcSimulator\>\)

Stop current process of smooth simulation

```csharp
public static void SmoothSimulationStop(this ComWrapper<ICamIpcSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

### <a id="CAMIPC_DotnetHelper_SimulatorHelper_UnregisterHandler_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Simulator_ICamIpcSimulator__System_String_"></a> UnregisterHandler\(ComWrapper<ICamIpcSimulator\>, string\)

Unregister handler for events of the simulator

```csharp
public static void UnregisterHandler(this ComWrapper<ICamIpcSimulator> simulatorCom, string handlerIdent)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

