# <a id="CAMAPI_DotnetHelper_TechnologistHelper"></a> Class TechnologistHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)

```csharp
public static class TechnologistHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[TechnologistHelper](CAMAPI.DotnetHelper.TechnologistHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_CalculateAllOperationsToolpath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__System_Boolean_"></a> CalculateAllOperationsToolpath\(ComWrapper<ICamApiTechnologist\>, bool\)

Calculate toolpath of all operations of the project

```csharp
public static void CalculateAllOperationsToolpath(this ComWrapper<ICamApiTechnologist> technologistCom, bool calcLinksBetweenOperations)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

`calcLinksBetweenOperations` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_CalculateToolpath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__System_Boolean_"></a> CalculateToolpath\(ComWrapper<ICamApiTechnologist\>, bool\)

Calculate toolpath of the current operation

```csharp
public static void CalculateToolpath(this ComWrapper<ICamApiTechnologist> technologistCom, bool calcLinksBetweenOperations)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

`calcLinksBetweenOperations` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_CopyOperation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__System_String_System_String_"></a> CopyOperation\(ComWrapper<ICamApiTechnologist\>, string, string\)

Copy the operation (with its sub-tree) inside the current technologist, inserting the copy
right after the specified operation. It is the same copy-paste the user does in the operations tree.
Pass an empty afterOperationId to insert the copy right after the source operation,
or the identifier of the root operation to make the copy the first one

```csharp
public static ComWrapper<ICamApiTechOperation> CopyOperation(this ComWrapper<ICamApiTechnologist> technologistCom, string sourceOperationId, string afterOperationId = "")
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

`sourceOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`afterOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_CreateOperation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__System_String_System_String_System_String_"></a> CreateOperation\(ComWrapper<ICamApiTechnologist\>, string, string, string\)

Create a new operation of the specified type in the current technologist

```csharp
public static ComWrapper<ICamApiTechOperation> CreateOperation(this ComWrapper<ICamApiTechnologist> technologistCom, string operationTypeId = "", string afterOperationId = "", string prototypeOperationId = "")
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

`operationTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`afterOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`prototypeOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_CreateOperationFromUserTemplate_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__System_String_System_String_"></a> CreateOperationFromUserTemplate\(ComWrapper<ICamApiTechnologist\>, string, string\)

Create a new operation from a user template

```csharp
public static ComWrapper<ICamApiTechOperation> CreateOperationFromUserTemplate(this ComWrapper<ICamApiTechnologist> technologistCom, string userOperationId, string afterOperationId)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

`userOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`afterOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_CreatePart_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__System_Int32_"></a> CreatePart\(ComWrapper<ICamApiTechnologist\>, int\)

Create a new part item in the current technologist

```csharp
public static ComWrapper<ICamApiPart> CreatePart(this ComWrapper<ICamApiTechnologist> technologistCom, int externalId)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

`externalId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPart](CAMAPI.PartStage.ICamApiPart.md)\>

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_CreateSetupStage_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__"></a> CreateSetupStage\(ComWrapper<ICamApiTechnologist\>\)

Create new setup stage in the current technologist

```csharp
public static ComWrapper<ICamApiSetupStage> CreateSetupStage(this ComWrapper<ICamApiTechnologist> technologistCom)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSetupStage](CAMAPI.PartStage.ICamApiSetupStage.md)\>

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_CurrentOperation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__"></a> CurrentOperation\(ComWrapper<ICamApiTechnologist\>\)

Current operation of the technologist

```csharp
public static ComWrapper<ICamApiTechOperation> CurrentOperation(this ComWrapper<ICamApiTechnologist> technologistCom)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_DeleteOperation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__System_String_"></a> DeleteOperation\(ComWrapper<ICamApiTechnologist\>, string\)

Delete operation from the current technologist

```csharp
public static void DeleteOperation(this ComWrapper<ICamApiTechnologist> technologistCom, string operationId)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

`operationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_DeletePart_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__System_Int32_"></a> DeletePart\(ComWrapper<ICamApiTechnologist\>, int\)

Delete part from all setup stages

```csharp
public static void DeletePart(this ComWrapper<ICamApiTechnologist> technologistCom, int partIndex)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

`partIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_DeletePartStage_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__System_Int32_System_Int32_System_Boolean_"></a> DeletePartStage\(ComWrapper<ICamApiTechnologist\>, int, int, bool\)

Delete part from the specified setup stage

```csharp
public static void DeletePartStage(this ComWrapper<ICamApiTechnologist> technologistCom, int partIndex, int setupStageIndex, bool includingNextStages)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

`partIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`setupStageIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`includingNextStages` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_DeleteSetupStage_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__System_Int32_"></a> DeleteSetupStage\(ComWrapper<ICamApiTechnologist\>, int\)

Delete setup stage from the current technologist. Can be deleted if there are no parts inside

```csharp
public static void DeleteSetupStage(this ComWrapper<ICamApiTechnologist> technologistCom, int setupStageIndex)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

`setupStageIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_EnumerateOperationTypes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__"></a> EnumerateOperationTypes\(ComWrapper<ICamApiTechnologist\>\)

Lists all tech operation types in a technologist

```csharp
public static IEnumerable<ComWrapper<ICamApiTechOperationType>> EnumerateOperationTypes(this ComWrapper<ICamApiTechnologist> technologistCom)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperationType](CAMAPI.Technologist.ICamApiTechOperationType.md)\>\>

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_EnumerateOperations_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__CAMAPI_TechOperation_TCamApiReorderingMode_"></a> EnumerateOperations\(ComWrapper<ICamApiTechnologist\>, TCamApiReorderingMode\)

Lists all tech operations in a technologist

```csharp
public static IEnumerable<ComWrapper<ICamApiTechOperation>> EnumerateOperations(this ComWrapper<ICamApiTechnologist> technologistCom, TCamApiReorderingMode reorderingMode)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

`reorderingMode` [TCamApiReorderingMode](CAMAPI.TechOperation.TCamApiReorderingMode.md)

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>\>

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_ExportOperation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__System_String_System_String_"></a> ExportOperation\(ComWrapper<ICamApiTechnologist\>, string, string\)

Save the operation (with its sub-tree) to an .eop file, so it can later be imported with ImportOperation

```csharp
public static void ExportOperation(this ComWrapper<ICamApiTechnologist> technologistCom, string operationId, string filePath)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

`operationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`filePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_GetActiveReorderingModeOfSimulation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__"></a> GetActiveReorderingModeOfSimulation\(ComWrapper<ICamApiTechnologist\>\)

Get active reordering mode when simulating technology

```csharp
public static TCamApiReorderingMode GetActiveReorderingModeOfSimulation(this ComWrapper<ICamApiTechnologist> technologistCom)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

#### Returns

 [TCamApiReorderingMode](CAMAPI.TechOperation.TCamApiReorderingMode.md)

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_GetActiveReorderingModeOfTechnology_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__"></a> GetActiveReorderingModeOfTechnology\(ComWrapper<ICamApiTechnologist\>\)

Get active reordering mode when designing technology

```csharp
public static TCamApiReorderingMode GetActiveReorderingModeOfTechnology(this ComWrapper<ICamApiTechnologist> technologistCom)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

#### Returns

 [TCamApiReorderingMode](CAMAPI.TechOperation.TCamApiReorderingMode.md)

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_GetAvailableOperationTypeIds_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__"></a> GetAvailableOperationTypeIds\(ComWrapper<ICamApiTechnologist\>\)

Get list of IDs for operation types available to be created in the current technologist

```csharp
public static ComWrapper<IListString> GetAvailableOperationTypeIds(this ComWrapper<ICamApiTechnologist> technologistCom)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListString](CAMAPI.Generic.List.IListString.md)\>

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_GetChannelOperations_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__System_Int32_"></a> GetChannelOperations\(ComWrapper<ICamApiTechnologist\>, int\)

Enumerate operations assigned to a specific simulator channel (matched by
[ChannelIndex](CAMAPI.TechOperation.ICamApiTechOperation.md#CAMAPI_TechOperation_ICamApiTechOperation_ChannelIndex)). Yielded items follow the
same auto-dispose discipline as [AsEnumerable(ComWrapper\<ICamApiTechOperationIterator\>)](CAMAPI.DotnetHelper.TechOperationIteratorHelper.md#CAMAPI_DotnetHelper_TechOperationIteratorHelper_AsEnumerable_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperationIterator__).

```csharp
public static IEnumerable<ComWrapper<ICamApiTechOperation>> GetChannelOperations(this ComWrapper<ICamApiTechnologist> technologistCom, int channelIndex)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

`channelIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>\>

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_GetOperationById_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__System_String_"></a> GetOperationById\(ComWrapper<ICamApiTechnologist\>, string\)

Find operation by its unique identifier (GUID)

```csharp
public static ComWrapper<ICamApiTechOperation> GetOperationById(this ComWrapper<ICamApiTechnologist> technologistCom, string operationId)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

`operationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_GetOperationByOrder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__System_Int32_"></a> GetOperationByOrder\(ComWrapper<ICamApiTechnologist\>, int\)

Operation at the given flat position in the designed-order operation tree (root = 0). Replayed
macros bind a pre-existing operation by the ordinal captured at record time, because a recorded
GUID does not survive into a fresh project. Falls back to the current operation when the ordinal
is out of range.

```csharp
public static ComWrapper<ICamApiTechOperation> GetOperationByOrder(this ComWrapper<ICamApiTechnologist> technologistCom, int order)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

`order` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_GetOperations_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__CAMAPI_TechOperation_TCamApiReorderingMode_"></a> GetOperations\(ComWrapper<ICamApiTechnologist\>, TCamApiReorderingMode\)

Get iterator for operations tree

```csharp
public static ComWrapper<ICamApiTechOperationIterator> GetOperations(this ComWrapper<ICamApiTechnologist> technologistCom, TCamApiReorderingMode reorderingMode)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

`reorderingMode` [TCamApiReorderingMode](CAMAPI.TechOperation.TCamApiReorderingMode.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperationIterator](CAMAPI.TechOperation.ICamApiTechOperationIterator.md)\>

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_GetPartStageOperation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__System_Int32_System_Int32_"></a> GetPartStageOperation\(ComWrapper<ICamApiTechnologist\>, int, int\)

Get the operation tree node ([ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)) for a part/stage combination by their indexes.
The underlying COM object implements both ICamApiPartStage and [ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md), so QI is used.
Returns a null wrapper if the combination does not exist.

```csharp
public static ComWrapper<ICamApiTechOperation> GetPartStageOperation(this ComWrapper<ICamApiTechnologist> technologistCom, int partIndex, int setupStageIndex)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

[Technologist](CAMAPI.Technologist.md)

`partIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Part index (from ICamApiPart.PartIndex)

`setupStageIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Setup stage index (from ICamApiSetupStage.SetupStageIndex)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_ImportOperation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__System_String_System_String_"></a> ImportOperation\(ComWrapper<ICamApiTechnologist\>, string, string\)

Import operations from an .eop file, inserting them right after the specified operation.
Pass an empty afterOperationId to append them to the end of the technology tree.
Returns the identifiers of the inserted operations

```csharp
public static ComWrapper<IListString> ImportOperation(this ComWrapper<ICamApiTechnologist> technologistCom, string filePath, string afterOperationId = "")
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

`filePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`afterOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListString](CAMAPI.Generic.List.IListString.md)\>

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_MoveOperation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__System_String_System_String_"></a> MoveOperation\(ComWrapper<ICamApiTechnologist\>, string, string\)

Move the operation in the technology tree to the position right after the specified one.
Pass the identifier of the root operation to make the operation the first one.
To place the operation into a group, pass the identifier of the last operation inside that group

```csharp
public static void MoveOperation(this ComWrapper<ICamApiTechnologist> technologistCom, string operationId, string afterOperationId)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

`operationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`afterOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_OperationCatalogList_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__"></a> OperationCatalogList\(ComWrapper<ICamApiTechnologist\>\)

Operation catalogs of the "New operation" window

```csharp
public static ComWrapper<ICamApiOperationCatalogList> OperationCatalogList(this ComWrapper<ICamApiTechnologist> technologistCom)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiOperationCatalogList](CAMAPI.Technologist.ICamApiOperationCatalogList.md)\>

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_OperationTypes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__"></a> OperationTypes\(ComWrapper<ICamApiTechnologist\>\)

Get iterator for operation types available in the current technologist

```csharp
public static ComWrapper<ICamApiTechOperationTypeIterator> OperationTypes(this ComWrapper<ICamApiTechnologist> technologistCom)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperationTypeIterator](CAMAPI.Technologist.ICamApiTechOperationTypeIterator.md)\>

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_PartAndStageList_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__"></a> PartAndStageList\(ComWrapper<ICamApiTechnologist\>\)

Get parts and setup stages in the current technologist

```csharp
public static ComWrapper<ICamApiPartAndStageList> PartAndStageList(this ComWrapper<ICamApiTechnologist> technologistCom)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPartAndStageList](CAMAPI.PartStage.ICamApiPartAndStageList.md)\>

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_RegisterToolpathCalculatedHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__System_String_System_Action_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation___"></a> RegisterToolpathCalculatedHandler\(ComWrapper<ICamApiTechnologist\>, string, Action<ComWrapper<ICamApiTechOperation\>\>\)

Subscribe to the toolpath calculation of any operation of the technology. The callback runs synchronously
on the thread that calculated the toolpath. The wrapper handed to it is disposed right after it returns

```csharp
public static object RegisterToolpathCalculatedHandler(this ComWrapper<ICamApiTechnologist> technologistCom, string handlerIdent, Action<ComWrapper<ICamApiTechOperation>> onCalculated)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

[Technologist](CAMAPI.Technologist.md)

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

Identifier to unsubscribe with

`onCalculated` [Action](https://learn.microsoft.com/dotnet/api/system.action\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>\>

Callback receiving the operation whose toolpath is calculated

#### Returns

 [object](https://learn.microsoft.com/dotnet/api/system.object)

Handler object - keep the reference alive while subscribed

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_ResetAllOperationsToolpath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__"></a> ResetAllOperationsToolpath\(ComWrapper<ICamApiTechnologist\>\)

Reset toolpath of all operations

```csharp
public static void ResetAllOperationsToolpath(this ComWrapper<ICamApiTechnologist> technologistCom)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_ResetToolpath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__"></a> ResetToolpath\(ComWrapper<ICamApiTechnologist\>\)

Reset toolpath of the current operation

```csharp
public static void ResetToolpath(this ComWrapper<ICamApiTechnologist> technologistCom)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_ResetToolpathLocked_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__"></a> ResetToolpathLocked\(ComWrapper<ICamApiTechnologist\>\)

Toolpath reset lock. While set, an operation's toolpath body and its Calculated flag
survive a reset; links and simulation are still dropped and the body is recomputed on
the next Calc. A structural machine change and an explicit reset command override it.
Application-wide, not per operation, and persisted between sessions.

```csharp
public static bool ResetToolpathLocked(this ComWrapper<ICamApiTechnologist> technologistCom)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_RootOperation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__"></a> RootOperation\(ComWrapper<ICamApiTechnologist\>\)

Root operation of the technologist

```csharp
public static ComWrapper<ICamApiTechOperation> RootOperation(this ComWrapper<ICamApiTechnologist> technologistCom)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_SetCurrentOperation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> SetCurrentOperation\(ComWrapper<ICamApiTechnologist\>, ComWrapper<ICamApiTechOperation\>\)

Current operation of the technologist

```csharp
public static void SetCurrentOperation(this ComWrapper<ICamApiTechnologist> technologistCom, ComWrapper<ICamApiTechOperation> value)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

`value` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_SetResetToolpathLocked_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__System_Boolean_"></a> SetResetToolpathLocked\(ComWrapper<ICamApiTechnologist\>, bool\)

Sets the application-wide toolpath reset lock. Supersedes the obsolete
per-operation ICamApiTechOperation.ResetToolpathLocked.

```csharp
public static void SetResetToolpathLocked(this ComWrapper<ICamApiTechnologist> technologistCom, bool value)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_SwitchOperationEnability_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__"></a> SwitchOperationEnability\(ComWrapper<ICamApiTechnologist\>\)

Switch Enabled property of the current operation to the opposite state

```csharp
public static void SwitchOperationEnability(this ComWrapper<ICamApiTechnologist> technologistCom)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

### <a id="CAMAPI_DotnetHelper_TechnologistHelper_UnregisterHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechnologist__System_String_"></a> UnregisterHandler\(ComWrapper<ICamApiTechnologist\>, string\)

Unsubscribe a previously registered handler of technologist events

```csharp
public static void UnregisterHandler(this ComWrapper<ICamApiTechnologist> technologistCom, string handlerIdent)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

[Technologist](CAMAPI.Technologist.md)

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

Identifier used on subscribing

