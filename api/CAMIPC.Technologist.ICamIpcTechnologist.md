# <a id="CAMIPC_Technologist_ICamIpcTechnologist"></a> Interface ICamIpcTechnologist

Namespace: [CAMIPC.Technologist](CAMIPC.Technologist.md)  
Assembly: CAMIPC.Technologist.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("D349CCC0-D175-4F08-95D2-8469F29B9B8F")]
public interface ICamIpcTechnologist
```

## Properties

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_CurrentOperation"></a> CurrentOperation

```csharp
ICamIpcTechOperation CurrentOperation { get; }
```

#### Property Value

 [ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_OperationCatalogList"></a> OperationCatalogList

```csharp
ICamIpcOperationCatalogList OperationCatalogList { get; }
```

#### Property Value

 [ICamIpcOperationCatalogList](CAMIPC.Technologist.ICamIpcOperationCatalogList.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_OperationTypes"></a> OperationTypes

```csharp
ICamIpcTechOperationTypeIterator OperationTypes { get; }
```

#### Property Value

 [ICamIpcTechOperationTypeIterator](CAMIPC.Technologist.ICamIpcTechOperationTypeIterator.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_RootOperation"></a> RootOperation

```csharp
ICamIpcTechOperation RootOperation { get; }
```

#### Property Value

 [ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)

## Methods

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_CalculateAllOperationsToolpath_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> CalculateAllOperationsToolpath\(bool, ref TExecuteContext\)

```csharp
void CalculateAllOperationsToolpath(bool CalcLinksBetweenOperations, ref TExecuteContext ExecuteContext)
```

#### Parameters

`CalcLinksBetweenOperations` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_CalculateToolpath_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> CalculateToolpath\(bool, ref TExecuteContext\)

```csharp
void CalculateToolpath(bool CalcLinksBetweenOperations, ref TExecuteContext ExecuteContext)
```

#### Parameters

`CalcLinksBetweenOperations` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_CopyOperation_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> CopyOperation\(string, string, ref TExecuteContext\)

```csharp
ICamIpcTechOperation CopyOperation(string SourceOperationId, string AfterOperationId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`SourceOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AfterOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_CreateOperation_System_String_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateOperation\(string, string, string, ref TExecuteContext\)

```csharp
ICamIpcTechOperation CreateOperation(string OperationTypeId, string AfterOperationId, string PrototypeOperationId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`OperationTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AfterOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`PrototypeOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_CreateOperationFromUserTemplate_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateOperationFromUserTemplate\(string, string, ref TExecuteContext\)

```csharp
ICamIpcTechOperation CreateOperationFromUserTemplate(string UserOperationId, string AfterOperationId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`UserOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AfterOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_CreatePart_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreatePart\(int, ref TExecuteContext\)

```csharp
ICamIpcPart CreatePart(int ExternalID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExternalID` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcPart](CAMIPC.PartStage.ICamIpcPart.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_CreateSetupStage_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateSetupStage\(ref TExecuteContext\)

```csharp
ICamIpcSetupStage CreateSetupStage(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcSetupStage](CAMIPC.PartStage.ICamIpcSetupStage.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_DeleteOperation_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> DeleteOperation\(string, ref TExecuteContext\)

```csharp
void DeleteOperation(string OperationId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`OperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_DeletePart_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> DeletePart\(int, ref TExecuteContext\)

```csharp
void DeletePart(int PartIndex, ref TExecuteContext ExecuteContext)
```

#### Parameters

`PartIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_DeletePartStage_System_Int32_System_Int32_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> DeletePartStage\(int, int, bool, ref TExecuteContext\)

```csharp
void DeletePartStage(int PartIndex, int SetupStageIndex, bool IncludingNextStages, ref TExecuteContext ExecuteContext)
```

#### Parameters

`PartIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`SetupStageIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`IncludingNextStages` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_DeleteSetupStage_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> DeleteSetupStage\(int, ref TExecuteContext\)

```csharp
void DeleteSetupStage(int SetupStageIndex, ref TExecuteContext ExecuteContext)
```

#### Parameters

`SetupStageIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_ExportOperation_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> ExportOperation\(string, string, ref TExecuteContext\)

```csharp
void ExportOperation(string OperationId, string FilePath, ref TExecuteContext ExecuteContext)
```

#### Parameters

`OperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_GetActiveReorderingModeOfSimulation_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetActiveReorderingModeOfSimulation\(ref TExecuteContext\)

```csharp
TCamApiReorderingMode GetActiveReorderingModeOfSimulation(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TCamApiReorderingMode](CAMAPI.TechOperation.TCamApiReorderingMode.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_GetActiveReorderingModeOfTechnology_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetActiveReorderingModeOfTechnology\(ref TExecuteContext\)

```csharp
TCamApiReorderingMode GetActiveReorderingModeOfTechnology(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TCamApiReorderingMode](CAMAPI.TechOperation.TCamApiReorderingMode.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_GetAvailableOperationTypeIds_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAvailableOperationTypeIds\(ref TExecuteContext\)

```csharp
IListString GetAvailableOperationTypeIds(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_GetOperationById_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetOperationById\(string, ref TExecuteContext\)

```csharp
ICamIpcTechOperation GetOperationById(string OperationId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`OperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_GetOperations_CAMAPI_TechOperation_TCamApiReorderingMode_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetOperations\(TCamApiReorderingMode, ref TExecuteContext\)

```csharp
ICamIpcTechOperationIterator GetOperations(TCamApiReorderingMode ReorderingMode, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ReorderingMode` [TCamApiReorderingMode](CAMAPI.TechOperation.TCamApiReorderingMode.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcTechOperationIterator](CAMIPC.TechOperation.ICamIpcTechOperationIterator.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_GetPartAndStageList_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetPartAndStageList\(ref TExecuteContext\)

```csharp
ICamIpcPartAndStageList GetPartAndStageList(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcPartAndStageList](CAMIPC.PartStage.ICamIpcPartAndStageList.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_ImportOperation_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> ImportOperation\(string, string, ref TExecuteContext\)

```csharp
IListString ImportOperation(string FilePath, string AfterOperationId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AfterOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_MoveOperation_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> MoveOperation\(string, string, ref TExecuteContext\)

```csharp
void MoveOperation(string OperationId, string AfterOperationId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`OperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AfterOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_RegisterHandler_System_String_CAMIPC_EventHandler_ICamIpcEventHandler_CAMIPC_EventHandler_ICamIpcEventListener_CAMIPC_ExecuteContext_TExecuteContext__"></a> RegisterHandler\(string, ICamIpcEventHandler, ICamIpcEventListener, ref TExecuteContext\)

```csharp
void RegisterHandler(string HandlerIdent, ICamIpcEventHandler Handler, ICamIpcEventListener Listener, ref TExecuteContext ExecuteContext)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Handler` [ICamIpcEventHandler](CAMIPC.EventHandler.ICamIpcEventHandler.md)

`Listener` [ICamIpcEventListener](CAMIPC.EventHandler.ICamIpcEventListener.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_ResetAllOperationsToolpath_CAMIPC_ExecuteContext_TExecuteContext__"></a> ResetAllOperationsToolpath\(ref TExecuteContext\)

```csharp
void ResetAllOperationsToolpath(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_ResetToolpath_CAMIPC_ExecuteContext_TExecuteContext__"></a> ResetToolpath\(ref TExecuteContext\)

```csharp
void ResetToolpath(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_SetCurrentOperation_CAMIPC_TechOperation_ICamIpcTechOperation_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetCurrentOperation\(ICamIpcTechOperation, ref TExecuteContext\)

```csharp
void SetCurrentOperation(ICamIpcTechOperation Operation, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Operation` [ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_SwitchOperationEnability_CAMIPC_ExecuteContext_TExecuteContext__"></a> SwitchOperationEnability\(ref TExecuteContext\)

```csharp
void SwitchOperationEnability(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Technologist_ICamIpcTechnologist_UnregisterHandler_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> UnregisterHandler\(string, ref TExecuteContext\)

```csharp
void UnregisterHandler(string HandlerIdent, ref TExecuteContext ExecuteContext)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

