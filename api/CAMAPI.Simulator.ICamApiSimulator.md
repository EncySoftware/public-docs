# <a id="CAMAPI_Simulator_ICamApiSimulator"></a> Interface ICamApiSimulator

Namespace: [CAMAPI.Simulator](CAMAPI.Simulator.md)  
Assembly: CAMAPI.Simulator.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("AF46B3B9-0DC7-4780-96D2-1B146E058330")]
public interface ICamApiSimulator
```

## Properties

### <a id="CAMAPI_Simulator_ICamApiSimulator_BreakOnEndOfOperation"></a> BreakOnEndOfOperation

```csharp
bool BreakOnEndOfOperation { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Simulator_ICamApiSimulator_BreakOnErrors"></a> BreakOnErrors

```csharp
bool BreakOnErrors { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Simulator_ICamApiSimulator_BreakOnStopCommand"></a> BreakOnStopCommand

```csharp
bool BreakOnStopCommand { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Simulator_ICamApiSimulator_Channel_System_Int32_"></a> Channel\[int\]

```csharp
ICamApiMcdChannel Channel[int Index] { get; }
```

#### Property Value

 [ICamApiMcdChannel](CAMAPI.Simulator.ICamApiMcdChannel.md)

### <a id="CAMAPI_Simulator_ICamApiSimulator_ChannelCount"></a> ChannelCount

```csharp
int ChannelCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Simulator_ICamApiSimulator_ChannelsVisible"></a> ChannelsVisible

```csharp
bool ChannelsVisible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Simulator_ICamApiSimulator_CheckGouges"></a> CheckGouges

```csharp
bool CheckGouges { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Simulator_ICamApiSimulator_CheckHiddenNodesCollisions"></a> CheckHiddenNodesCollisions

```csharp
bool CheckHiddenNodesCollisions { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Simulator_ICamApiSimulator_CheckHolderCollisions"></a> CheckHolderCollisions

```csharp
bool CheckHolderCollisions { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Simulator_ICamApiSimulator_CheckMachineCollisions"></a> CheckMachineCollisions

```csharp
bool CheckMachineCollisions { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Simulator_ICamApiSimulator_ColoredWorkpiece"></a> ColoredWorkpiece

```csharp
bool ColoredWorkpiece { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Simulator_ICamApiSimulator_CompensationCurveVisible"></a> CompensationCurveVisible

```csharp
bool CompensationCurveVisible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Simulator_ICamApiSimulator_GCodeViewVisible"></a> GCodeViewVisible

```csharp
bool GCodeViewVisible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Simulator_ICamApiSimulator_MetallicWorkpiece"></a> MetallicWorkpiece

```csharp
bool MetallicWorkpiece { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Simulator_ICamApiSimulator_MultiChannelMode"></a> MultiChannelMode

```csharp
bool MultiChannelMode { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Simulator_ICamApiSimulator_RapidScalePower"></a> RapidScalePower

```csharp
int RapidScalePower { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Simulator_ICamApiSimulator_SimulationCurrentTime"></a> SimulationCurrentTime

```csharp
double SimulationCurrentTime { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_Simulator_ICamApiSimulator_SimulationMethod"></a> SimulationMethod

```csharp
TCamApiSimulationMethod SimulationMethod { get; set; }
```

#### Property Value

 [TCamApiSimulationMethod](CAMAPI.Simulator.TCamApiSimulationMethod.md)

### <a id="CAMAPI_Simulator_ICamApiSimulator_SimulationSpeedPercent"></a> SimulationSpeedPercent

```csharp
int SimulationSpeedPercent { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Simulator_ICamApiSimulator_SmoothSimulationEnabled"></a> SmoothSimulationEnabled

```csharp
bool SmoothSimulationEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Simulator_ICamApiSimulator_SourceModelVisible"></a> SourceModelVisible

```csharp
bool SourceModelVisible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Simulator_ICamApiSimulator_ToolPathVisible"></a> ToolPathVisible

```csharp
bool ToolPathVisible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Simulator_ICamApiSimulator_ToolVisible"></a> ToolVisible

```csharp
bool ToolVisible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Simulator_ICamApiSimulator_VideoMode"></a> VideoMode

```csharp
TCamApiVideoMode VideoMode { get; set; }
```

#### Property Value

 [TCamApiVideoMode](CAMAPI.Simulator.TCamApiVideoMode.md)

### <a id="CAMAPI_Simulator_ICamApiSimulator_Visualization3DEnabled"></a> Visualization3DEnabled

```csharp
bool Visualization3DEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Simulator_ICamApiSimulator_WorkpieceColor"></a> WorkpieceColor

```csharp
int WorkpieceColor { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Simulator_ICamApiSimulator_WorkpieceVisible"></a> WorkpieceVisible

```csharp
bool WorkpieceVisible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMAPI_Simulator_ICamApiSimulator_DeleteChips"></a> DeleteChips\(\)

```csharp
void DeleteChips()
```

### <a id="CAMAPI_Simulator_ICamApiSimulator_FastSimulateAllOperations"></a> FastSimulateAllOperations\(\)

```csharp
void FastSimulateAllOperations()
```

### <a id="CAMAPI_Simulator_ICamApiSimulator_FastSimulateCurrentOperation"></a> FastSimulateCurrentOperation\(\)

```csharp
void FastSimulateCurrentOperation()
```

### <a id="CAMAPI_Simulator_ICamApiSimulator_FastSimulateUpToCurrentOperation"></a> FastSimulateUpToCurrentOperation\(\)

```csharp
void FastSimulateUpToCurrentOperation()
```

### <a id="CAMAPI_Simulator_ICamApiSimulator_GoToNextError"></a> GoToNextError\(\)

```csharp
void GoToNextError()
```

### <a id="CAMAPI_Simulator_ICamApiSimulator_GoToPrevError"></a> GoToPrevError\(\)

```csharp
void GoToPrevError()
```

### <a id="CAMAPI_Simulator_ICamApiSimulator_RegisterHandler_System_String_CAMAPI_EventHandler_ICamApiEventHandler_CAMAPI_Generic_List_IListString_CAMAPI_ResultStatus_TResultStatus__"></a> RegisterHandler\(string, ICamApiEventHandler, IListString, out TResultStatus\)

```csharp
void RegisterHandler(string HandlerIdent, ICamApiEventHandler Handler, IListString Events, out TResultStatus ResultStatus)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Handler` [ICamApiEventHandler](CAMAPI.EventHandler.ICamApiEventHandler.md)

`Events` [IListString](CAMAPI.Generic.List.IListString.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Simulator_ICamApiSimulator_ResetSimulationResults"></a> ResetSimulationResults\(\)

```csharp
void ResetSimulationResults()
```

### <a id="CAMAPI_Simulator_ICamApiSimulator_ResetWorkpiece"></a> ResetWorkpiece\(\)

```csharp
void ResetWorkpiece()
```

### <a id="CAMAPI_Simulator_ICamApiSimulator_SaveMachiningResultToSTL_CAMAPI_PartStage_ICamApiPartStage_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SaveMachiningResultToSTL\(ICamApiPartStage, string, out TResultStatus\)

```csharp
void SaveMachiningResultToSTL(ICamApiPartStage PartStage, string FileName, out TResultStatus ResultStatus)
```

#### Parameters

`PartStage` [ICamApiPartStage](CAMAPI.PartStage.ICamApiPartStage.md)

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Simulator_ICamApiSimulator_SmoothSimulationStart"></a> SmoothSimulationStart\(\)

```csharp
void SmoothSimulationStart()
```

### <a id="CAMAPI_Simulator_ICamApiSimulator_SmoothSimulationStepBackward"></a> SmoothSimulationStepBackward\(\)

```csharp
void SmoothSimulationStepBackward()
```

### <a id="CAMAPI_Simulator_ICamApiSimulator_SmoothSimulationStepForward"></a> SmoothSimulationStepForward\(\)

```csharp
void SmoothSimulationStepForward()
```

### <a id="CAMAPI_Simulator_ICamApiSimulator_SmoothSimulationStop"></a> SmoothSimulationStop\(\)

```csharp
void SmoothSimulationStop()
```

### <a id="CAMAPI_Simulator_ICamApiSimulator_SwapPhysicMulti"></a> SwapPhysicMulti\(\)

```csharp
void SwapPhysicMulti()
```

### <a id="CAMAPI_Simulator_ICamApiSimulator_UnregisterHandler_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> UnregisterHandler\(string, out TResultStatus\)

```csharp
void UnregisterHandler(string HandlerIdent, out TResultStatus ResultStatus)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

