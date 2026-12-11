# <a id="CAMIPC_Simulator_ICamIpcSimulator"></a> Interface ICamIpcSimulator

Namespace: [CAMIPC.Simulator](CAMIPC.Simulator.md)  
Assembly: CAMIPC.Simulator.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("ABB53F60-55A5-4F65-A133-FD32E37BC775")]
public interface ICamIpcSimulator
```

## Properties

### <a id="CAMIPC_Simulator_ICamIpcSimulator_BreakOnEndOfOperation"></a> BreakOnEndOfOperation

```csharp
bool BreakOnEndOfOperation { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Simulator_ICamIpcSimulator_BreakOnErrors"></a> BreakOnErrors

```csharp
bool BreakOnErrors { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Simulator_ICamIpcSimulator_BreakOnStopCommand"></a> BreakOnStopCommand

```csharp
bool BreakOnStopCommand { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Simulator_ICamIpcSimulator_CheckGouges"></a> CheckGouges

```csharp
bool CheckGouges { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Simulator_ICamIpcSimulator_CheckHiddenNodesCollisions"></a> CheckHiddenNodesCollisions

```csharp
bool CheckHiddenNodesCollisions { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Simulator_ICamIpcSimulator_CheckHolderCollisions"></a> CheckHolderCollisions

```csharp
bool CheckHolderCollisions { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Simulator_ICamIpcSimulator_CheckMachineCollisions"></a> CheckMachineCollisions

```csharp
bool CheckMachineCollisions { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Simulator_ICamIpcSimulator_CompensationCurveVisible"></a> CompensationCurveVisible

```csharp
bool CompensationCurveVisible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Simulator_ICamIpcSimulator_MultiChannelMode"></a> MultiChannelMode

```csharp
bool MultiChannelMode { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Simulator_ICamIpcSimulator_RapidScalePower"></a> RapidScalePower

```csharp
int RapidScalePower { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Simulator_ICamIpcSimulator_SimulationMethod"></a> SimulationMethod

```csharp
TCamIpcSimulationMethod SimulationMethod { get; set; }
```

#### Property Value

 [TCamIpcSimulationMethod](CAMIPC.Simulator.TCamIpcSimulationMethod.md)

### <a id="CAMIPC_Simulator_ICamIpcSimulator_SimulationSpeedPercent"></a> SimulationSpeedPercent

```csharp
int SimulationSpeedPercent { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Simulator_ICamIpcSimulator_SmoothSimulationEnabled"></a> SmoothSimulationEnabled

```csharp
bool SmoothSimulationEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMIPC_Simulator_ICamIpcSimulator_FastSimulateAllOperations"></a> FastSimulateAllOperations\(\)

```csharp
void FastSimulateAllOperations()
```

### <a id="CAMIPC_Simulator_ICamIpcSimulator_FastSimulateCurrentOperation"></a> FastSimulateCurrentOperation\(\)

```csharp
void FastSimulateCurrentOperation()
```

### <a id="CAMIPC_Simulator_ICamIpcSimulator_FastSimulateUpToCurrentOperation"></a> FastSimulateUpToCurrentOperation\(\)

```csharp
void FastSimulateUpToCurrentOperation()
```

### <a id="CAMIPC_Simulator_ICamIpcSimulator_GetChannel_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetChannel\(int, ref TExecuteContext\)

```csharp
ICamIpcMcdChannel GetChannel(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMcdChannel](CAMIPC.Simulator.ICamIpcMcdChannel.md)

### <a id="CAMIPC_Simulator_ICamIpcSimulator_GetChannelCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetChannelCount\(ref TExecuteContext\)

```csharp
int GetChannelCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Simulator_ICamIpcSimulator_GoToNextError"></a> GoToNextError\(\)

```csharp
void GoToNextError()
```

### <a id="CAMIPC_Simulator_ICamIpcSimulator_GoToPrevError"></a> GoToPrevError\(\)

```csharp
void GoToPrevError()
```

### <a id="CAMIPC_Simulator_ICamIpcSimulator_RegisterHandler_System_String_CAMIPC_EventHandler_ICamIpcEventHandler_CAMIPC_EventHandler_ICamIpcEventListener_CAMIPC_ExecuteContext_TExecuteContext__"></a> RegisterHandler\(string, ICamIpcEventHandler, ICamIpcEventListener, ref TExecuteContext\)

```csharp
void RegisterHandler(string HandlerIdent, ICamIpcEventHandler Handler, ICamIpcEventListener Listener, ref TExecuteContext ExecuteContext)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Handler` [ICamIpcEventHandler](CAMIPC.EventHandler.ICamIpcEventHandler.md)

`Listener` [ICamIpcEventListener](CAMIPC.EventHandler.ICamIpcEventListener.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Simulator_ICamIpcSimulator_ResetSimulationResults"></a> ResetSimulationResults\(\)

```csharp
void ResetSimulationResults()
```

### <a id="CAMIPC_Simulator_ICamIpcSimulator_SaveMachiningResultToSTL_CAMIPC_PartStage_ICamIpcPartStage_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SaveMachiningResultToSTL\(ICamIpcPartStage, string, ref TExecuteContext\)

```csharp
void SaveMachiningResultToSTL(ICamIpcPartStage PartStage, string FileName, ref TExecuteContext ExecuteContext)
```

#### Parameters

`PartStage` [ICamIpcPartStage](CAMIPC.PartStage.ICamIpcPartStage.md)

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Simulator_ICamIpcSimulator_SmoothSimulationStart"></a> SmoothSimulationStart\(\)

```csharp
void SmoothSimulationStart()
```

### <a id="CAMIPC_Simulator_ICamIpcSimulator_SmoothSimulationStepBackward"></a> SmoothSimulationStepBackward\(\)

```csharp
void SmoothSimulationStepBackward()
```

### <a id="CAMIPC_Simulator_ICamIpcSimulator_SmoothSimulationStepForward"></a> SmoothSimulationStepForward\(\)

```csharp
void SmoothSimulationStepForward()
```

### <a id="CAMIPC_Simulator_ICamIpcSimulator_SmoothSimulationStop"></a> SmoothSimulationStop\(\)

```csharp
void SmoothSimulationStop()
```

### <a id="CAMIPC_Simulator_ICamIpcSimulator_UnregisterHandler_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> UnregisterHandler\(string, ref TExecuteContext\)

```csharp
void UnregisterHandler(string HandlerIdent, ref TExecuteContext ExecuteContext)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

