# <a id="CAMAPI_DotnetHelper_SimulatorHelper"></a> Class SimulatorHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)

```csharp
public static class SimulatorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SimulatorHelper](CAMAPI.DotnetHelper.SimulatorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_BreakOnEndOfOperation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> BreakOnEndOfOperation\(ComWrapper<ICamApiSimulator\>\)

Should simulator break simulation on the end of operation

```csharp
public static bool BreakOnEndOfOperation(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_BreakOnErrors_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> BreakOnErrors\(ComWrapper<ICamApiSimulator\>\)

Should simulator break simulation on errors

```csharp
public static bool BreakOnErrors(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_BreakOnStopCommand_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> BreakOnStopCommand\(ComWrapper<ICamApiSimulator\>\)

Should simulator break simulation on special STOP command

```csharp
public static bool BreakOnStopCommand(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_Channel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_Int32_"></a> Channel\(ComWrapper<ICamApiSimulator\>, int\)

Channel by zero-based index in range [0..ChannelCount-1].

```csharp
public static ComWrapper<ICamApiMcdChannel> Channel(this ComWrapper<ICamApiSimulator> simulatorCom, int index)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMcdChannel](CAMAPI.Simulator.ICamApiMcdChannel.md)\>

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_ChannelCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> ChannelCount\(ComWrapper<ICamApiSimulator\>\)

Number of execution channels in the simulator (always at least 1).

```csharp
public static int ChannelCount(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_ChannelsVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> ChannelsVisible\(ComWrapper<ICamApiSimulator\>\)

Whether the multi-channel view is enabled in the simulation tree

```csharp
public static bool ChannelsVisible(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_CheckGouges_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> CheckGouges\(ComWrapper<ICamApiSimulator\>\)

Should simulator check for gouges

```csharp
public static bool CheckGouges(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_CheckHiddenNodesCollisions_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> CheckHiddenNodesCollisions\(ComWrapper<ICamApiSimulator\>\)

Should simulator check for collisions with hidden machine nodes (deepest detection level).
Setting this to true also enables CheckMachineCollisions and CheckHolderCollisions.

```csharp
public static bool CheckHiddenNodesCollisions(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_CheckHolderCollisions_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> CheckHolderCollisions\(ComWrapper<ICamApiSimulator\>\)

Should simulator check for holder collisions.
Setting this to false also disables CheckMachineCollisions and CheckHiddenNodesCollisions.

```csharp
public static bool CheckHolderCollisions(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_CheckMachineCollisions_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> CheckMachineCollisions\(ComWrapper<ICamApiSimulator\>\)

Should simulator check for machine collisions.
Setting this to true also enables CheckHolderCollisions.
Setting this to false also disables CheckHiddenNodesCollisions.

```csharp
public static bool CheckMachineCollisions(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_ColoredWorkpiece_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> ColoredWorkpiece\(ComWrapper<ICamApiSimulator\>\)

Whether the workpiece is rendered with colored toolpath traces

```csharp
public static bool ColoredWorkpiece(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_CompensationCurveVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> CompensationCurveVisible\(ComWrapper<ICamApiSimulator\>\)

Whether tool compensation curve is shown in the simulation viewport

```csharp
public static bool CompensationCurveVisible(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_DeleteChips_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> DeleteChips\(ComWrapper<ICamApiSimulator\>\)

Start the asynchronous "delete chips" process

```csharp
public static void DeleteChips(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_FastSimulateAllOperations_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> FastSimulateAllOperations\(ComWrapper<ICamApiSimulator\>\)

Calculate simulation results for all operations in the project

```csharp
public static void FastSimulateAllOperations(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_FastSimulateCurrentOperation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> FastSimulateCurrentOperation\(ComWrapper<ICamApiSimulator\>\)

Calculate simulation results for the current operation

```csharp
public static void FastSimulateCurrentOperation(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_FastSimulateUpToCurrentOperation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> FastSimulateUpToCurrentOperation\(ComWrapper<ICamApiSimulator\>\)

Calculate simulation results from the first operation to the current operation (inclusive)

```csharp
public static void FastSimulateUpToCurrentOperation(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_GCodeViewVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> GCodeViewVisible\(ComWrapper<ICamApiSimulator\>\)

Whether the G-code view (NC text + simulation by NC) is enabled

```csharp
public static bool GCodeViewVisible(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_GoToNextError_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> GoToNextError\(ComWrapper<ICamApiSimulator\>\)

Activate the next simulation error: the next CLDATA command with an error,
or the next operation that has errors. If no further error exists, the active node is unchanged.

```csharp
public static void GoToNextError(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_GoToPrevError_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> GoToPrevError\(ComWrapper<ICamApiSimulator\>\)

Activate the previous simulation error: the previous CLDATA command with an error,
or the previous operation that has errors. If no prior error exists, the active node is unchanged.

```csharp
public static void GoToPrevError(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_MetallicWorkpiece_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> MetallicWorkpiece\(ComWrapper<ICamApiSimulator\>\)

Whether the workpiece is rendered with metallic shading

```csharp
public static bool MetallicWorkpiece(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_MultiChannelMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> MultiChannelMode\(ComWrapper<ICamApiSimulator\>\)

Whether the multi-channel simulation mode is enabled.

```csharp
public static bool MultiChannelMode(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_RapidScalePower_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> RapidScalePower\(ComWrapper<ICamApiSimulator\>\)

Rapid motion scale as a power of 2: 0 = x1, 1 = x2, ..., 7 = x128

```csharp
public static int RapidScalePower(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_RegisterStartedHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_String_System_Action_"></a> RegisterStartedHandler\(ComWrapper<ICamApiSimulator\>, string, Action\)

Subscribe to the start of a simulation run. The callback runs synchronously on the thread that runs
the simulation, so the end of a run never comes before its start

```csharp
public static object RegisterStartedHandler(this ComWrapper<ICamApiSimulator> simulatorCom, string handlerIdent, Action onStarted)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

[Simulator](CAMAPI.Simulator.md)

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

Identifier to unsubscribe with

`onStarted` [Action](https://learn.microsoft.com/dotnet/api/system.action)

Callback

#### Returns

 [object](https://learn.microsoft.com/dotnet/api/system.object)

Handler object - keep the reference alive while subscribed

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_RegisterStoppedHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_String_System_Action_"></a> RegisterStoppedHandler\(ComWrapper<ICamApiSimulator\>, string, Action\)

Subscribe to the end of a simulation run: finished, stopped by the user or broken. The callback runs
synchronously on the thread that runs the simulation, after the callback of the start of the run

```csharp
public static object RegisterStoppedHandler(this ComWrapper<ICamApiSimulator> simulatorCom, string handlerIdent, Action onStopped)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

[Simulator](CAMAPI.Simulator.md)

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

Identifier to unsubscribe with

`onStopped` [Action](https://learn.microsoft.com/dotnet/api/system.action)

Callback

#### Returns

 [object](https://learn.microsoft.com/dotnet/api/system.object)

Handler object - keep the reference alive while subscribed

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_ResetSimulationResults_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> ResetSimulationResults\(ComWrapper<ICamApiSimulator\>\)

Stop current simulation and delete all simulation results

```csharp
public static void ResetSimulationResults(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_ResetWorkpiece_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> ResetWorkpiece\(ComWrapper<ICamApiSimulator\>\)

Reset the workpiece (clear cuts/chips and restore the original geometry)

```csharp
public static void ResetWorkpiece(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SaveMachiningResultToSTL_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_PartStage_ICamApiPartStage__System_String_"></a> SaveMachiningResultToSTL\(ComWrapper<ICamApiSimulator\>, ComWrapper<ICamApiPartStage\>?, string\)

Save result of simulation to the STL file

```csharp
public static void SaveMachiningResultToSTL(this ComWrapper<ICamApiSimulator> simulatorCom, ComWrapper<ICamApiPartStage>? partStage, string fileName)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

[Simulator](CAMAPI.Simulator.md)

`partStage` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPartStage](CAMAPI.PartStage.ICamApiPartStage.md)\>?

Part stage (not used currently)

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

Full path to result STL file. Will be overwritten if exists

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SetBreakOnEndOfOperation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_Boolean_"></a> SetBreakOnEndOfOperation\(ComWrapper<ICamApiSimulator\>, bool\)

Should simulator break simulation on the end of operation

```csharp
public static void SetBreakOnEndOfOperation(this ComWrapper<ICamApiSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SetBreakOnErrors_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_Boolean_"></a> SetBreakOnErrors\(ComWrapper<ICamApiSimulator\>, bool\)

Should simulator break simulation on errors

```csharp
public static void SetBreakOnErrors(this ComWrapper<ICamApiSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SetBreakOnStopCommand_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_Boolean_"></a> SetBreakOnStopCommand\(ComWrapper<ICamApiSimulator\>, bool\)

Should simulator break simulation on special STOP command

```csharp
public static void SetBreakOnStopCommand(this ComWrapper<ICamApiSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SetChannelsVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_Boolean_"></a> SetChannelsVisible\(ComWrapper<ICamApiSimulator\>, bool\)

Whether the multi-channel view is enabled in the simulation tree

```csharp
public static void SetChannelsVisible(this ComWrapper<ICamApiSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SetCheckGouges_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_Boolean_"></a> SetCheckGouges\(ComWrapper<ICamApiSimulator\>, bool\)

Should simulator check for gouges

```csharp
public static void SetCheckGouges(this ComWrapper<ICamApiSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SetCheckHiddenNodesCollisions_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_Boolean_"></a> SetCheckHiddenNodesCollisions\(ComWrapper<ICamApiSimulator\>, bool\)

Should simulator check for collisions with hidden machine nodes (deepest detection level).
Setting this to true also enables CheckMachineCollisions and CheckHolderCollisions.

```csharp
public static void SetCheckHiddenNodesCollisions(this ComWrapper<ICamApiSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SetCheckHolderCollisions_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_Boolean_"></a> SetCheckHolderCollisions\(ComWrapper<ICamApiSimulator\>, bool\)

Should simulator check for holder collisions.
Setting this to false also disables CheckMachineCollisions and CheckHiddenNodesCollisions.

```csharp
public static void SetCheckHolderCollisions(this ComWrapper<ICamApiSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SetCheckMachineCollisions_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_Boolean_"></a> SetCheckMachineCollisions\(ComWrapper<ICamApiSimulator\>, bool\)

Should simulator check for machine collisions.
Setting this to true also enables CheckHolderCollisions.
Setting this to false also disables CheckHiddenNodesCollisions.

```csharp
public static void SetCheckMachineCollisions(this ComWrapper<ICamApiSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SetColoredWorkpiece_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_Boolean_"></a> SetColoredWorkpiece\(ComWrapper<ICamApiSimulator\>, bool\)

Whether the workpiece is rendered with colored toolpath traces

```csharp
public static void SetColoredWorkpiece(this ComWrapper<ICamApiSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SetCompensationCurveVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_Boolean_"></a> SetCompensationCurveVisible\(ComWrapper<ICamApiSimulator\>, bool\)

Whether tool compensation curve is shown in the simulation viewport

```csharp
public static void SetCompensationCurveVisible(this ComWrapper<ICamApiSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SetGCodeViewVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_Boolean_"></a> SetGCodeViewVisible\(ComWrapper<ICamApiSimulator\>, bool\)

Whether the G-code view (NC text + simulation by NC) is enabled

```csharp
public static void SetGCodeViewVisible(this ComWrapper<ICamApiSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SetMetallicWorkpiece_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_Boolean_"></a> SetMetallicWorkpiece\(ComWrapper<ICamApiSimulator\>, bool\)

Whether the workpiece is rendered with metallic shading

```csharp
public static void SetMetallicWorkpiece(this ComWrapper<ICamApiSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SetMultiChannelMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_Boolean_"></a> SetMultiChannelMode\(ComWrapper<ICamApiSimulator\>, bool\)

Set whether the multi-channel simulation mode is enabled.

```csharp
public static void SetMultiChannelMode(this ComWrapper<ICamApiSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SetRapidScalePower_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_Int32_"></a> SetRapidScalePower\(ComWrapper<ICamApiSimulator\>, int\)

Rapid motion scale as a power of 2: 0 = x1, 1 = x2, ..., 7 = x128

```csharp
public static void SetRapidScalePower(this ComWrapper<ICamApiSimulator> simulatorCom, int value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SetSimulationCurrentTime_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_Double_"></a> SetSimulationCurrentTime\(ComWrapper<ICamApiSimulator\>, double\)

Current simulation time in minutes from the beginning of the technological process

```csharp
public static void SetSimulationCurrentTime(this ComWrapper<ICamApiSimulator> simulatorCom, double value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SetSimulationMethod_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__CAMAPI_Simulator_TCamApiSimulationMethod_"></a> SetSimulationMethod\(ComWrapper<ICamApiSimulator\>, TCamApiSimulationMethod\)

Simulation method (solid / voxel 3D / voxel 5D)

```csharp
public static void SetSimulationMethod(this ComWrapper<ICamApiSimulator> simulatorCom, TCamApiSimulationMethod value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

`value` [TCamApiSimulationMethod](CAMAPI.Simulator.TCamApiSimulationMethod.md)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SetSmoothSimulationEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_Boolean_"></a> SetSmoothSimulationEnabled\(ComWrapper<ICamApiSimulator\>, bool\)

Smooth simulation mode: when true, toolpath is painted continuously along the trajectory;
when false, simulation advances per block

```csharp
public static void SetSmoothSimulationEnabled(this ComWrapper<ICamApiSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SetSourceModelVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_Boolean_"></a> SetSourceModelVisible\(ComWrapper<ICamApiSimulator\>, bool\)

Whether the source part model is shown in the simulation viewport

```csharp
public static void SetSourceModelVisible(this ComWrapper<ICamApiSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SetToolPathVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_Boolean_"></a> SetToolPathVisible\(ComWrapper<ICamApiSimulator\>, bool\)

Whether the toolpath polyline is shown in the simulation viewport

```csharp
public static void SetToolPathVisible(this ComWrapper<ICamApiSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SetToolVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_Boolean_"></a> SetToolVisible\(ComWrapper<ICamApiSimulator\>, bool\)

Whether the cutting tool is shown in the simulation viewport

```csharp
public static void SetToolVisible(this ComWrapper<ICamApiSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SetVideoMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__CAMAPI_Simulator_TCamApiVideoMode_"></a> SetVideoMode\(ComWrapper<ICamApiSimulator\>, TCamApiVideoMode\)

Visualization mode of the workpiece (Model / Rest / Cut-in)

```csharp
public static void SetVideoMode(this ComWrapper<ICamApiSimulator> simulatorCom, TCamApiVideoMode value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

`value` [TCamApiVideoMode](CAMAPI.Simulator.TCamApiVideoMode.md)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SetVisualization3DEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_Boolean_"></a> SetVisualization3DEnabled\(ComWrapper<ICamApiSimulator\>, bool\)

Whether 3D visualization mode is enabled (false = 2D-only mode)

```csharp
public static void SetVisualization3DEnabled(this ComWrapper<ICamApiSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SetWorkpieceColor_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_Int32_"></a> SetWorkpieceColor\(ComWrapper<ICamApiSimulator\>, int\)

Workpiece display color as packed RGB integer 0xRRGGBB

```csharp
public static void SetWorkpieceColor(this ComWrapper<ICamApiSimulator> simulatorCom, int value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SetWorkpieceVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_Boolean_"></a> SetWorkpieceVisible\(ComWrapper<ICamApiSimulator\>, bool\)

Whether the workpiece is shown in the simulation viewport

```csharp
public static void SetWorkpieceVisible(this ComWrapper<ICamApiSimulator> simulatorCom, bool value)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SimulationCurrentTime_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> SimulationCurrentTime\(ComWrapper<ICamApiSimulator\>\)

Current simulation time in minutes from the beginning of the technological process

```csharp
public static double SimulationCurrentTime(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SimulationMethod_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> SimulationMethod\(ComWrapper<ICamApiSimulator\>\)

Simulation method (solid / voxel 3D / voxel 5D)

```csharp
public static TCamApiSimulationMethod SimulationMethod(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

#### Returns

 [TCamApiSimulationMethod](CAMAPI.Simulator.TCamApiSimulationMethod.md)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SmoothSimulationEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> SmoothSimulationEnabled\(ComWrapper<ICamApiSimulator\>\)

Smooth simulation mode: when true, toolpath is painted continuously along the trajectory;
when false, simulation advances per block

```csharp
public static bool SmoothSimulationEnabled(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SmoothSimulationStart_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> SmoothSimulationStart\(ComWrapper<ICamApiSimulator\>\)

Smoothly start simulation from the current operation up to the end

```csharp
public static void SmoothSimulationStart(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SmoothSimulationStepBackward_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> SmoothSimulationStepBackward\(ComWrapper<ICamApiSimulator\>\)

Execute previous command in smooth simulation mode

```csharp
public static void SmoothSimulationStepBackward(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SmoothSimulationStepForward_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> SmoothSimulationStepForward\(ComWrapper<ICamApiSimulator\>\)

Execute next command in smooth simulation mode

```csharp
public static void SmoothSimulationStepForward(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SmoothSimulationStop_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> SmoothSimulationStop\(ComWrapper<ICamApiSimulator\>\)

Stop current process of smooth simulation

```csharp
public static void SmoothSimulationStop(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SourceModelVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> SourceModelVisible\(ComWrapper<ICamApiSimulator\>\)

Whether the source part model is shown in the simulation viewport

```csharp
public static bool SourceModelVisible(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_SwapPhysicMulti_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> SwapPhysicMulti\(ComWrapper<ICamApiSimulator\>\)

Swap between PhysicGOTO and MultiGOTO toolpath representation modes

```csharp
public static void SwapPhysicMulti(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_ToolPathVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> ToolPathVisible\(ComWrapper<ICamApiSimulator\>\)

Whether the toolpath polyline is shown in the simulation viewport

```csharp
public static bool ToolPathVisible(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_ToolVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> ToolVisible\(ComWrapper<ICamApiSimulator\>\)

Whether the cutting tool is shown in the simulation viewport

```csharp
public static bool ToolVisible(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_UnregisterHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__System_String_"></a> UnregisterHandler\(ComWrapper<ICamApiSimulator\>, string\)

Unsubscribe the handlers of simulator events registered with the identifier

```csharp
public static void UnregisterHandler(this ComWrapper<ICamApiSimulator> simulatorCom, string handlerIdent)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

[Simulator](CAMAPI.Simulator.md)

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

Identifier used on subscribing

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_VideoMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> VideoMode\(ComWrapper<ICamApiSimulator\>\)

Visualization mode of the workpiece (Model / Rest / Cut-in)

```csharp
public static TCamApiVideoMode VideoMode(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

#### Returns

 [TCamApiVideoMode](CAMAPI.Simulator.TCamApiVideoMode.md)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_Visualization3DEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> Visualization3DEnabled\(ComWrapper<ICamApiSimulator\>\)

Whether 3D visualization mode is enabled (false = 2D-only mode)

```csharp
public static bool Visualization3DEnabled(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_WorkpieceColor_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> WorkpieceColor\(ComWrapper<ICamApiSimulator\>\)

Workpiece display color as packed RGB integer 0xRRGGBB

```csharp
public static int WorkpieceColor(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_SimulatorHelper_WorkpieceVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Simulator_ICamApiSimulator__"></a> WorkpieceVisible\(ComWrapper<ICamApiSimulator\>\)

Whether the workpiece is shown in the simulation viewport

```csharp
public static bool WorkpieceVisible(this ComWrapper<ICamApiSimulator> simulatorCom)
```

#### Parameters

`simulatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

