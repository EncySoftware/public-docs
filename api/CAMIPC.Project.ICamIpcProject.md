# <a id="CAMIPC_Project_ICamIpcProject"></a> Interface ICamIpcProject

Namespace: [CAMIPC.Project](CAMIPC.Project.md)  
Assembly: CAMIPC.Project.dll  

```csharp
[Guid("5AE98B61-9A3A-44C3-965E-BD04654FD0C1")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcProject
```

## Properties

### <a id="CAMIPC_Project_ICamIpcProject_CoordinateSystems"></a> CoordinateSystems

```csharp
ICamIpcListCoordinateSystem CoordinateSystems { get; }
```

#### Property Value

 [ICamIpcListCoordinateSystem](CAMIPC.CoordinateSystem.ICamIpcListCoordinateSystem.md)

### <a id="CAMIPC_Project_ICamIpcProject_FeatureFinder"></a> FeatureFinder

```csharp
ICamIpcFeatureFinder FeatureFinder { get; }
```

#### Property Value

 [ICamIpcFeatureFinder](CAMIPC.FeatureFinder.ICamIpcFeatureFinder.md)

### <a id="CAMIPC_Project_ICamIpcProject_GeomModel"></a> GeomModel

```csharp
ICamIpcGeometryModel GeomModel { get; }
```

#### Property Value

 [ICamIpcGeometryModel](CAMIPC.GeomModel.ICamIpcGeometryModel.md)

### <a id="CAMIPC_Project_ICamIpcProject_Machine"></a> Machine

```csharp
ICamIpcMachine Machine { get; }
```

#### Property Value

 [ICamIpcMachine](CAMIPC.Machine.ICamIpcMachine.md)

### <a id="CAMIPC_Project_ICamIpcProject_MachineInformation"></a> MachineInformation

```csharp
ICamIpcMachineInfo MachineInformation { get; }
```

#### Property Value

 [ICamIpcMachineInfo](CAMIPC.Machine.ICamIpcMachineInfo.md)

### <a id="CAMIPC_Project_ICamIpcProject_MachineTools"></a> MachineTools

```csharp
ICamIpcMachineTools MachineTools { get; }
```

#### Property Value

 [ICamIpcMachineTools](CAMIPC.ToolAssemblies.ICamIpcMachineTools.md)

### <a id="CAMIPC_Project_ICamIpcProject_Simulator"></a> Simulator

```csharp
ICamIpcSimulator Simulator { get; }
```

#### Property Value

 [ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)

### <a id="CAMIPC_Project_ICamIpcProject_ToolsList"></a> ToolsList

```csharp
ICamIpcMachiningToolsList ToolsList { get; }
```

#### Property Value

 [ICamIpcMachiningToolsList](CAMIPC.ToolsList.ICamIpcMachiningToolsList.md)

## Methods

### <a id="CAMIPC_Project_ICamIpcProject_GetFilePath_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFilePath\(ref TExecuteContext\)

```csharp
string GetFilePath(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Project_ICamIpcProject_GetGeomImporter_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetGeomImporter\(ref TExecuteContext\)

```csharp
ICamIpcGeometryImporter GetGeomImporter(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcGeometryImporter](CAMIPC.GeomImporter.ICamIpcGeometryImporter.md)

### <a id="CAMIPC_Project_ICamIpcProject_GetId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetId\(ref TExecuteContext\)

```csharp
string GetId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Project_ICamIpcProject_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Project_ICamIpcProject_GetIsModified_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsModified\(ref TExecuteContext\)

```csharp
bool GetIsModified(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Project_ICamIpcProject_GetNCMaker_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetNCMaker\(ref TExecuteContext\)

```csharp
ICamIpcNCMaker GetNCMaker(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcNCMaker](CAMIPC.NCMaker.ICamIpcNCMaker.md)

### <a id="CAMIPC_Project_ICamIpcProject_GetPLMConnectionId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetPLMConnectionId\(ref TExecuteContext\)

```csharp
Guid GetPLMConnectionId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMIPC_Project_ICamIpcProject_GetPLMItemId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetPLMItemId\(ref TExecuteContext\)

```csharp
string GetPLMItemId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Project_ICamIpcProject_GetSnapshots_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSnapshots\(ref TExecuteContext\)

```csharp
IListCamIpcSnapshot GetSnapshots(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListCamIpcSnapshot](CAMIPC.Snapshot.IListCamIpcSnapshot.md)

### <a id="CAMIPC_Project_ICamIpcProject_GetTechnologist_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetTechnologist\(ref TExecuteContext\)

```csharp
ICamIpcTechnologist GetTechnologist(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcTechnologist](CAMIPC.Technologist.ICamIpcTechnologist.md)

### <a id="CAMIPC_Project_ICamIpcProject_LoadMachineFromXmlProp_CAMIPC_ExecuteContext_TExecuteContext__"></a> LoadMachineFromXmlProp\(ref TExecuteContext\)

```csharp
void LoadMachineFromXmlProp(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Project_ICamIpcProject_RegisterHandler_System_String_CAMIPC_EventHandler_ICamIpcEventHandler_CAMIPC_EventHandler_ICamIpcEventListener_CAMIPC_ExecuteContext_TExecuteContext__"></a> RegisterHandler\(string, ICamIpcEventHandler, ICamIpcEventListener, ref TExecuteContext\)

```csharp
void RegisterHandler(string HandlerIdent, ICamIpcEventHandler Handler, ICamIpcEventListener Listener, ref TExecuteContext ExecuteContext)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Handler` [ICamIpcEventHandler](CAMIPC.EventHandler.ICamIpcEventHandler.md)

`Listener` [ICamIpcEventListener](CAMIPC.EventHandler.ICamIpcEventListener.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Project_ICamIpcProject_SaveCLDataInfo_System_String_CAMIPC_TechOperation_ICamIpcTechOperationIterator_CAMIPC_ExecuteContext_TExecuteContext__"></a> SaveCLDataInfo\(string, ICamIpcTechOperationIterator, ref TExecuteContext\)

```csharp
ICamIpcNCMakerCLDataInfo SaveCLDataInfo(string OutputFileName, ICamIpcTechOperationIterator OperationsIterator, ref TExecuteContext ExecuteContext)
```

#### Parameters

`OutputFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`OperationsIterator` [ICamIpcTechOperationIterator](CAMIPC.TechOperation.ICamIpcTechOperationIterator.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcNCMakerCLDataInfo](CAMIPC.NCMaker.ICamIpcNCMakerCLDataInfo.md)

### <a id="CAMIPC_Project_ICamIpcProject_SaveClData_System_String_CAMIPC_TechOperation_ICamIpcTechOperationIterator_CAMIPC_ExecuteContext_TExecuteContext__"></a> SaveClData\(string, ICamIpcTechOperationIterator, ref TExecuteContext\)

```csharp
void SaveClData(string OutputFileName, ICamIpcTechOperationIterator OperationsIterator, ref TExecuteContext ExecuteContext)
```

#### Parameters

`OutputFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`OperationsIterator` [ICamIpcTechOperationIterator](CAMIPC.TechOperation.ICamIpcTechOperationIterator.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Project_ICamIpcProject_SetMachine_System_Guid_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetMachine\(Guid, string, string, ref TExecuteContext\)

```csharp
void SetMachine(Guid Guid, string FilePath, string TypeName, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Guid` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`TypeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Project_ICamIpcProject_SetOperationTool_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetOperationTool\(string, string, ref TExecuteContext\)

```csharp
void SetOperationTool(string OperationID, string ToolID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`OperationID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ToolID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Project_ICamIpcProject_UnregisterHandler_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> UnregisterHandler\(string, ref TExecuteContext\)

```csharp
void UnregisterHandler(string HandlerIdent, ref TExecuteContext ExecuteContext)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

