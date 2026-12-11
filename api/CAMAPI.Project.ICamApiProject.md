# <a id="CAMAPI_Project_ICamApiProject"></a> Interface ICamApiProject

Namespace: [CAMAPI.Project](CAMAPI.Project.md)  
Assembly: CAMAPI.Project.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("24317BEC-9E60-41CC-9A7A-59B7E167FDA0")]
public interface ICamApiProject
```

## Properties

### <a id="CAMAPI_Project_ICamApiProject_CAMAPIGeomModel"></a> CAMAPIGeomModel

```csharp
ICAMAPIGeometryModel CAMAPIGeomModel { get; }
```

#### Property Value

 [ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)

### <a id="CAMAPI_Project_ICamApiProject_CoordinateSystems"></a> CoordinateSystems

```csharp
ICamApiListCoordinateSystem CoordinateSystems { get; }
```

#### Property Value

 [ICamApiListCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiListCoordinateSystem.md)

### <a id="CAMAPI_Project_ICamApiProject_FeatureFinder"></a> FeatureFinder

```csharp
ICamApiFeatureFinder FeatureFinder { get; }
```

#### Property Value

 [ICamApiFeatureFinder](CAMAPI.FeatureFinder.ICamApiFeatureFinder.md)

### <a id="CAMAPI_Project_ICamApiProject_FilePath"></a> FilePath

```csharp
string FilePath { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Project_ICamApiProject_GeomImporter"></a> GeomImporter

```csharp
ICAMAPIGeometryImporter GeomImporter { get; }
```

#### Property Value

 [ICAMAPIGeometryImporter](CAMAPI.GeomImporter.ICAMAPIGeometryImporter.md)

### <a id="CAMAPI_Project_ICamApiProject_Id"></a> Id

```csharp
string Id { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Project_ICamApiProject_IsModified"></a> IsModified

```csharp
bool IsModified { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Project_ICamApiProject_Machine"></a> Machine

```csharp
ICamApiMachine Machine { get; }
```

#### Property Value

 [ICamApiMachine](CAMAPI.Machine.ICamApiMachine.md)

### <a id="CAMAPI_Project_ICamApiProject_MachineInformation"></a> MachineInformation

```csharp
ICamApiMachineInfo MachineInformation { get; }
```

#### Property Value

 [ICamApiMachineInfo](CAMAPI.Machine.ICamApiMachineInfo.md)

### <a id="CAMAPI_Project_ICamApiProject_MachineTools"></a> MachineTools

```csharp
ICamApiMachineTools MachineTools { get; }
```

#### Property Value

 [ICamApiMachineTools](CAMAPI.ToolAssemblies.ICamApiMachineTools.md)

### <a id="CAMAPI_Project_ICamApiProject_NCMaker"></a> NCMaker

```csharp
ICamApiNCMaker NCMaker { get; }
```

#### Property Value

 [ICamApiNCMaker](CAMAPI.NCMaker.ICamApiNCMaker.md)

### <a id="CAMAPI_Project_ICamApiProject_PLMConnectionId"></a> PLMConnectionId

```csharp
Guid PLMConnectionId { get; }
```

#### Property Value

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_Project_ICamApiProject_PLMItemId"></a> PLMItemId

```csharp
string PLMItemId { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Project_ICamApiProject_SimulationTolerances"></a> SimulationTolerances

```csharp
ICamApiSimulationTolerances SimulationTolerances { get; }
```

#### Property Value

 [ICamApiSimulationTolerances](CAMAPI.Simulator.ICamApiSimulationTolerances.md)

### <a id="CAMAPI_Project_ICamApiProject_Simulator"></a> Simulator

```csharp
ICamApiSimulator Simulator { get; }
```

#### Property Value

 [ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)

### <a id="CAMAPI_Project_ICamApiProject_Snapshots"></a> Snapshots

```csharp
IListCamApiSnapshot Snapshots { get; }
```

#### Property Value

 [IListCamApiSnapshot](CAMAPI.Snapshot.IListCamApiSnapshot.md)

### <a id="CAMAPI_Project_ICamApiProject_Technologist"></a> Technologist

```csharp
ICamApiTechnologist Technologist { get; }
```

#### Property Value

 [ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)

### <a id="CAMAPI_Project_ICamApiProject_ToolsList"></a> ToolsList

```csharp
ICamApiMachiningToolsList ToolsList { get; }
```

#### Property Value

 [ICamApiMachiningToolsList](CAMAPI.ToolsList.ICamApiMachiningToolsList.md)

## Methods

### <a id="CAMAPI_Project_ICamApiProject_LoadMachineFromXmlProp_CAMAPI_ResultStatus_TResultStatus__"></a> LoadMachineFromXmlProp\(out TResultStatus\)

```csharp
void LoadMachineFromXmlProp(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Project_ICamApiProject_RegisterHandler_System_String_CAMAPI_EventHandler_ICamApiEventHandler_CAMAPI_Generic_List_IListString_CAMAPI_ResultStatus_TResultStatus__"></a> RegisterHandler\(string, ICamApiEventHandler, IListString, out TResultStatus\)

```csharp
void RegisterHandler(string HandlerIdent, ICamApiEventHandler Handler, IListString Events, out TResultStatus ResultStatus)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Handler` [ICamApiEventHandler](CAMAPI.EventHandler.ICamApiEventHandler.md)

`Events` [IListString](CAMAPI.Generic.List.IListString.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Project_ICamApiProject_SaveCLDataInfo_System_String_CAMAPI_TechOperation_ICamApiTechOperationIterator_CAMAPI_ResultStatus_TResultStatus__"></a> SaveCLDataInfo\(string, ICamApiTechOperationIterator, out TResultStatus\)

```csharp
ICamApiNCMakerCLDataInfo SaveCLDataInfo(string OutputFileName, ICamApiTechOperationIterator OperationsIterator, out TResultStatus ret)
```

#### Parameters

`OutputFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`OperationsIterator` [ICamApiTechOperationIterator](CAMAPI.TechOperation.ICamApiTechOperationIterator.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiNCMakerCLDataInfo](CAMAPI.NCMaker.ICamApiNCMakerCLDataInfo.md)

### <a id="CAMAPI_Project_ICamApiProject_SaveClData_System_String_CAMAPI_TechOperation_ICamApiTechOperationIterator_CAMAPI_ResultStatus_TResultStatus__"></a> SaveClData\(string, ICamApiTechOperationIterator, out TResultStatus\)

```csharp
void SaveClData(string OutputFileName, ICamApiTechOperationIterator OperationsIterator, out TResultStatus ResultStatus)
```

#### Parameters

`OutputFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`OperationsIterator` [ICamApiTechOperationIterator](CAMAPI.TechOperation.ICamApiTechOperationIterator.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Project_ICamApiProject_SetMachine_System_Guid_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SetMachine\(Guid, string, string, out TResultStatus\)

```csharp
void SetMachine(Guid Guid, string FilePath, string TypeName, out TResultStatus ResultStatus)
```

#### Parameters

`Guid` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`TypeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Project_ICamApiProject_SetOperationTool_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SetOperationTool\(string, string, out TResultStatus\)

```csharp
void SetOperationTool(string OperationID, string ToolID, out TResultStatus ResultStatus)
```

#### Parameters

`OperationID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ToolID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Project_ICamApiProject_UnregisterHandler_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> UnregisterHandler\(string, out TResultStatus\)

```csharp
void UnregisterHandler(string HandlerIdent, out TResultStatus ResultStatus)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

