# <a id="CAMAPI_TechOperation_ICamApiTechOperation"></a> Interface ICamApiTechOperation

Namespace: [CAMAPI.TechOperation](CAMAPI.TechOperation.md)  
Assembly: CAMAPI.TechOperation.dll  

```csharp
[Guid("C0384D7A-9E7C-4867-87AA-42642AF3186C")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiTechOperation
```

## Properties

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_ApproachCalculated"></a> ApproachCalculated

```csharp
bool ApproachCalculated { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_ApproachRule"></a> ApproachRule

```csharp
string ApproachRule { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_Calculated"></a> Calculated

```csharp
bool Calculated { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_ChannelIndex"></a> ChannelIndex

```csharp
int ChannelIndex { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_Enabled"></a> Enabled

```csharp
bool Enabled { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_FullName"></a> FullName

```csharp
string FullName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_Id"></a> Id

```csharp
string Id { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_IsCollisionError"></a> IsCollisionError

```csharp
bool IsCollisionError { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_IsCompensationError"></a> IsCompensationError

```csharp
bool IsCompensationError { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_IsError"></a> IsError

```csharp
bool IsError { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_IsGougeError"></a> IsGougeError

```csharp
bool IsGougeError { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_IsGroup"></a> IsGroup

```csharp
bool IsGroup { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_IsHolderError"></a> IsHolderError

```csharp
bool IsHolderError { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_IsMachiningResultCalculated"></a> IsMachiningResultCalculated

```csharp
bool IsMachiningResultCalculated { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_IsPlungeError"></a> IsPlungeError

```csharp
bool IsPlungeError { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_IsRapidError"></a> IsRapidError

```csharp
bool IsRapidError { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_IsToolOverloadError"></a> IsToolOverloadError

```csharp
bool IsToolOverloadError { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_IsTravelError"></a> IsTravelError

```csharp
bool IsTravelError { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_IsTurnDirectionError"></a> IsTurnDirectionError

```csharp
bool IsTurnDirectionError { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_LCS"></a> LCS

```csharp
TST3DMatrix LCS { get; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_Machine"></a> Machine

```csharp
ICamApiMachine Machine { get; }
```

#### Property Value

 [ICamApiMachine](CAMAPI.Machine.ICamApiMachine.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_MachineConfiguration"></a> MachineConfiguration

```csharp
ICamApiMachineConfiguration MachineConfiguration { get; }
```

#### Property Value

 [ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_McdTree"></a> McdTree

```csharp
ICamApiMcdTree McdTree { get; }
```

#### Property Value

 [ICamApiMcdTree](CAMAPI.TechOperation.ICamApiMcdTree.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_ModelFormerFixtures"></a> ModelFormerFixtures

```csharp
ICamApiModelFormer ModelFormerFixtures { get; }
```

#### Property Value

 [ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_ModelFormerHoles"></a> ModelFormerHoles

```csharp
ICamApiModelFormer ModelFormerHoles { get; }
```

#### Property Value

 [ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_ModelFormerJobAssignment"></a> ModelFormerJobAssignment

```csharp
ICamApiModelFormer ModelFormerJobAssignment { get; }
```

#### Property Value

 [ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_ModelFormerPart"></a> ModelFormerPart

```csharp
ICamApiModelFormer ModelFormerPart { get; }
```

#### Property Value

 [ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_ModelFormerRestrictions"></a> ModelFormerRestrictions

```csharp
ICamApiModelFormer ModelFormerRestrictions { get; }
```

#### Property Value

 [ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_ModelFormerWorkpiece"></a> ModelFormerWorkpiece

```csharp
ICamApiModelFormer ModelFormerWorkpiece { get; }
```

#### Property Value

 [ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_Name"></a> Name

```csharp
string Name { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_NeedDeleteChips"></a> NeedDeleteChips

```csharp
bool NeedDeleteChips { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_Notes"></a> Notes

```csharp
string Notes { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_OperationTag"></a> OperationTag

```csharp
string OperationTag { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_OperationType"></a> OperationType

```csharp
string OperationType { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_PartIndex"></a> PartIndex

```csharp
int PartIndex { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_RecoveryMcdTree"></a> RecoveryMcdTree

```csharp
ICamApiMcdTree RecoveryMcdTree { get; }
```

#### Property Value

 [ICamApiMcdTree](CAMAPI.TechOperation.ICamApiMcdTree.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_ResetToolpathLocked"></a> ResetToolpathLocked

```csharp
bool ResetToolpathLocked { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_ReturnCalculated"></a> ReturnCalculated

```csharp
bool ReturnCalculated { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_ReturnRule"></a> ReturnRule

```csharp
string ReturnRule { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_RevertToCalculatedInputsAvailable"></a> RevertToCalculatedInputsAvailable

```csharp
bool RevertToCalculatedInputsAvailable { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_SetupStageIndex"></a> SetupStageIndex

```csharp
int SetupStageIndex { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_Simulated"></a> Simulated

```csharp
bool Simulated { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_Technologist"></a> Technologist

```csharp
ICamApiTechOperationOwner Technologist { get; }
```

#### Property Value

 [ICamApiTechOperationOwner](CAMAPI.TechOperation.ICamApiTechOperationOwner.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_ToolEntity"></a> ToolEntity

```csharp
ICamApiMachiningTool ToolEntity { get; }
```

#### Property Value

 [ICamApiMachiningTool](CAMAPI.Tools.ICamApiMachiningTool.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_Units"></a> Units

```csharp
TSTSystemUnits Units { get; }
```

#### Property Value

 [TSTSystemUnits](STTypes.TSTSystemUnits.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_WorkpieceCoordinateSystem"></a> WorkpieceCoordinateSystem

```csharp
ICamApiWorkpieceCoordinateSystem WorkpieceCoordinateSystem { get; }
```

#### Property Value

 [ICamApiWorkpieceCoordinateSystem](CAMAPI.Workpiece.ICamApiWorkpieceCoordinateSystem.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_XMLProp"></a> XMLProp

```csharp
IST_XMLPropPointer XMLProp { get; }
```

#### Property Value

 [IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)

## Methods

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_ExportToolpath_CAMAPI_MCDFormerTypes_ICamApiExportToolpathReceiver_CAMAPI_ResultStatus_TResultStatus__"></a> ExportToolpath\(ICamApiExportToolpathReceiver, out TResultStatus\)

```csharp
void ExportToolpath(ICamApiExportToolpathReceiver ToolpathReceiver, out TResultStatus ResultStatus)
```

#### Parameters

`ToolpathReceiver` [ICamApiExportToolpathReceiver](CAMAPI.MCDFormerTypes.ICamApiExportToolpathReceiver.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_GetApproachRuleIsCustom_CAMAPI_TechOperation_ICamApiApproachReturnRule__CAMAPI_ResultStatus_TResultStatus__"></a> GetApproachRuleIsCustom\(out ICamApiApproachReturnRule, out TResultStatus\)

```csharp
bool GetApproachRuleIsCustom(out ICamApiApproachReturnRule Rule, out TResultStatus ResultStatus)
```

#### Parameters

`Rule` [ICamApiApproachReturnRule](CAMAPI.TechOperation.ICamApiApproachReturnRule.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_GetBlocksStatistics_CAMAPI_TechOperation_TCamApiTechOperationBlocksStatistics__CAMAPI_ResultStatus_TResultStatus__"></a> GetBlocksStatistics\(out TCamApiTechOperationBlocksStatistics, out TResultStatus\)

```csharp
void GetBlocksStatistics(out TCamApiTechOperationBlocksStatistics Statistics, out TResultStatus ResultStatus)
```

#### Parameters

`Statistics` [TCamApiTechOperationBlocksStatistics](CAMAPI.TechOperation.TCamApiTechOperationBlocksStatistics.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_GetCoolantTubeInfo_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetCoolantTubeInfo\(int, out TResultStatus\)

```csharp
TCamApiCoolantTubeInfo GetCoolantTubeInfo(int TubeIndex, out TResultStatus ResultStatus)
```

#### Parameters

`TubeIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TCamApiCoolantTubeInfo](CAMAPI.TechOperation.TCamApiCoolantTubeInfo.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_GetCoolantTubeState_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetCoolantTubeState\(int, out TResultStatus\)

```csharp
bool GetCoolantTubeState(int TubeIndex, out TResultStatus ResultStatus)
```

#### Parameters

`TubeIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_GetCoolantTubesCount"></a> GetCoolantTubesCount\(\)

```csharp
int GetCoolantTubesCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_GetFeedValue_CAMAPI_MCDFormerTypes_TFeedTypeFlag_CAMAPI_ResultStatus_TResultStatus__"></a> GetFeedValue\(TFeedTypeFlag, out TResultStatus\)

```csharp
TCamApiFeedInfo GetFeedValue(TFeedTypeFlag FeedType, out TResultStatus ResultStatus)
```

#### Parameters

`FeedType` [TFeedTypeFlag](CAMAPI.MCDFormerTypes.TFeedTypeFlag.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TCamApiFeedInfo](CAMAPI.TechOperation.TCamApiFeedInfo.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_GetFirstChildOperation_CAMAPI_TechOperation_TCamApiReorderingMode_"></a> GetFirstChildOperation\(TCamApiReorderingMode\)

```csharp
ICamApiTechOperation GetFirstChildOperation(TCamApiReorderingMode ReorderingMode)
```

#### Parameters

`ReorderingMode` [TCamApiReorderingMode](CAMAPI.TechOperation.TCamApiReorderingMode.md)

#### Returns

 [ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_GetLengthStatistics_CAMAPI_TechOperation_TCamApiTechOperationLengthStatistics__CAMAPI_ResultStatus_TResultStatus__"></a> GetLengthStatistics\(out TCamApiTechOperationLengthStatistics, out TResultStatus\)

```csharp
void GetLengthStatistics(out TCamApiTechOperationLengthStatistics Statistics, out TResultStatus ResultStatus)
```

#### Parameters

`Statistics` [TCamApiTechOperationLengthStatistics](CAMAPI.TechOperation.TCamApiTechOperationLengthStatistics.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_GetNextSiblingOperation_CAMAPI_TechOperation_TCamApiReorderingMode_"></a> GetNextSiblingOperation\(TCamApiReorderingMode\)

```csharp
ICamApiTechOperation GetNextSiblingOperation(TCamApiReorderingMode ReorderingMode)
```

#### Parameters

`ReorderingMode` [TCamApiReorderingMode](CAMAPI.TechOperation.TCamApiReorderingMode.md)

#### Returns

 [ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_GetOperationDefaults"></a> GetOperationDefaults\(\)

```csharp
string GetOperationDefaults()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_GetParentOperation_CAMAPI_TechOperation_TCamApiReorderingMode_"></a> GetParentOperation\(TCamApiReorderingMode\)

```csharp
ICamApiTechOperation GetParentOperation(TCamApiReorderingMode ReorderingMode)
```

#### Parameters

`ReorderingMode` [TCamApiReorderingMode](CAMAPI.TechOperation.TCamApiReorderingMode.md)

#### Returns

 [ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_GetPropIterator_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetPropIterator\(string, out TResultStatus\)

```csharp
IST_CustomPropIterator GetPropIterator(string PageID, out TResultStatus ResultStatus)
```

#### Parameters

`PageID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IST\_CustomPropIterator](STCustomPropTypes.IST_CustomPropIterator.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_GetRedundantAxesOptimizer_CAMAPI_ResultStatus_TResultStatus__"></a> GetRedundantAxesOptimizer\(out TResultStatus\)

```csharp
ICamApiRedundantAxesOptimizer GetRedundantAxesOptimizer(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_GetReturnRuleIsCustom_CAMAPI_TechOperation_ICamApiApproachReturnRule__CAMAPI_ResultStatus_TResultStatus__"></a> GetReturnRuleIsCustom\(out ICamApiApproachReturnRule, out TResultStatus\)

```csharp
bool GetReturnRuleIsCustom(out ICamApiApproachReturnRule Rule, out TResultStatus ResultStatus)
```

#### Parameters

`Rule` [ICamApiApproachReturnRule](CAMAPI.TechOperation.ICamApiApproachReturnRule.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_GetSpindleState"></a> GetSpindleState\(\)

```csharp
TCamApiSpindleState GetSpindleState()
```

#### Returns

 [TCamApiSpindleState](CAMAPI.TechOperation.TCamApiSpindleState.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_GetStocks_CAMAPI_TechOperation_TCamApiTechOperationStocks__CAMAPI_ResultStatus_TResultStatus__"></a> GetStocks\(out TCamApiTechOperationStocks, out TResultStatus\)

```csharp
void GetStocks(out TCamApiTechOperationStocks Stocks, out TResultStatus ResultStatus)
```

#### Parameters

`Stocks` [TCamApiTechOperationStocks](CAMAPI.TechOperation.TCamApiTechOperationStocks.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_GetTimeStatistics_CAMAPI_TechOperation_TCamApiTechOperationTimeStatistics__CAMAPI_ResultStatus_TResultStatus__"></a> GetTimeStatistics\(out TCamApiTechOperationTimeStatistics, out TResultStatus\)

```csharp
void GetTimeStatistics(out TCamApiTechOperationTimeStatistics Statistics, out TResultStatus ResultStatus)
```

#### Parameters

`Statistics` [TCamApiTechOperationTimeStatistics](CAMAPI.TechOperation.TCamApiTechOperationTimeStatistics.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_GetUserParameters_CAMAPI_ResultStatus_TResultStatus__"></a> GetUserParameters\(out TResultStatus\)

```csharp
ICamApiUserParametersList GetUserParameters(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiUserParametersList](CAMAPI.TechOperation.ICamApiUserParametersList.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_GetVolumeStatistics_CAMAPI_TechOperation_TCamApiTechOperationVolumeStatistics__CAMAPI_ResultStatus_TResultStatus__"></a> GetVolumeStatistics\(out TCamApiTechOperationVolumeStatistics, out TResultStatus\)

```csharp
void GetVolumeStatistics(out TCamApiTechOperationVolumeStatistics Statistics, out TResultStatus ResultStatus)
```

#### Parameters

`Statistics` [TCamApiTechOperationVolumeStatistics](CAMAPI.TechOperation.TCamApiTechOperationVolumeStatistics.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_HasToolpath"></a> HasToolpath\(\)

```csharp
bool HasToolpath()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_InitMachineEvaluator_CAMAPI_Machine_ICamApiMachineEvaluator_CAMAPI_ResultStatus_TResultStatus__"></a> InitMachineEvaluator\(ICamApiMachineEvaluator, out TResultStatus\)

```csharp
void InitMachineEvaluator(ICamApiMachineEvaluator MachineEvaluator, out TResultStatus ResultStatus)
```

#### Parameters

`MachineEvaluator` [ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_IsInputPathRevertable_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> IsInputPathRevertable\(string, out TResultStatus\)

```csharp
bool IsInputPathRevertable(string Path, out TResultStatus ResultStatus)
```

#### Parameters

`Path` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_LoadFromXmlProp_STXMLPropTypes_IST_XMLPropPointer_CAMAPI_ResultStatus_TResultStatus__"></a> LoadFromXmlProp\(IST\_XMLPropPointer, out TResultStatus\)

```csharp
void LoadFromXmlProp(IST_XMLPropPointer XMLProp, out TResultStatus ResultStatus)
```

#### Parameters

`XMLProp` [IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_RegisterHandler_System_String_CAMAPI_EventHandler_ICamApiEventHandler_CAMAPI_Generic_List_IListString_CAMAPI_ResultStatus_TResultStatus__"></a> RegisterHandler\(string, ICamApiEventHandler, IListString, out TResultStatus\)

```csharp
void RegisterHandler(string HandlerIdent, ICamApiEventHandler Handler, IListString Events, out TResultStatus ResultStatus)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Handler` [ICamApiEventHandler](CAMAPI.EventHandler.ICamApiEventHandler.md)

`Events` [IListString](CAMAPI.Generic.List.IListString.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_RevertInputPathToCalculatedInputs_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> RevertInputPathToCalculatedInputs\(string, out TResultStatus\)

```csharp
void RevertInputPathToCalculatedInputs(string Path, out TResultStatus ResultStatus)
```

#### Parameters

`Path` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_RevertToCalculatedInputs_CAMAPI_ResultStatus_TResultStatus__"></a> RevertToCalculatedInputs\(out TResultStatus\)

```csharp
void RevertToCalculatedInputs(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_SaveToXmlProp_STXMLPropTypes_IST_XMLPropPointer__CAMAPI_ResultStatus_TResultStatus__"></a> SaveToXmlProp\(out IST\_XMLPropPointer, out TResultStatus\)

```csharp
void SaveToXmlProp(out IST_XMLPropPointer XMLProp, out TResultStatus ResultStatus)
```

#### Parameters

`XMLProp` [IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_SetApproachRuleIsCustom_CAMAPI_TechOperation_ICamApiApproachReturnRule_CAMAPI_ResultStatus_TResultStatus__"></a> SetApproachRuleIsCustom\(ICamApiApproachReturnRule, out TResultStatus\)

```csharp
void SetApproachRuleIsCustom(ICamApiApproachReturnRule Rule, out TResultStatus ResultStatus)
```

#### Parameters

`Rule` [ICamApiApproachReturnRule](CAMAPI.TechOperation.ICamApiApproachReturnRule.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_SetCoolantTubeState_System_Int32_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> SetCoolantTubeState\(int, bool, out TResultStatus\)

```csharp
void SetCoolantTubeState(int TubeIndex, bool State, out TResultStatus ResultStatus)
```

#### Parameters

`TubeIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`State` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_SetFeedOutputMeasurement_CAMAPI_MCDFormerTypes_TFeedTypeFlag_CAMAPI_TechOperation_TCamApiFeedMeasurement_CAMAPI_ResultStatus_TResultStatus__"></a> SetFeedOutputMeasurement\(TFeedTypeFlag, TCamApiFeedMeasurement, out TResultStatus\)

```csharp
void SetFeedOutputMeasurement(TFeedTypeFlag FeedType, TCamApiFeedMeasurement OutputMeasurement, out TResultStatus ResultStatus)
```

#### Parameters

`FeedType` [TFeedTypeFlag](CAMAPI.MCDFormerTypes.TFeedTypeFlag.md)

`OutputMeasurement` [TCamApiFeedMeasurement](CAMAPI.TechOperation.TCamApiFeedMeasurement.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_SetFeedValue_CAMAPI_MCDFormerTypes_TFeedTypeFlag_CAMAPI_TechOperation_TCamApiFeedMeasurement_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetFeedValue\(TFeedTypeFlag, TCamApiFeedMeasurement, double, out TResultStatus\)

```csharp
void SetFeedValue(TFeedTypeFlag FeedType, TCamApiFeedMeasurement InputMeasurement, double Value, out TResultStatus ResultStatus)
```

#### Parameters

`FeedType` [TFeedTypeFlag](CAMAPI.MCDFormerTypes.TFeedTypeFlag.md)

`InputMeasurement` [TCamApiFeedMeasurement](CAMAPI.TechOperation.TCamApiFeedMeasurement.md)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_SetReturnRuleIsCustom_CAMAPI_TechOperation_ICamApiApproachReturnRule_CAMAPI_ResultStatus_TResultStatus__"></a> SetReturnRuleIsCustom\(ICamApiApproachReturnRule, out TResultStatus\)

```csharp
void SetReturnRuleIsCustom(ICamApiApproachReturnRule Rule, out TResultStatus ResultStatus)
```

#### Parameters

`Rule` [ICamApiApproachReturnRule](CAMAPI.TechOperation.ICamApiApproachReturnRule.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_SetSpindleGearBoxRange_System_Int32_"></a> SetSpindleGearBoxRange\(int\)

```csharp
void SetSpindleGearBoxRange(int Range)
```

#### Parameters

`Range` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_SetSpindleMaxRPMValue_System_Double_"></a> SetSpindleMaxRPMValue\(double\)

```csharp
void SetSpindleMaxRPMValue(double MaxRPMValue)
```

#### Parameters

`MaxRPMValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_SetSpindleRotationByDefault"></a> SetSpindleRotationByDefault\(\)

```csharp
void SetSpindleRotationByDefault()
```

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_SetSpindleRotationDirection_CAMAPI_TechOperation_TCamApiSpindleRotationDirection_"></a> SetSpindleRotationDirection\(TCamApiSpindleRotationDirection\)

```csharp
void SetSpindleRotationDirection(TCamApiSpindleRotationDirection direction)
```

#### Parameters

`direction` [TCamApiSpindleRotationDirection](CAMAPI.TechOperation.TCamApiSpindleRotationDirection.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_SetSpindleRotationsToCSS_System_Double_"></a> SetSpindleRotationsToCSS\(double\)

```csharp
void SetSpindleRotationsToCSS(double SurfaceSpeedValue)
```

#### Parameters

`SurfaceSpeedValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_SetSpindleRotationsToOff"></a> SetSpindleRotationsToOff\(\)

```csharp
void SetSpindleRotationsToOff()
```

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_SetSpindleRotationsToRPM_System_Double_"></a> SetSpindleRotationsToRPM\(double\)

```csharp
void SetSpindleRotationsToRPM(double RPMValue)
```

#### Parameters

`RPMValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_UnregisterHandler_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> UnregisterHandler\(string, out TResultStatus\)

```csharp
void UnregisterHandler(string HandlerIdent, out TResultStatus ResultStatus)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_TechOperation_ICamApiTechOperation_UsesCSType_CAMAPI_TechOperation_TCamApiOperationCSType_"></a> UsesCSType\(TCamApiOperationCSType\)

```csharp
bool UsesCSType(TCamApiOperationCSType CSType)
```

#### Parameters

`CSType` [TCamApiOperationCSType](CAMAPI.TechOperation.TCamApiOperationCSType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

