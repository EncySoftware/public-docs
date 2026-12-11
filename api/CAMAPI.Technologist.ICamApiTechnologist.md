# <a id="CAMAPI_Technologist_ICamApiTechnologist"></a> Interface ICamApiTechnologist

Namespace: [CAMAPI.Technologist](CAMAPI.Technologist.md)  
Assembly: CAMAPI.Technologist.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("7E69B7F7-E859-413A-ABCC-6DFF6F4F89A8")]
public interface ICamApiTechnologist
```

## Properties

### <a id="CAMAPI_Technologist_ICamApiTechnologist_CurrentOperation"></a> CurrentOperation

```csharp
ICamApiTechOperation CurrentOperation { get; set; }
```

#### Property Value

 [ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)

### <a id="CAMAPI_Technologist_ICamApiTechnologist_OperationCatalogList"></a> OperationCatalogList

```csharp
ICamApiOperationCatalogList OperationCatalogList { get; }
```

#### Property Value

 [ICamApiOperationCatalogList](CAMAPI.Technologist.ICamApiOperationCatalogList.md)

### <a id="CAMAPI_Technologist_ICamApiTechnologist_OperationTypes"></a> OperationTypes

```csharp
ICamApiTechOperationTypeIterator OperationTypes { get; }
```

#### Property Value

 [ICamApiTechOperationTypeIterator](CAMAPI.Technologist.ICamApiTechOperationTypeIterator.md)

### <a id="CAMAPI_Technologist_ICamApiTechnologist_PartAndStageList"></a> PartAndStageList

```csharp
ICamApiPartAndStageList PartAndStageList { get; }
```

#### Property Value

 [ICamApiPartAndStageList](CAMAPI.PartStage.ICamApiPartAndStageList.md)

### <a id="CAMAPI_Technologist_ICamApiTechnologist_ResetToolpathLocked"></a> ResetToolpathLocked

```csharp
bool ResetToolpathLocked { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Technologist_ICamApiTechnologist_RootOperation"></a> RootOperation

```csharp
ICamApiTechOperation RootOperation { get; }
```

#### Property Value

 [ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)

## Methods

### <a id="CAMAPI_Technologist_ICamApiTechnologist_CalculateAllOperationsToolpath_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> CalculateAllOperationsToolpath\(bool, out TResultStatus\)

```csharp
void CalculateAllOperationsToolpath(bool CalcLinksBetweenOperations, out TResultStatus ResultStatus)
```

#### Parameters

`CalcLinksBetweenOperations` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Technologist_ICamApiTechnologist_CalculateToolpath_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> CalculateToolpath\(bool, out TResultStatus\)

```csharp
void CalculateToolpath(bool CalcLinksBetweenOperations, out TResultStatus ResultStatus)
```

#### Parameters

`CalcLinksBetweenOperations` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Technologist_ICamApiTechnologist_CopyOperation_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> CopyOperation\(string, string, out TResultStatus\)

```csharp
ICamApiTechOperation CopyOperation(string SourceOperationId, string AfterOperationId, out TResultStatus ResultStatus)
```

#### Parameters

`SourceOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AfterOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)

### <a id="CAMAPI_Technologist_ICamApiTechnologist_CreateOperation_System_String_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> CreateOperation\(string, string, string, out TResultStatus\)

```csharp
ICamApiTechOperation CreateOperation(string OperationTypeId, string AfterOperationId, string PrototypeOperationId, out TResultStatus ResultStatus)
```

#### Parameters

`OperationTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AfterOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`PrototypeOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)

### <a id="CAMAPI_Technologist_ICamApiTechnologist_CreateOperationFromUserTemplate_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> CreateOperationFromUserTemplate\(string, string, out TResultStatus\)

```csharp
ICamApiTechOperation CreateOperationFromUserTemplate(string UserOperationId, string AfterOperationId, out TResultStatus ResultStatus)
```

#### Parameters

`UserOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AfterOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)

### <a id="CAMAPI_Technologist_ICamApiTechnologist_CreatePart_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> CreatePart\(int, out TResultStatus\)

```csharp
ICamApiPart CreatePart(int ExternalID, out TResultStatus ResultStatus)
```

#### Parameters

`ExternalID` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiPart](CAMAPI.PartStage.ICamApiPart.md)

### <a id="CAMAPI_Technologist_ICamApiTechnologist_CreateSetupStage_CAMAPI_ResultStatus_TResultStatus__"></a> CreateSetupStage\(out TResultStatus\)

```csharp
ICamApiSetupStage CreateSetupStage(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiSetupStage](CAMAPI.PartStage.ICamApiSetupStage.md)

### <a id="CAMAPI_Technologist_ICamApiTechnologist_DeleteOperation_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> DeleteOperation\(string, out TResultStatus\)

```csharp
void DeleteOperation(string OperationId, out TResultStatus ResultStatus)
```

#### Parameters

`OperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Technologist_ICamApiTechnologist_DeletePart_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> DeletePart\(int, out TResultStatus\)

```csharp
void DeletePart(int PartIndex, out TResultStatus ResultStatus)
```

#### Parameters

`PartIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Technologist_ICamApiTechnologist_DeletePartStage_System_Int32_System_Int32_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> DeletePartStage\(int, int, bool, out TResultStatus\)

```csharp
void DeletePartStage(int PartIndex, int SetupStageIndex, bool IncludingNextStages, out TResultStatus ResultStatus)
```

#### Parameters

`PartIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`SetupStageIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`IncludingNextStages` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Technologist_ICamApiTechnologist_DeleteSetupStage_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> DeleteSetupStage\(int, out TResultStatus\)

```csharp
void DeleteSetupStage(int SetupStageIndex, out TResultStatus ResultStatus)
```

#### Parameters

`SetupStageIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Technologist_ICamApiTechnologist_ExportOperation_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> ExportOperation\(string, string, out TResultStatus\)

```csharp
void ExportOperation(string OperationId, string FilePath, out TResultStatus ResultStatus)
```

#### Parameters

`OperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Technologist_ICamApiTechnologist_GetActiveReorderingModeOfSimulation_CAMAPI_ResultStatus_TResultStatus__"></a> GetActiveReorderingModeOfSimulation\(out TResultStatus\)

```csharp
TCamApiReorderingMode GetActiveReorderingModeOfSimulation(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TCamApiReorderingMode](CAMAPI.TechOperation.TCamApiReorderingMode.md)

### <a id="CAMAPI_Technologist_ICamApiTechnologist_GetActiveReorderingModeOfTechnology_CAMAPI_ResultStatus_TResultStatus__"></a> GetActiveReorderingModeOfTechnology\(out TResultStatus\)

```csharp
TCamApiReorderingMode GetActiveReorderingModeOfTechnology(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TCamApiReorderingMode](CAMAPI.TechOperation.TCamApiReorderingMode.md)

### <a id="CAMAPI_Technologist_ICamApiTechnologist_GetAvailableOperationTypeIds_CAMAPI_ResultStatus_TResultStatus__"></a> GetAvailableOperationTypeIds\(out TResultStatus\)

```csharp
IListString GetAvailableOperationTypeIds(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_Technologist_ICamApiTechnologist_GetOperationById_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> GetOperationById\(string, out TResultStatus\)

```csharp
ICamApiTechOperation GetOperationById(string OperationId, out TResultStatus ResultStatus)
```

#### Parameters

`OperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)

### <a id="CAMAPI_Technologist_ICamApiTechnologist_GetOperations_CAMAPI_TechOperation_TCamApiReorderingMode_CAMAPI_ResultStatus_TResultStatus__"></a> GetOperations\(TCamApiReorderingMode, out TResultStatus\)

```csharp
ICamApiTechOperationIterator GetOperations(TCamApiReorderingMode ReorderingMode, out TResultStatus ResultStatus)
```

#### Parameters

`ReorderingMode` [TCamApiReorderingMode](CAMAPI.TechOperation.TCamApiReorderingMode.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiTechOperationIterator](CAMAPI.TechOperation.ICamApiTechOperationIterator.md)

### <a id="CAMAPI_Technologist_ICamApiTechnologist_ImportOperation_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> ImportOperation\(string, string, out TResultStatus\)

```csharp
IListString ImportOperation(string FilePath, string AfterOperationId, out TResultStatus ResultStatus)
```

#### Parameters

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AfterOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_Technologist_ICamApiTechnologist_MoveOperation_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> MoveOperation\(string, string, out TResultStatus\)

```csharp
void MoveOperation(string OperationId, string AfterOperationId, out TResultStatus ResultStatus)
```

#### Parameters

`OperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AfterOperationId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Technologist_ICamApiTechnologist_RegisterHandler_System_String_CAMAPI_EventHandler_ICamApiEventHandler_CAMAPI_Generic_List_IListString_CAMAPI_ResultStatus_TResultStatus__"></a> RegisterHandler\(string, ICamApiEventHandler, IListString, out TResultStatus\)

```csharp
void RegisterHandler(string HandlerIdent, ICamApiEventHandler Handler, IListString Events, out TResultStatus ResultStatus)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Handler` [ICamApiEventHandler](CAMAPI.EventHandler.ICamApiEventHandler.md)

`Events` [IListString](CAMAPI.Generic.List.IListString.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Technologist_ICamApiTechnologist_ResetAllOperationsToolpath"></a> ResetAllOperationsToolpath\(\)

```csharp
void ResetAllOperationsToolpath()
```

### <a id="CAMAPI_Technologist_ICamApiTechnologist_ResetToolpath"></a> ResetToolpath\(\)

```csharp
void ResetToolpath()
```

### <a id="CAMAPI_Technologist_ICamApiTechnologist_SwitchOperationEnability"></a> SwitchOperationEnability\(\)

```csharp
void SwitchOperationEnability()
```

### <a id="CAMAPI_Technologist_ICamApiTechnologist_UnregisterHandler_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> UnregisterHandler\(string, out TResultStatus\)

```csharp
void UnregisterHandler(string HandlerIdent, out TResultStatus ResultStatus)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

