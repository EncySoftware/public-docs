# <a id="CAMAPI_DotnetHelper_TechOperationHelper"></a> Class TechOperationHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)

```csharp
public static class TechOperationHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[TechOperationHelper](CAMAPI.DotnetHelper.TechOperationHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_ApproachCalculated_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> ApproachCalculated\(ComWrapper<ICamApiTechOperation\>\)

The approach move of the operation is calculated

```csharp
public static bool ApproachCalculated(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_ApproachRule_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> ApproachRule\(ComWrapper<ICamApiTechOperation\>\)

Approach move before operation start

```csharp
public static string ApproachRule(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_Calculated_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> Calculated\(ComWrapper<ICamApiTechOperation\>\)

The operation toolpath is calculated

```csharp
public static bool Calculated(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_ChannelIndex_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> ChannelIndex\(ComWrapper<ICamApiTechOperation\>\)

Zero-based index of the simulator channel this operation is assigned to.

```csharp
public static int ChannelIndex(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_Enabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> Enabled\(ComWrapper<ICamApiTechOperation\>\)

The operation is blocked for calculation or not

```csharp
public static bool Enabled(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_ExportToolpath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__CAMAPI_MCDFormerTypes_ICamApiExportToolpathReceiver_"></a> ExportToolpath\(ComWrapper<ICamApiTechOperation\>, ICamApiExportToolpathReceiver\)

Export toolpath of the operation to any desired format

```csharp
public static void ExportToolpath(this ComWrapper<ICamApiTechOperation> operationCom, ICamApiExportToolpathReceiver toolpathReceiver)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

Operation COM object

`toolpathReceiver` [ICamApiExportToolpathReceiver](CAMAPI.MCDFormerTypes.ICamApiExportToolpathReceiver.md)

Receiver that handles the exported toolpath

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_FullName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> FullName\(ComWrapper<ICamApiTechOperation\>\)

Slash divided full name of technology operation including parent groups

```csharp
public static string FullName(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_GetBlocksStatistics_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> GetBlocksStatistics\(ComWrapper<ICamApiTechOperation\>\)

Get block count statistics of the operation toolpath (lines, arcs, multi-gotos, feed blocks).
Returns zero values if toolpath is not calculated.

```csharp
public static TCamApiTechOperationBlocksStatistics GetBlocksStatistics(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [TCamApiTechOperationBlocksStatistics](CAMAPI.TechOperation.TCamApiTechOperationBlocksStatistics.md)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_GetCoolantTubeInfo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__System_Int32_"></a> GetCoolantTubeInfo\(ComWrapper<ICamApiTechOperation\>, int\)

Get coolant tube information by zero-based index (0..GetCoolantCount-1).

```csharp
public static TCamApiCoolantTubeInfo GetCoolantTubeInfo(this ComWrapper<ICamApiTechOperation> operationCom, int tubeIndex)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

`tubeIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TCamApiCoolantTubeInfo](CAMAPI.TechOperation.TCamApiCoolantTubeInfo.md)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_GetCoolantTubeState_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__System_Int32_"></a> GetCoolantTubeState\(ComWrapper<ICamApiTechOperation\>, int\)

Get coolant tube state by index (switched on or off) for the operation.

```csharp
public static bool GetCoolantTubeState(this ComWrapper<ICamApiTechOperation> operationCom, int tubeIndex)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

`tubeIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_GetCoolantTubesCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> GetCoolantTubesCount\(ComWrapper<ICamApiTechOperation\>\)

Get the number of coolant tubes available on the current machine (up to 20).

```csharp
public static int GetCoolantTubesCount(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_GetFeedValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__CAMAPI_MCDFormerTypes_TFeedTypeFlag_"></a> GetFeedValue\(ComWrapper<ICamApiTechOperation\>, TFeedTypeFlag\)

Get feed information for the specified feed type.
Returns the feed value as stored in the operation (Measurement and Value fields reflect the XML property).
Returns zero Value if the feed type is not applicable.

```csharp
public static TCamApiFeedInfo GetFeedValue(this ComWrapper<ICamApiTechOperation> operationCom, TFeedTypeFlag feedType)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

`feedType` [TFeedTypeFlag](CAMAPI.MCDFormerTypes.TFeedTypeFlag.md)

#### Returns

 [TCamApiFeedInfo](CAMAPI.TechOperation.TCamApiFeedInfo.md)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_GetFirstChildOperation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__CAMAPI_TechOperation_TCamApiReorderingMode_"></a> GetFirstChildOperation\(ComWrapper<ICamApiTechOperation\>, TCamApiReorderingMode\)

Get first child operation in the operations tree

```csharp
public static ComWrapper<ICamApiTechOperation> GetFirstChildOperation(this ComWrapper<ICamApiTechOperation> operationCom, TCamApiReorderingMode reorderingMode)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

Operation COM object

`reorderingMode` [TCamApiReorderingMode](CAMAPI.TechOperation.TCamApiReorderingMode.md)

Mode of the technology operations tree

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_GetLengthStatistics_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> GetLengthStatistics\(ComWrapper<ICamApiTechOperation\>\)

Get length statistics of the operation toolpath (work, rapid, return, and other movement lengths).
Returns zero values if toolpath is not calculated.

```csharp
public static TCamApiTechOperationLengthStatistics GetLengthStatistics(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [TCamApiTechOperationLengthStatistics](CAMAPI.TechOperation.TCamApiTechOperationLengthStatistics.md)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_GetNextSiblingOperation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__CAMAPI_TechOperation_TCamApiReorderingMode_"></a> GetNextSiblingOperation\(ComWrapper<ICamApiTechOperation\>, TCamApiReorderingMode\)

Get next sibling operation in the operations tree

```csharp
public static ComWrapper<ICamApiTechOperation> GetNextSiblingOperation(this ComWrapper<ICamApiTechOperation> operationCom, TCamApiReorderingMode reorderingMode)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

Operation COM object

`reorderingMode` [TCamApiReorderingMode](CAMAPI.TechOperation.TCamApiReorderingMode.md)

Mode of the technology operations tree

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_GetParentOperation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__CAMAPI_TechOperation_TCamApiReorderingMode_"></a> GetParentOperation\(ComWrapper<ICamApiTechOperation\>, TCamApiReorderingMode\)

Get parent operation in the operations tree

```csharp
public static ComWrapper<ICamApiTechOperation> GetParentOperation(this ComWrapper<ICamApiTechOperation> operationCom, TCamApiReorderingMode reorderingMode)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

Operation COM object

`reorderingMode` [TCamApiReorderingMode](CAMAPI.TechOperation.TCamApiReorderingMode.md)

Mode of the technology operations tree

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_GetPropIterator_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__System_String_"></a> GetPropIterator\(ComWrapper<ICamApiTechOperation\>, string\)

Get iterator for all properties of the operation

```csharp
public static ComWrapper<IST_CustomPropIterator> GetPropIterator(this ComWrapper<ICamApiTechOperation> operationCom, string pageId)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

`pageId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_CustomPropIterator](STCustomPropTypes.IST_CustomPropIterator.md)\>

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_GetRedundantAxesOptimizer_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> GetRedundantAxesOptimizer\(ComWrapper<ICamApiTechOperation\>\)

Redundant axes optimizer of the operation, on the machine of the project. Throws when the
operation has no redundant axes data.

```csharp
public static ComWrapper<ICamApiRedundantAxesOptimizer> GetRedundantAxesOptimizer(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiRedundantAxesOptimizer](CAMAPI.TechOperation.ICamApiRedundantAxesOptimizer.md)\>

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_GetSpindleState_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> GetSpindleState\(ComWrapper<ICamApiTechOperation\>\)

Get spindle speed and rotation information for the operation.

```csharp
public static TCamApiSpindleState GetSpindleState(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [TCamApiSpindleState](CAMAPI.TechOperation.TCamApiSpindleState.md)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_GetStocks_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> GetStocks\(ComWrapper<ICamApiTechOperation\>\)

Get machining allowances (stocks) of the operation: profile, axial and radial.
Axial / Radial are zero if the operation type does not support per-axis stocks.
Returns zero values for group operations.

```csharp
public static TCamApiTechOperationStocks GetStocks(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [TCamApiTechOperationStocks](CAMAPI.TechOperation.TCamApiTechOperationStocks.md)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_GetTimeStatistics_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> GetTimeStatistics\(ComWrapper<ICamApiTechOperation\>\)

Get time statistics of the operation toolpath (rapid, idle, work, auxiliary time in seconds).
Returns zero values if toolpath is not calculated.

```csharp
public static TCamApiTechOperationTimeStatistics GetTimeStatistics(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [TCamApiTechOperationTimeStatistics](CAMAPI.TechOperation.TCamApiTechOperationTimeStatistics.md)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_GetUserParameters_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> GetUserParameters\(ComWrapper<ICamApiTechOperation\>\)

User-defined parameters of the operation (name/value/comment triples used
in header/tail templates). Returns a live, editable list. Throws when the
operation has no MCD template.

```csharp
public static ComWrapper<ICamApiUserParametersList> GetUserParameters(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserParametersList](CAMAPI.TechOperation.ICamApiUserParametersList.md)\>

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_GetVolumeStatistics_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> GetVolumeStatistics\(ComWrapper<ICamApiTechOperation\>\)

Get volume statistics of the operation: workpiece solid volume and machining-result solid volume.
Returns zero values if the corresponding ModelFormer has no solids.

```csharp
public static TCamApiTechOperationVolumeStatistics GetVolumeStatistics(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [TCamApiTechOperationVolumeStatistics](CAMAPI.TechOperation.TCamApiTechOperationVolumeStatistics.md)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_HasToolpath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> HasToolpath\(ComWrapper<ICamApiTechOperation\>\)

Returns true if the operation has its own calculated toolpath that can be exported.
Groups have no toolpath. Returns false if the operation is not calculated.

```csharp
public static bool HasToolpath(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> Id\(ComWrapper<ICamApiTechOperation\>\)

Get unique identifier of technology operation

```csharp
public static string Id(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_InitMachineEvaluator_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineEvaluator__"></a> InitMachineEvaluator\(ComWrapper<ICamApiTechOperation\>, ComWrapper<ICamApiMachineEvaluator\>\)

Initialize machine evaluator to the state of this operation

```csharp
public static void InitMachineEvaluator(this ComWrapper<ICamApiTechOperation> operationCom, ComWrapper<ICamApiMachineEvaluator> evaluatorCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

Operation COM object

`evaluatorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

Machine evaluator

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_IsCollisionError_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> IsCollisionError\(ComWrapper<ICamApiTechOperation\>\)

"Collision of machine nodes" — kinematic nodes of the machine (spindle
head, table, columns, etc.) intersect during motion.

```csharp
public static bool IsCollisionError(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_IsCompensationError_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> IsCompensationError\(ComWrapper<ICamApiTechOperation\>\)

"Radius compensation value is too much" — the tool is stopped with an
alarm because requested radius (G41/G42) compensation exceeds the limit.

```csharp
public static bool IsCompensationError(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_IsError_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> IsError\(ComWrapper<ICamApiTechOperation\>\)

Error in calculating toolpath or simulation

```csharp
public static bool IsError(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_IsGougeError_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> IsGougeError\(ComWrapper<ICamApiTechOperation\>\)

"Gouge of the part" — the cutter cuts into the part outside the
intended toolpath region (overcut).

```csharp
public static bool IsGougeError(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_IsGroup_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> IsGroup\(ComWrapper<ICamApiTechOperation\>\)

Returns true if the operation is any kind of groups and can have child operations

```csharp
public static bool IsGroup(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_IsHolderError_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> IsHolderError\(ComWrapper<ICamApiTechOperation\>\)

"Contact workpiece with holder" — the tool holder (collet/chuck body),
not the cutting edge, touches the workpiece.

```csharp
public static bool IsHolderError(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_IsInputPathRevertable_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__System_String_"></a> IsInputPathRevertable\(ComWrapper<ICamApiTechOperation\>, string\)

True when the input named by path differs from the captured calculated state

```csharp
public static bool IsInputPathRevertable(this ComWrapper<ICamApiTechOperation> operationCom, string path)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

Operation COM object

`path` [string](https://learn.microsoft.com/dotnet/api/system.string)

Dotted path of the input relative to the operation properties root

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_IsMachiningResultCalculated_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> IsMachiningResultCalculated\(ComWrapper<ICamApiTechOperation\>\)

The machining result is calculated for this operation

```csharp
public static bool IsMachiningResultCalculated(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_IsPlungeError_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> IsPlungeError\(ComWrapper<ICamApiTechOperation\>\)

"The ramp angle too high" — the tool plunges into the material at an
angle steeper than what the cutting strategy allows.

```csharp
public static bool IsPlungeError(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_IsRapidError_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> IsRapidError\(ComWrapper<ICamApiTechOperation\>\)

"Contact with workpiece on rapid feed" — the tool engages the workpiece
while moving at rapid feed rate instead of working feed (unsafe motion).

```csharp
public static bool IsRapidError(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_IsToolOverloadError_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> IsToolOverloadError\(ComWrapper<ICamApiTechOperation\>\)

"Tool overload" — engagement load (cutting force/torque) on the tool
exceeds the configured limit; risks tool breakage.

```csharp
public static bool IsToolOverloadError(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_IsTravelError_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> IsTravelError\(ComWrapper<ICamApiTechOperation\>\)

"Axis travel over the limits" — a machine axis is commanded to move
beyond its physical software limit (out of the work envelope).

```csharp
public static bool IsTravelError(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_IsTurnDirectionError_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> IsTurnDirectionError\(ComWrapper<ICamApiTechOperation\>\)

"Inappropriate tool and spindle rotation direction" — the orientation
of the cutter does not match the configured spindle rotation direction.

```csharp
public static bool IsTurnDirectionError(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_LCS_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> LCS\(ComWrapper<ICamApiTechOperation\>\)

Local coordinate system for current operation

```csharp
public static TST3DMatrix LCS(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_LoadFromXmlProp_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> LoadFromXmlProp\(ComWrapper<ICamApiTechOperation\>, ComWrapper<IST\_XMLPropPointer\>\)

Update properties from XML (it can be its own XMLProp or XMLProp of another operation)

```csharp
public static void LoadFromXmlProp(this ComWrapper<ICamApiTechOperation> operationCom, ComWrapper<IST_XMLPropPointer> xmlProp)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

`xmlProp` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_Machine_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> Machine\(ComWrapper<ICamApiTechOperation\>\)

Get machine instance

```csharp
public static ComWrapper<ICamApiMachine> Machine(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachine](CAMAPI.Machine.ICamApiMachine.md)\>

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_MachineConfiguration_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> MachineConfiguration\(ComWrapper<ICamApiTechOperation\>\)

Machine configuration for the operation

```csharp
public static ComWrapper<ICamApiMachineConfiguration> MachineConfiguration(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineConfiguration](CAMAPI.MachineConfiguration.ICamApiMachineConfiguration.md)\>

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_McdTree_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> McdTree\(ComWrapper<ICamApiTechOperation\>\)

Primary MCD tree of the operation. Returns a wrapper around nil
(check IsNull) when the operation is not calculated or is a group.

```csharp
public static ComWrapper<ICamApiMcdTree> McdTree(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMcdTree](CAMAPI.TechOperation.ICamApiMcdTree.md)\>

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_ModelFormerFixtures_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> ModelFormerFixtures\(ComWrapper<ICamApiTechOperation\>\)

Object to manage model formers of fixture

```csharp
public static ComWrapper<ICamApiModelFormer> ModelFormerFixtures(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_ModelFormerHoles_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> ModelFormerHoles\(ComWrapper<ICamApiTechOperation\>\)

Object to manage the plunge points of the operation: pre-drilled holes the tool enters the material
through. Holes are added through [ICamApiModelFormerWithHoles](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithHoles.md). Null when the operation does
not take plunge points; the holes of drilling operations are their job assignment

```csharp
public static ComWrapper<ICamApiModelFormer> ModelFormerHoles(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_ModelFormerJobAssignment_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> ModelFormerJobAssignment\(ComWrapper<ICamApiTechOperation\>\)

Object to manage model formers of job assignment

```csharp
public static ComWrapper<ICamApiModelFormer> ModelFormerJobAssignment(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_ModelFormerPart_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> ModelFormerPart\(ComWrapper<ICamApiTechOperation\>\)

Object to manage model formers of part

```csharp
public static ComWrapper<ICamApiModelFormer> ModelFormerPart(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_ModelFormerRestrictions_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> ModelFormerRestrictions\(ComWrapper<ICamApiTechOperation\>\)

Object to manage model formers of restrictions

```csharp
public static ComWrapper<ICamApiModelFormer> ModelFormerRestrictions(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_ModelFormerWorkpiece_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> ModelFormerWorkpiece\(ComWrapper<ICamApiTechOperation\>\)

Object to manage model formers of workpiece

```csharp
public static ComWrapper<ICamApiModelFormer> ModelFormerWorkpiece(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> Name\(ComWrapper<ICamApiTechOperation\>\)

Get name of technology operation

```csharp
public static string Name(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_NeedDeleteChips_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> NeedDeleteChips\(ComWrapper<ICamApiTechOperation\>\)

Whether chips need to be deleted before this operation

```csharp
public static bool NeedDeleteChips(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_Notes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> Notes\(ComWrapper<ICamApiTechOperation\>\)

User notes of the technology operation (free-form multi-line text)

```csharp
public static string Notes(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_OperationTag_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> OperationTag\(ComWrapper<ICamApiTechOperation\>\)

Invisible textual tag of operation. Empty by default. Can be used by external code for custom purposes.

```csharp
public static string OperationTag(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_OperationType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> OperationType\(ComWrapper<ICamApiTechOperation\>\)

Type identifier of the technology operation

```csharp
public static string OperationType(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_PartIndex_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> PartIndex\(ComWrapper<ICamApiTechOperation\>\)

Index of the Part inside Technologist to which this operation relates

```csharp
public static int PartIndex(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_RecoveryMcdTree_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> RecoveryMcdTree\(ComWrapper<ICamApiTechOperation\>\)

Recovery MCD tree of the operation (post-processed NC re-interpretation).
Returns a wrapper around nil when the recovery toolpath is not available.

```csharp
public static ComWrapper<ICamApiMcdTree> RecoveryMcdTree(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMcdTree](CAMAPI.TechOperation.ICamApiMcdTree.md)\>

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_ResetToolpathLocked_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> ResetToolpathLocked\(ComWrapper<ICamApiTechOperation\>\)

Whether the operation toolpath is frozen against reset/recalculation.
Reports the application-wide value; the lock is no longer per operation.

```csharp
[Obsolete("The toolpath reset lock is application-wide. Use ICamApiTechnologist.ResetToolpathLocked; this reports the same value for any operation, including the root one.")]
public static bool ResetToolpathLocked(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_ReturnCalculated_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> ReturnCalculated\(ComWrapper<ICamApiTechOperation\>\)

The return move of the operation is calculated

```csharp
public static bool ReturnCalculated(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_ReturnRule_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> ReturnRule\(ComWrapper<ICamApiTechOperation\>\)

Return move after operation end

```csharp
public static string ReturnRule(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_RevertInputPathToCalculatedInputs_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__System_String_"></a> RevertInputPathToCalculatedInputs\(ComWrapper<ICamApiTechOperation\>, string\)

Restore a single input to the state captured at the last successful toolpath calculation,
leaving the other edited inputs alone

```csharp
public static void RevertInputPathToCalculatedInputs(this ComWrapper<ICamApiTechOperation> operationCom, string path)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

Operation COM object

`path` [string](https://learn.microsoft.com/dotnet/api/system.string)

Dotted path of the input relative to the operation properties root, e.g. "Feeds.Working"

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_RevertToCalculatedInputs_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> RevertToCalculatedInputs\(ComWrapper<ICamApiTechOperation\>\)

Restore the operation inputs to the state captured at the last successful toolpath calculation,
keeping the already-computed toolpath valid without a recalculation

```csharp
public static void RevertToCalculatedInputs(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

Operation COM object

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_RevertToCalculatedInputsAvailable_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> RevertToCalculatedInputsAvailable\(ComWrapper<ICamApiTechOperation\>\)

True when RevertToCalculatedInputs would change something: a calculated-input snapshot exists
and the current inputs differ from it

```csharp
public static bool RevertToCalculatedInputsAvailable(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

Operation COM object

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_SaveToXmlProp_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> SaveToXmlProp\(ComWrapper<ICamApiTechOperation\>\)

Save operation properties to XML structure

```csharp
public static ComWrapper<IST_XMLPropPointer> SaveToXmlProp(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_SetApproachRule_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__System_String_"></a> SetApproachRule\(ComWrapper<ICamApiTechOperation\>, string\)

Set approach move before operation start

```csharp
public static void SetApproachRule(this ComWrapper<ICamApiTechOperation> operationCom, string value)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

Operation

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

CLData line with approach move. Available formats:
1. [AUTO] -&gt; avoid collisions
2. [FromPrev] -&gt; approach from previous position
3. [FromRoot] -&gt; approach from root position
4. [SHORT] -&gt; short approach
5. [Default] -&gt; default approach
6. G53 A1(2) A2(3) A3(4) A4(5) A5(6) A6(7) E1(1) -&gt; custom approach by absolute axis positions in machine coordinate system

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_SetCoolantTubeState_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__System_Int32_System_Boolean_"></a> SetCoolantTubeState\(ComWrapper<ICamApiTechOperation\>, int, bool\)

Assign the coolant tube state by index (switched on or off) for the operation.

```csharp
public static void SetCoolantTubeState(this ComWrapper<ICamApiTechOperation> operationCom, int tubeIndex, bool state)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

`tubeIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`state` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_SetFeedOutputMeasurement_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__CAMAPI_MCDFormerTypes_TFeedTypeFlag_CAMAPI_TechOperation_TCamApiFeedMeasurement_"></a> SetFeedOutputMeasurement\(ComWrapper<ICamApiTechOperation\>, TFeedTypeFlag, TCamApiFeedMeasurement\)

Set the measurement for the exact FeedType which will be used to output to CLData.
It does not recalculate feed value from one measurement to another.

```csharp
public static void SetFeedOutputMeasurement(this ComWrapper<ICamApiTechOperation> operationCom, TFeedTypeFlag feedType, TCamApiFeedMeasurement outputMeasurement)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

`feedType` [TFeedTypeFlag](CAMAPI.MCDFormerTypes.TFeedTypeFlag.md)

`outputMeasurement` [TCamApiFeedMeasurement](CAMAPI.TechOperation.TCamApiFeedMeasurement.md)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_SetFeedValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__CAMAPI_MCDFormerTypes_TFeedTypeFlag_CAMAPI_TechOperation_TCamApiFeedMeasurement_System_Double_"></a> SetFeedValue\(ComWrapper<ICamApiTechOperation\>, TFeedTypeFlag, TCamApiFeedMeasurement, double\)

Set feed value for the specified feed type and measurement unit.
It can recalculate the value from the specified InputMeasurement to the OutputMeasurement if they are different.

```csharp
public static void SetFeedValue(this ComWrapper<ICamApiTechOperation> operationCom, TFeedTypeFlag feedType, TCamApiFeedMeasurement inputMeasurement, double value)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

`feedType` [TFeedTypeFlag](CAMAPI.MCDFormerTypes.TFeedTypeFlag.md)

`inputMeasurement` [TCamApiFeedMeasurement](CAMAPI.TechOperation.TCamApiFeedMeasurement.md)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_SetName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__System_String_"></a> SetName\(ComWrapper<ICamApiTechOperation\>, string\)

Set name of technology operation

```csharp
public static void SetName(this ComWrapper<ICamApiTechOperation> operationCom, string value)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_SetNotes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__System_String_"></a> SetNotes\(ComWrapper<ICamApiTechOperation\>, string\)

Set user notes of the technology operation (free-form multi-line text)

```csharp
public static void SetNotes(this ComWrapper<ICamApiTechOperation> operationCom, string value)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_SetOperationTag_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__System_String_"></a> SetOperationTag\(ComWrapper<ICamApiTechOperation\>, string\)

Set invisible textual tag of operation

```csharp
public static void SetOperationTag(this ComWrapper<ICamApiTechOperation> operationCom, string value)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_SetResetToolpathLocked_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__System_Boolean_"></a> SetResetToolpathLocked\(ComWrapper<ICamApiTechOperation\>, bool\)

Freeze or unfreeze the operation toolpath against reset/recalculation.
Does nothing - the lock is no longer per operation.

```csharp
[Obsolete("No-op. The toolpath reset lock is application-wide - set ICamApiTechnologist.ResetToolpathLocked instead.")]
public static void SetResetToolpathLocked(this ComWrapper<ICamApiTechOperation> operationCom, bool value)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_SetReturnRule_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__System_String_"></a> SetReturnRule\(ComWrapper<ICamApiTechOperation\>, string\)

Set return move after operation end

```csharp
public static void SetReturnRule(this ComWrapper<ICamApiTechOperation> operationCom, string value)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

Operation

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

CLData line with retract move. Available formats:
1. [AUTO] -&gt; avoid collisions
2. [FromPrev] -&gt; retract to root position
3. [FromRoot] -&gt; retract to safe position
4. [SHORT] -&gt; short retract
5. [Default] -&gt; default retract
6. G53 A1(2) A2(3) A3(4) A4(5) A5(6) A6(7) E1(1) -&gt; custom retract by absolute axis positions in machine coordinate system

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_SetSpindleGearBoxRange_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__System_Int32_"></a> SetSpindleGearBoxRange\(ComWrapper<ICamApiTechOperation\>, int\)

Set spindle gear box range number

```csharp
public static void SetSpindleGearBoxRange(this ComWrapper<ICamApiTechOperation> operationCom, int range)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

`range` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_SetSpindleMaxRPMValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__System_Double_"></a> SetSpindleMaxRPMValue\(ComWrapper<ICamApiTechOperation\>, double\)

Set maximal rotations per minute value for the CSS mode

```csharp
public static void SetSpindleMaxRPMValue(this ComWrapper<ICamApiTechOperation> operationCom, double maxRpmValue)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

`maxRpmValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_SetSpindleRotationByDefault_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> SetSpindleRotationByDefault\(ComWrapper<ICamApiTechOperation\>\)

Reset spindle rotation to default value

```csharp
public static void SetSpindleRotationByDefault(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_SetSpindleRotationDirection_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__CAMAPI_TechOperation_TCamApiSpindleRotationDirection_"></a> SetSpindleRotationDirection\(ComWrapper<ICamApiTechOperation\>, TCamApiSpindleRotationDirection\)

Set spindle rotation direction (forward or reverse)

```csharp
public static void SetSpindleRotationDirection(this ComWrapper<ICamApiTechOperation> operationCom, TCamApiSpindleRotationDirection direction)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

`direction` [TCamApiSpindleRotationDirection](CAMAPI.TechOperation.TCamApiSpindleRotationDirection.md)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_SetSpindleRotationsToCSS_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__System_Double_"></a> SetSpindleRotationsToCSS\(ComWrapper<ICamApiTechOperation\>, double\)

Set spindle rotation mode to constant surface speed (G96)

```csharp
public static void SetSpindleRotationsToCSS(this ComWrapper<ICamApiTechOperation> operationCom, double surfaceSpeedValue)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

`surfaceSpeedValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_SetSpindleRotationsToOff_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> SetSpindleRotationsToOff\(ComWrapper<ICamApiTechOperation\>\)

Set spindle rotation mode to off

```csharp
public static void SetSpindleRotationsToOff(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_SetSpindleRotationsToRPM_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__System_Double_"></a> SetSpindleRotationsToRPM\(ComWrapper<ICamApiTechOperation\>, double\)

Set spindle rotation mode to RPM (G97)

```csharp
public static void SetSpindleRotationsToRPM(this ComWrapper<ICamApiTechOperation> operationCom, double rpmValue)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

`rpmValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_SetupStageIndex_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> SetupStageIndex\(ComWrapper<ICamApiTechOperation\>\)

Index of the Setup stage inside Technologist to which this operation relates

```csharp
public static int SetupStageIndex(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_Simulated_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> Simulated\(ComWrapper<ICamApiTechOperation\>\)

The operation is simulated

```csharp
public static bool Simulated(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_Technologist_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> Technologist\(ComWrapper<ICamApiTechOperation\>\)

Owning Technologist of the operation. You can try to cast it to (ICamApiTechnologist)

```csharp
public static ComWrapper<ICamApiTechOperationOwner> Technologist(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperationOwner](CAMAPI.TechOperation.ICamApiTechOperationOwner.md)\>

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_ToolEntity_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> ToolEntity\(ComWrapper<ICamApiTechOperation\>\)

Machining tool of the operation. You can cast different interfaces to it depend on exact tool type

```csharp
public static ComWrapper<ICamApiMachiningTool> ToolEntity(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningTool](CAMAPI.Tools.ICamApiMachiningTool.md)\>

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_Units_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> Units\(ComWrapper<ICamApiTechOperation\>\)

Measurements of the operation

```csharp
public static TSTSystemUnits Units(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [TSTSystemUnits](STTypes.TSTSystemUnits.md)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_UpsertUserParameterValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__System_String_System_String_"></a> UpsertUserParameterValue\(ComWrapper<ICamApiTechOperation\>, string, string\)

Upsert a header/tail-template user parameter's value by its (computed) name. An existing
parameter's value is updated in place, preserving its comment; a missing one is created.
Used by replayed macros whose setOperationParam step targets a ParametersList(name) leaf:
addressing by name (not the raw XMLProp path) makes the step (re)create the parameter and
avoids the silent miss a plain XMLProp SetStr produces when the node is absent.

```csharp
public static void UpsertUserParameterValue(this ComWrapper<ICamApiTechOperation> operationCom, string name, string value)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_UsesCSType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__CAMAPI_TechOperation_TCamApiOperationCSType_"></a> UsesCSType\(ComWrapper<ICamApiTechOperation\>, TCamApiOperationCSType\)

The operation works in a coordinate system of this kind. An operation works in one kind; a group works in the
kinds of its operations, so an empty group works in none

```csharp
public static bool UsesCSType(this ComWrapper<ICamApiTechOperation> operationCom, TCamApiOperationCSType csType)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

`csType` [TCamApiOperationCSType](CAMAPI.TechOperation.TCamApiOperationCSType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_WorkpieceCoordinateSystem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> WorkpieceCoordinateSystem\(ComWrapper<ICamApiTechOperation\>\)

Workpiece coordinate system of the operation

```csharp
public static ComWrapper<ICamApiWorkpieceCoordinateSystem> WorkpieceCoordinateSystem(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWorkpieceCoordinateSystem](CAMAPI.Workpiece.ICamApiWorkpieceCoordinateSystem.md)\>

### <a id="CAMAPI_DotnetHelper_TechOperationHelper_XMLProp_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> XMLProp\(ComWrapper<ICamApiTechOperation\>\)

Value in XML-file, describing operation. Call LoadFromXmlProp to apply changes to the operation

```csharp
public static ComWrapper<IST_XMLPropPointer> XMLProp(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

