# <a id="CAMIPC_DotnetHelper_TechnologistHelper"></a> Class TechnologistHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcTechnologist](CAMIPC.Technologist.ICamIpcTechnologist.md)

```csharp
public static class TechnologistHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[TechnologistHelper](CAMIPC.DotnetHelper.TechnologistHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_TechnologistHelper_CalculateAllOperationsToolpath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcTechnologist__System_Boolean_"></a> CalculateAllOperationsToolpath\(ComWrapper<ICamIpcTechnologist\>, bool\)

Calculate the toolpath of every operation of the project. Blocks until the
calculation is over.

Runs in a worker thread of CAM, not in its main one: an operation that makes machine
CLData waits inside the calculation for the frames of an external application, and on
the main thread that wait would block the very dispatch those frames arrive on.

```csharp
public static void CalculateAllOperationsToolpath(this ComWrapper<ICamIpcTechnologist> technologistCom, bool calcLinksBetweenOperations)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechnologist](CAMIPC.Technologist.ICamIpcTechnologist.md)\>

`calcLinksBetweenOperations` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_TechnologistHelper_CalculateAllOperationsToolpathAsync_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcTechnologist__System_Boolean_"></a> CalculateAllOperationsToolpathAsync\(ComWrapper<ICamIpcTechnologist\>, bool\)

Start calculating the toolpath of every operation of the project and return at once -
CAM does the work on a thread of its own.

Unlike the blocking call this leaves the IPC connection of the application free while
the calculation runs. An operation that makes machine CLData needs exactly that: it
waits inside the calculation for frames the application has yet to send.

The answer says only that CAM took the work on. How it ended is asked for separately,
through [WaitForAsyncWork(ComWrapper\<ICamIpcApplication\>, int)](CAMIPC.DotnetHelper.ApplicationHelper.md#CAMIPC_DotnetHelper_ApplicationHelper_WaitForAsyncWork_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_Int32_) - or all at once through
[CalculateAllOperationsToolpathSync(ComWrapper\<ICamIpcTechnologist\>, ComWrapper\<ICamIpcApplication\>, bool, int, int)](CAMIPC.DotnetHelper.TechnologistHelper.md#CAMIPC_DotnetHelper_TechnologistHelper_CalculateAllOperationsToolpathSync_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcTechnologist__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_Boolean_System_Int32_System_Int32_).

```csharp
public static void CalculateAllOperationsToolpathAsync(this ComWrapper<ICamIpcTechnologist> technologistCom, bool calcLinksBetweenOperations)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechnologist](CAMIPC.Technologist.ICamIpcTechnologist.md)\>

`calcLinksBetweenOperations` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_TechnologistHelper_CalculateAllOperationsToolpathSync_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcTechnologist__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_Boolean_System_Int32_System_Int32_"></a> CalculateAllOperationsToolpathSync\(ComWrapper<ICamIpcTechnologist\>, ComWrapper<ICamIpcApplication\>, bool, int, int\)

Calculate the toolpath of every operation of the project and wait for the end of the
calculation, keeping the IPC connection free all the while.

This is the blocking call an application should use when it takes part in the
calculation itself: the work is started asynchronously, and the wait is a poll of
[IsBusy(ComWrapper\<ICamIpcApplication\>)](CAMIPC.DotnetHelper.ApplicationHelper.md#CAMIPC_DotnetHelper_ApplicationHelper_IsBusy_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__) - which counts the asynchronous work CAM has
taken on and not finished yet.

A calculation that CRASHED throws here rather than passing for a success. Note what that
does and does not cover: CAM reports an error only when the calculation raised. An
operation that simply did not compute - no geometry, no tool, out of limits - is marked
as failed inside the project and the calculation as a whole ends normally. So a call
that returned means "the calculation did not crash", NOT "the toolpath is there";
whether an operation produced anything has to be read off the operation itself.

The listener for verdicts is left exactly as it was found: started here only if the
application had not started it, and stopped again only in that case.

```csharp
public static void CalculateAllOperationsToolpathSync(this ComWrapper<ICamIpcTechnologist> technologistCom, ComWrapper<ICamIpcApplication> app, bool calcLinksBetweenOperations, int timeoutMs = 600000, int pollMs = 200)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechnologist](CAMIPC.Technologist.ICamIpcTechnologist.md)\>

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

`calcLinksBetweenOperations` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`timeoutMs` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`pollMs` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Exceptions

 [TimeoutException](https://learn.microsoft.com/dotnet/api/system.timeoutexception)

CAM was still busy when the timeout ran out

 [Exception](https://learn.microsoft.com/dotnet/api/system.exception)

The calculation raised

### <a id="CAMIPC_DotnetHelper_TechnologistHelper_CopyOperation_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcTechnologist__System_String_System_String_"></a> CopyOperation\(ComWrapper<ICamIpcTechnologist\>, string, string\)

Copy the operation (with its sub-tree) inside the current technologist, inserting the copy
right after the specified operation. It is the same copy-paste the user does in the operations tree.
Pass an empty afterOperationId to insert the copy right after the source operation,
or the identifier of the root operation to make the copy the first one

```csharp
public static ComWrapper<ICamIpcTechOperation> CopyOperation(this ComWrapper<ICamIpcTechnologist> technologistCom, string sourceOperationId, string afterOperationId = "")
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechnologist](CAMIPC.Technologist.ICamIpcTechnologist.md)\>

`sourceOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`afterOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

### <a id="CAMIPC_DotnetHelper_TechnologistHelper_CreateOperation_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcTechnologist__System_String_System_String_System_String_"></a> CreateOperation\(ComWrapper<ICamIpcTechnologist\>, string, string, string\)

Create new operation of the specified type

```csharp
public static ComWrapper<ICamIpcTechOperation> CreateOperation(this ComWrapper<ICamIpcTechnologist> technologistCom, string operationTypeId, string afterOperationId, string prototypeOperationId)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechnologist](CAMIPC.Technologist.ICamIpcTechnologist.md)\>

`operationTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`afterOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`prototypeOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

### <a id="CAMIPC_DotnetHelper_TechnologistHelper_EnumerateOperationTypes_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcTechnologist__"></a> EnumerateOperationTypes\(ComWrapper<ICamIpcTechnologist\>\)

Lists all tech operation types in a technologist

```csharp
public static IEnumerable<ComWrapper<ICamIpcTechOperationType>> EnumerateOperationTypes(this ComWrapper<ICamIpcTechnologist> technologistCom)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechnologist](CAMIPC.Technologist.ICamIpcTechnologist.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperationType](CAMIPC.Technologist.ICamIpcTechOperationType.md)\>\>

### <a id="CAMIPC_DotnetHelper_TechnologistHelper_EnumerateOperations_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcTechnologist__CAMAPI_TechOperation_TCamApiReorderingMode_"></a> EnumerateOperations\(ComWrapper<ICamIpcTechnologist\>, TCamApiReorderingMode\)

Lists all tech operations in a technologist

```csharp
public static IEnumerable<ComWrapper<ICamIpcTechOperation>> EnumerateOperations(this ComWrapper<ICamIpcTechnologist> technologistCom, TCamApiReorderingMode reorderingMode)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechnologist](CAMIPC.Technologist.ICamIpcTechnologist.md)\>

`reorderingMode` [TCamApiReorderingMode](CAMAPI.TechOperation.TCamApiReorderingMode.md)

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>\>

### <a id="CAMIPC_DotnetHelper_TechnologistHelper_ExportOperation_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcTechnologist__System_String_System_String_"></a> ExportOperation\(ComWrapper<ICamIpcTechnologist\>, string, string\)

Save the operation (with its sub-tree) to an .eop file, so it can later be imported with ImportOperation

```csharp
public static void ExportOperation(this ComWrapper<ICamIpcTechnologist> technologistCom, string operationId, string filePath)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechnologist](CAMIPC.Technologist.ICamIpcTechnologist.md)\>

`operationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`filePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_TechnologistHelper_GetChannelOperations_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcTechnologist__System_Int32_"></a> GetChannelOperations\(ComWrapper<ICamIpcTechnologist\>, int\)

Enumerate operations assigned to a specific simulator channel (matched by
[GetChannelIndex(ref TExecuteContext)](CAMIPC.TechOperation.ICamIpcTechOperation.md#CAMIPC_TechOperation_ICamIpcTechOperation_GetChannelIndex_CAMIPC_ExecuteContext_TExecuteContext__)). Yielded items follow the
same auto-dispose discipline as [AsEnumerable(ComWrapper\<ICamIpcTechOperationIterator\>)](CAMIPC.DotnetHelper.TechOperationIteratorHelper.md#CAMIPC_DotnetHelper_TechOperationIteratorHelper_AsEnumerable_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperationIterator__).

```csharp
public static IEnumerable<ComWrapper<ICamIpcTechOperation>> GetChannelOperations(this ComWrapper<ICamIpcTechnologist> technologistCom, int channelIndex)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechnologist](CAMIPC.Technologist.ICamIpcTechnologist.md)\>

`channelIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>\>

### <a id="CAMIPC_DotnetHelper_TechnologistHelper_GetOperationById_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcTechnologist__System_String_"></a> GetOperationById\(ComWrapper<ICamIpcTechnologist\>, string\)

Find operation by its unique identifier (GUID)

```csharp
public static ComWrapper<ICamIpcTechOperation> GetOperationById(this ComWrapper<ICamIpcTechnologist> technologistCom, string operationId)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechnologist](CAMIPC.Technologist.ICamIpcTechnologist.md)\>

`operationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

### <a id="CAMIPC_DotnetHelper_TechnologistHelper_GetOperations_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcTechnologist__CAMAPI_TechOperation_TCamApiReorderingMode_"></a> GetOperations\(ComWrapper<ICamIpcTechnologist\>, TCamApiReorderingMode\)

Iterator over the tech operations of a technologist

```csharp
public static ComWrapper<ICamIpcTechOperationIterator> GetOperations(this ComWrapper<ICamIpcTechnologist> technologistCom, TCamApiReorderingMode reorderingMode)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechnologist](CAMIPC.Technologist.ICamIpcTechnologist.md)\>

`reorderingMode` [TCamApiReorderingMode](CAMAPI.TechOperation.TCamApiReorderingMode.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperationIterator](CAMIPC.TechOperation.ICamIpcTechOperationIterator.md)\>

### <a id="CAMIPC_DotnetHelper_TechnologistHelper_ImportOperation_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcTechnologist__System_String_System_String_"></a> ImportOperation\(ComWrapper<ICamIpcTechnologist\>, string, string\)

Import operations from an .eop file, inserting them right after the specified operation.
Pass an empty afterOperationId to append them to the end of the technology tree.
Returns the identifiers of the inserted operations

```csharp
public static ComWrapper<IListString> ImportOperation(this ComWrapper<ICamIpcTechnologist> technologistCom, string filePath, string afterOperationId = "")
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechnologist](CAMIPC.Technologist.ICamIpcTechnologist.md)\>

`filePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`afterOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IListString](CAMAPI.Generic.List.IListString.md)\>

### <a id="CAMIPC_DotnetHelper_TechnologistHelper_MoveOperation_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcTechnologist__System_String_System_String_"></a> MoveOperation\(ComWrapper<ICamIpcTechnologist\>, string, string\)

Move the operation in the technology tree to the position right after the specified one.
Pass the identifier of the root operation to make the operation the first one.
To place the operation into a group, pass the identifier of the last operation inside that group

```csharp
public static void MoveOperation(this ComWrapper<ICamIpcTechnologist> technologistCom, string operationId, string afterOperationId)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechnologist](CAMIPC.Technologist.ICamIpcTechnologist.md)\>

`operationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`afterOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_TechnologistHelper_OperationCatalogList_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcTechnologist__"></a> OperationCatalogList\(ComWrapper<ICamIpcTechnologist\>\)

Operation catalogs of the "New operation" window

```csharp
public static ComWrapper<ICamIpcOperationCatalogList> OperationCatalogList(this ComWrapper<ICamIpcTechnologist> technologistCom)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechnologist](CAMIPC.Technologist.ICamIpcTechnologist.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcOperationCatalogList](CAMIPC.Technologist.ICamIpcOperationCatalogList.md)\>

### <a id="CAMIPC_DotnetHelper_TechnologistHelper_RegisterHandler_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcTechnologist__System_String_CAMIPC_EventHandler_ICamIpcEventHandler_CAMIPC_EventHandler_ICamIpcEventListener_"></a> RegisterHandler\(ComWrapper<ICamIpcTechnologist\>, string, ICamIpcEventHandler, ICamIpcEventListener\)

Register handler for events of the technology: [ICamIpcHandlerTechnologistOperationAdded](CAMIPC.Technologist.ICamIpcHandlerTechnologistOperationAdded.md) and
[ICamIpcHandlerTechnologistToolpathCalculated](CAMIPC.Technologist.ICamIpcHandlerTechnologistToolpathCalculated.md). ToolpathCalculated takes only a synchronous
handler: GetTimeOut of its interface returns 0 or more. Calls of a synchronous handler to CAM wait while the
application waits for a blocking call of its own: an application that reads the operation in the handler
calculates with [CalculateAllOperationsToolpathSync(ComWrapper\<ICamIpcTechnologist\>, ComWrapper\<ICamIpcApplication\>, bool, int, int)](CAMIPC.DotnetHelper.TechnologistHelper.md#CAMIPC_DotnetHelper_TechnologistHelper_CalculateAllOperationsToolpathSync_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcTechnologist__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_Boolean_System_Int32_System_Int32_)

```csharp
public static void RegisterHandler(this ComWrapper<ICamIpcTechnologist> technologistCom, string handlerIdent, ICamIpcEventHandler handler, ICamIpcEventListener listener)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechnologist](CAMIPC.Technologist.ICamIpcTechnologist.md)\>

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`handler` [ICamIpcEventHandler](CAMIPC.EventHandler.ICamIpcEventHandler.md)

`listener` [ICamIpcEventListener](CAMIPC.EventHandler.ICamIpcEventListener.md)

### <a id="CAMIPC_DotnetHelper_TechnologistHelper_ResetAllOperationsToolpath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcTechnologist__"></a> ResetAllOperationsToolpath\(ComWrapper<ICamIpcTechnologist\>\)

Drop the toolpath of every operation of the project

```csharp
public static void ResetAllOperationsToolpath(this ComWrapper<ICamIpcTechnologist> technologistCom)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechnologist](CAMIPC.Technologist.ICamIpcTechnologist.md)\>

### <a id="CAMIPC_DotnetHelper_TechnologistHelper_RootOperation_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcTechnologist__"></a> RootOperation\(ComWrapper<ICamIpcTechnologist\>\)

Root operation of the technology tree

```csharp
public static ComWrapper<ICamIpcTechOperation> RootOperation(this ComWrapper<ICamIpcTechnologist> technologistCom)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechnologist](CAMIPC.Technologist.ICamIpcTechnologist.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

### <a id="CAMIPC_DotnetHelper_TechnologistHelper_UnregisterHandler_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcTechnologist__System_String_"></a> UnregisterHandler\(ComWrapper<ICamIpcTechnologist\>, string\)

Unregister handler for events of the technology

```csharp
public static void UnregisterHandler(this ComWrapper<ICamIpcTechnologist> technologistCom, string handlerIdent)
```

#### Parameters

`technologistCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechnologist](CAMIPC.Technologist.ICamIpcTechnologist.md)\>

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

