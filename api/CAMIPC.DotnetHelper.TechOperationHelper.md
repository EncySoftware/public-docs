# <a id="CAMIPC_DotnetHelper_TechOperationHelper"></a> Class TechOperationHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)

```csharp
public static class TechOperationHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[TechOperationHelper](CAMIPC.DotnetHelper.TechOperationHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_ApplyApproachRuleAsCustom_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> ApplyApproachRuleAsCustom\(ComWrapper<ICamIpcTechOperation\>\)

Persist the operation's current live approach command list as its Custom approach.

```csharp
public static void ApplyApproachRuleAsCustom(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_ApplyReturnRuleAsCustom_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> ApplyReturnRuleAsCustom\(ComWrapper<ICamIpcTechOperation\>\)

Persist the operation's current live return command list as its Custom return.

```csharp
public static void ApplyReturnRuleAsCustom(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_Calculated_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> Calculated\(ComWrapper<ICamIpcTechOperation\>\)

Has the toolpath of the operation been computed. False after a calculation the operation
took no part in - no geometry, no tool, out of limits - which is NOT reported as an error
of the calculation itself.

```csharp
public static bool Calculated(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_ChannelIndex_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> ChannelIndex\(ComWrapper<ICamIpcTechOperation\>\)

Zero-based index of the simulator channel this operation is assigned to.
Always 0 on single-channel machines.

```csharp
public static int ChannelIndex(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_GetApproachIsCustom_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> GetApproachIsCustom\(ComWrapper<ICamIpcTechOperation\>\)

Whether the operation's current approach is a Custom rule.

```csharp
public static bool GetApproachIsCustom(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_GetApproachRule_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> GetApproachRule\(ComWrapper<ICamIpcTechOperation\>\)

The operation's approach transition as an editable rule (live over the operation).
Mutate its commands, then call [ApplyApproachRuleAsCustom(ComWrapper\<ICamIpcTechOperation\>)](CAMIPC.DotnetHelper.TechOperationHelper.md#CAMIPC_DotnetHelper_TechOperationHelper_ApplyApproachRuleAsCustom_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__) to persist.

```csharp
public static ComWrapper<ICamIpcApproachReturnRule> GetApproachRule(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApproachReturnRule](CAMIPC.TechOperation.ICamIpcApproachReturnRule.md)\>

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_GetBlocksStatistics_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> GetBlocksStatistics\(ComWrapper<ICamIpcTechOperation\>\)

Block count statistics of the toolpath.

```csharp
public static TCamApiTechOperationBlocksStatistics GetBlocksStatistics(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

#### Returns

 [TCamApiTechOperationBlocksStatistics](CAMAPI.TechOperation.TCamApiTechOperationBlocksStatistics.md)

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_GetLengthStatistics_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> GetLengthStatistics\(ComWrapper<ICamIpcTechOperation\>\)

Length statistics of the toolpath.

```csharp
public static TCamApiTechOperationLengthStatistics GetLengthStatistics(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

#### Returns

 [TCamApiTechOperationLengthStatistics](CAMAPI.TechOperation.TCamApiTechOperationLengthStatistics.md)

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_GetNeedDeleteChips_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> GetNeedDeleteChips\(ComWrapper<ICamIpcTechOperation\>\)

Whether chips need to be deleted before this operation

```csharp
public static bool GetNeedDeleteChips(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_GetRedundantAxesOptimizer_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> GetRedundantAxesOptimizer\(ComWrapper<ICamIpcTechOperation\>\)

Redundant axes optimizer of the operation, on the machine of the project. Throws when the
operation has no redundant axes data.

```csharp
public static ComWrapper<ICamIpcRedundantAxesOptimizer> GetRedundantAxesOptimizer(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcRedundantAxesOptimizer](CAMIPC.TechOperation.ICamIpcRedundantAxesOptimizer.md)\>

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_GetReturnIsCustom_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> GetReturnIsCustom\(ComWrapper<ICamIpcTechOperation\>\)

Whether the operation's current return is a Custom rule.

```csharp
public static bool GetReturnIsCustom(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_GetReturnRule_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> GetReturnRule\(ComWrapper<ICamIpcTechOperation\>\)

The operation's return transition as an editable rule (live over the operation).
Mutate its commands, then call [ApplyReturnRuleAsCustom(ComWrapper\<ICamIpcTechOperation\>)](CAMIPC.DotnetHelper.TechOperationHelper.md#CAMIPC_DotnetHelper_TechOperationHelper_ApplyReturnRuleAsCustom_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__) to persist.

```csharp
public static ComWrapper<ICamIpcApproachReturnRule> GetReturnRule(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApproachReturnRule](CAMIPC.TechOperation.ICamIpcApproachReturnRule.md)\>

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_GetTimeStatistics_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> GetTimeStatistics\(ComWrapper<ICamIpcTechOperation\>\)

Time statistics of the toolpath in seconds, the total is their sum. The root operation gives the whole project.

```csharp
public static TCamApiTechOperationTimeStatistics GetTimeStatistics(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

#### Returns

 [TCamApiTechOperationTimeStatistics](CAMAPI.TechOperation.TCamApiTechOperationTimeStatistics.md)

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_GetUserParameters_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> GetUserParameters\(ComWrapper<ICamIpcTechOperation\>\)

User-defined parameters of the operation (name/value/comment triples used
in header/tail templates).

```csharp
public static ComWrapper<ICamIpcUserParametersList> GetUserParameters(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcUserParametersList](CAMIPC.TechOperation.ICamIpcUserParametersList.md)\>

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_GetVolumeStatistics_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> GetVolumeStatistics\(ComWrapper<ICamIpcTechOperation\>\)

Volume statistics of the operation.

```csharp
public static TCamApiTechOperationVolumeStatistics GetVolumeStatistics(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

#### Returns

 [TCamApiTechOperationVolumeStatistics](CAMAPI.TechOperation.TCamApiTechOperationVolumeStatistics.md)

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> Id\(ComWrapper<ICamIpcTechOperation\>\)

Unique identifier of the operation

```csharp
public static string Id(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_InitMachineEvaluator_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Machine_ICamIpcMachineEvaluator__"></a> InitMachineEvaluator\(ComWrapper<ICamIpcTechOperation\>, ComWrapper<ICamIpcMachineEvaluator\>\)

Initialize machine evaluator to the state of this operation - its axes, flips, robot mode,
setup coordinate system and external axes. Call it before solving with CalcNextPos5D,
otherwise the solver runs with default flips and a disabled positioner.

```csharp
public static void InitMachineEvaluator(this ComWrapper<ICamIpcTechOperation> operationCom, ComWrapper<ICamIpcMachineEvaluator> evalCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

`evalCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_MachineConfiguration_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> MachineConfiguration\(ComWrapper<ICamIpcTechOperation\>\)

Machine configuration for the operation.

```csharp
public static ComWrapper<ICamIpcMachineConfiguration> MachineConfiguration(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineConfiguration](CAMIPC.MachineConfiguration.ICamIpcMachineConfiguration.md)\>

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_McdTree_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> McdTree\(ComWrapper<ICamIpcTechOperation\>\)

Primary MCD tree of the operation. Returns a wrapper around nil
(check IsNull) when the operation is not calculated or is a group.

```csharp
public static ComWrapper<ICamIpcMcdTree> McdTree(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMcdTree](CAMIPC.TechOperation.ICamIpcMcdTree.md)\>

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_ModelFormerFixtures_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> ModelFormerFixtures\(ComWrapper<ICamIpcTechOperation\>\)

Model former for fixtures of the operation

```csharp
public static ComWrapper<ICamIpcModelFormer> ModelFormerFixtures(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)\>

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_ModelFormerHoles_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> ModelFormerHoles\(ComWrapper<ICamIpcTechOperation\>\)

Object to manage the plunge points of the operation: pre-drilled holes the tool enters the material
through. Holes are added through [ICamIpcModelFormerWithHoles](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithHoles.md). Null when the operation does
not take plunge points; the holes of drilling operations are their job assignment

```csharp
public static ComWrapper<ICamIpcModelFormer> ModelFormerHoles(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)\>

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_ModelFormerJobAssignment_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> ModelFormerJobAssignment\(ComWrapper<ICamIpcTechOperation\>\)

Model former for job assignment of the operation

```csharp
public static ComWrapper<ICamIpcModelFormer> ModelFormerJobAssignment(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)\>

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_ModelFormerPart_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> ModelFormerPart\(ComWrapper<ICamIpcTechOperation\>\)

Model former for part of the operation

```csharp
public static ComWrapper<ICamIpcModelFormer> ModelFormerPart(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)\>

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_ModelFormerRestrictions_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> ModelFormerRestrictions\(ComWrapper<ICamIpcTechOperation\>\)

Model former for restrictions of the operation

```csharp
public static ComWrapper<ICamIpcModelFormer> ModelFormerRestrictions(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)\>

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_ModelFormerWorkpiece_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> ModelFormerWorkpiece\(ComWrapper<ICamIpcTechOperation\>\)

Model former for workpiece of the operation

```csharp
public static ComWrapper<ICamIpcModelFormer> ModelFormerWorkpiece(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)\>

### <a id="CAMIPC_DotnetHelper_TechOperationHelper_RecoveryMcdTree_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> RecoveryMcdTree\(ComWrapper<ICamIpcTechOperation\>\)

Recovery MCD tree of the operation (post-processed NC re-interpretation).
Returns a wrapper around nil when the recovery toolpath is not available.

```csharp
public static ComWrapper<ICamIpcMcdTree> RecoveryMcdTree(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMcdTree](CAMIPC.TechOperation.ICamIpcMcdTree.md)\>

