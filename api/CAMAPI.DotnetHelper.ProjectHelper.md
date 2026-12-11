# <a id="CAMAPI_DotnetHelper_ProjectHelper"></a> Class ProjectHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiProject](CAMAPI.Project.ICamApiProject.md)

```csharp
public static class ProjectHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ProjectHelper](CAMAPI.DotnetHelper.ProjectHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ProjectHelper_CAMAPIGeomModel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__"></a> CAMAPIGeomModel\(ComWrapper<ICamApiProject\>\)

Geometrical model

```csharp
public static ComWrapper<ICAMAPIGeometryModel> CAMAPIGeomModel(this ComWrapper<ICamApiProject> projectCom)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryModel](CAMAPI.GeomModel.ICAMAPIGeometryModel.md)\>

### <a id="CAMAPI_DotnetHelper_ProjectHelper_CoordinateSystems_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__"></a> CoordinateSystems\(ComWrapper<ICamApiProject\>\)

List of coordinate systems

```csharp
public static ComWrapper<ICamApiListCoordinateSystem> CoordinateSystems(this ComWrapper<ICamApiProject> projectCom)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListCoordinateSystem](CAMAPI.CoordinateSystem.ICamApiListCoordinateSystem.md)\>

### <a id="CAMAPI_DotnetHelper_ProjectHelper_FeatureFinder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__"></a> FeatureFinder\(ComWrapper<ICamApiProject\>\)

Feature finder — provides access to recognized features of the current project

```csharp
public static ComWrapper<ICamApiFeatureFinder> FeatureFinder(this ComWrapper<ICamApiProject> projectCom)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFeatureFinder](CAMAPI.FeatureFinder.ICamApiFeatureFinder.md)\>

### <a id="CAMAPI_DotnetHelper_ProjectHelper_FilePath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__"></a> FilePath\(ComWrapper<ICamApiProject\>\)

Path to project file

```csharp
public static string FilePath(this ComWrapper<ICamApiProject> projectCom)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ProjectHelper_GenerateNCProgram_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__System_String_System_String_System_String_System_String_"></a> GenerateNCProgram\(ComWrapper<ICamApiProject\>, string, string, string, string\)

Generate NC program (postprocessing). Universal: post type is detected from
postProcessorFilePath extension (.dll = dotnet, else sppx). OutputFolder + NcFileName apply
to sppx posts; for dotnet the settings (including its own output folder) come from settingsXml,
which is written to a temp file and passed as SettingsFilePath. CLData covers the operations
included in the NC program, operations excluded from it are skipped.

```csharp
public static void GenerateNCProgram(this ComWrapper<ICamApiProject> projectCom, string postProcessorFilePath, string outputFolder, string ncFileName, string settingsXml)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

`postProcessorFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`outputFolder` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ncFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`settingsXml` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ProjectHelper_GeomImporter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__"></a> GeomImporter\(ComWrapper<ICamApiProject\>\)

Geometrical files importer

```csharp
public static ComWrapper<ICAMAPIGeometryImporter> GeomImporter(this ComWrapper<ICamApiProject> projectCom)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryImporter](CAMAPI.GeomImporter.ICAMAPIGeometryImporter.md)\>

### <a id="CAMAPI_DotnetHelper_ProjectHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__"></a> Id\(ComWrapper<ICamApiProject\>\)

Unique identifier of project

```csharp
public static string Id(this ComWrapper<ICamApiProject> projectCom)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ProjectHelper_IsModified_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__"></a> IsModified\(ComWrapper<ICamApiProject\>\)

True if the project has unsaved changes (live check, same condition that triggers the save prompt)

```csharp
public static bool IsModified(this ComWrapper<ICamApiProject> projectCom)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ProjectHelper_LoadMachineFromXmlProp_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__"></a> LoadMachineFromXmlProp\(ComWrapper<ICamApiProject\>\)

Rebuild the project machine from its current XML properties — the apply step for edits
made through Machine.XMLProp. Also rebuilds the state derived from the machine.

```csharp
public static void LoadMachineFromXmlProp(this ComWrapper<ICamApiProject> projectCom)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

### <a id="CAMAPI_DotnetHelper_ProjectHelper_Machine_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__"></a> Machine\(ComWrapper<ICamApiProject\>\)

Get machine instance

```csharp
public static ComWrapper<ICamApiMachine> Machine(this ComWrapper<ICamApiProject> projectCom)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachine](CAMAPI.Machine.ICamApiMachine.md)\>

### <a id="CAMAPI_DotnetHelper_ProjectHelper_MachineInformation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__"></a> MachineInformation\(ComWrapper<ICamApiProject\>\)

Global properties about the project's machine

```csharp
public static ComWrapper<ICamApiMachineInfo> MachineInformation(this ComWrapper<ICamApiProject> projectCom)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineInfo](CAMAPI.Machine.ICamApiMachineInfo.md)\>

### <a id="CAMAPI_DotnetHelper_ProjectHelper_NCMaker_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__"></a> NCMaker\(ComWrapper<ICamApiProject\>\)

NC maker of project

```csharp
public static ComWrapper<ICamApiNCMaker> NCMaker(this ComWrapper<ICamApiProject> projectCom)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNCMaker](CAMAPI.NCMaker.ICamApiNCMaker.md)\>

### <a id="CAMAPI_DotnetHelper_ProjectHelper_PLMConnectionId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__"></a> PLMConnectionId\(ComWrapper<ICamApiProject\>\)

Unique identifier of the PLM connection, if the project was loaded from PLM

```csharp
public static Guid PLMConnectionId(this ComWrapper<ICamApiProject> projectCom)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_ProjectHelper_PLMItemId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__"></a> PLMItemId\(ComWrapper<ICamApiProject\>\)

Unique identifier of the project inside PLM system, if the project was loaded from PLM

```csharp
public static string PLMItemId(this ComWrapper<ICamApiProject> projectCom)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ProjectHelper_RegisterGeometryImportedHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__System_String_System_Action_System_Collections_Generic_IReadOnlyList_System_String___System_Boolean_"></a> RegisterGeometryImportedHandler\(ComWrapper<ICamApiProject\>, string, Action<IReadOnlyList<string\>\>, bool\)

Subscribe to the import of geometry files into the project model. By default the callback fires
asynchronously on a background thread (marshal to the UI thread before touching UI). Pass async=false
to receive it on the thread that imported the files

```csharp
public static object RegisterGeometryImportedHandler(this ComWrapper<ICamApiProject> projectCom, string handlerIdent, Action<IReadOnlyList<string>> onImported, bool async = true)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

[Project](CAMAPI.Project.md)

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

Identifier to unsubscribe with

`onImported` [Action](https://learn.microsoft.com/dotnet/api/system.action\-1)<[IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>\>

Callback receiving the imported file paths

`async` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Whether the callback runs on a background thread

#### Returns

 [object](https://learn.microsoft.com/dotnet/api/system.object)

Handler object - keep the reference alive while subscribed

### <a id="CAMAPI_DotnetHelper_ProjectHelper_RegisterNCProgramGeneratedHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__System_String_System_Action_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_NCMaker_ICamApiNCGenerationResults___System_Boolean_"></a> RegisterNCProgramGeneratedHandler\(ComWrapper<ICamApiProject\>, string, Action<ComWrapper<ICamApiNCGenerationResults\>\>, bool\)

Subscribe to the generation of an NC program of the project. By default the callback fires
asynchronously on a background thread (marshal to the UI thread before touching UI). Pass async=false
to receive it on the thread that generated the program. The wrapper handed to the callback is disposed
right after it returns

```csharp
public static object RegisterNCProgramGeneratedHandler(this ComWrapper<ICamApiProject> projectCom, string handlerIdent, Action<ComWrapper<ICamApiNCGenerationResults>> onGenerated, bool async = true)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

[Project](CAMAPI.Project.md)

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

Identifier to unsubscribe with

`onGenerated` [Action](https://learn.microsoft.com/dotnet/api/system.action\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNCGenerationResults](CAMAPI.NCMaker.ICamApiNCGenerationResults.md)\>\>

Callback receiving the generation results

`async` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Whether the callback runs on a background thread

#### Returns

 [object](https://learn.microsoft.com/dotnet/api/system.object)

Handler object - keep the reference alive while subscribed

### <a id="CAMAPI_DotnetHelper_ProjectHelper_SaveCLDataInfo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__System_String_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperationIterator__"></a> SaveCLDataInfo\(ComWrapper<ICamApiProject\>, string, ComWrapper<ICamApiTechOperationIterator\>?\)

Creates new file with CLData and returns the list of operations used to generate it

```csharp
public static ComWrapper<ICamApiNCMakerCLDataInfo> SaveCLDataInfo(this ComWrapper<ICamApiProject> projectCom, string outputFileName, ComWrapper<ICamApiTechOperationIterator>? operationsIterator = null)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

`outputFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`operationsIterator` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperationIterator](CAMAPI.TechOperation.ICamApiTechOperationIterator.md)\>?

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNCMakerCLDataInfo](CAMAPI.NCMaker.ICamApiNCMakerCLDataInfo.md)\>

### <a id="CAMAPI_DotnetHelper_ProjectHelper_SaveClData_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__System_String_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperationIterator__"></a> SaveClData\(ComWrapper<ICamApiProject\>, string, ComWrapper<ICamApiTechOperationIterator\>?\)

Create new file with CLData (will overwrite existing file)

```csharp
public static void SaveClData(this ComWrapper<ICamApiProject> projectCom, string outputFileName, ComWrapper<ICamApiTechOperationIterator>? operationsIterator = null)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

[Project](CAMAPI.Project.md)

`outputFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

Path to file

`operationsIterator` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperationIterator](CAMAPI.TechOperation.ICamApiTechOperationIterator.md)\>?

Iterator of operations to save (may be null)

### <a id="CAMAPI_DotnetHelper_ProjectHelper_SetMachine_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__System_Guid_System_String_System_String_"></a> SetMachine\(ComWrapper<ICamApiProject\>, Guid, string, string\)

Set machine for the project by guid, file path and type name

```csharp
public static void SetMachine(this ComWrapper<ICamApiProject> projectCom, Guid guid, string filePath, string typeName)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

`guid` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`filePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`typeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ProjectHelper_SetOperationTool_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__System_String_System_String_"></a> SetOperationTool\(ComWrapper<ICamApiProject\>, string, string\)

Set tool for operation

```csharp
public static void SetOperationTool(this ComWrapper<ICamApiProject> projectCom, string operationID, string toolID)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

[Project](CAMAPI.Project.md)

`operationID` [string](https://learn.microsoft.com/dotnet/api/system.string)

Operation identifier

`toolID` [string](https://learn.microsoft.com/dotnet/api/system.string)

Tool identifier

### <a id="CAMAPI_DotnetHelper_ProjectHelper_SimulationTolerances_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__"></a> SimulationTolerances\(ComWrapper<ICamApiProject\>\)

Simulation tolerance settings of the project

```csharp
public static ComWrapper<ICamApiSimulationTolerances> SimulationTolerances(this ComWrapper<ICamApiProject> projectCom)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulationTolerances](CAMAPI.Simulator.ICamApiSimulationTolerances.md)\>

### <a id="CAMAPI_DotnetHelper_ProjectHelper_Simulator_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__"></a> Simulator\(ComWrapper<ICamApiProject\>\)

Manager of simulation of the project

```csharp
public static ComWrapper<ICamApiSimulator> Simulator(this ComWrapper<ICamApiProject> projectCom)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSimulator](CAMAPI.Simulator.ICamApiSimulator.md)\>

### <a id="CAMAPI_DotnetHelper_ProjectHelper_Snapshots_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__"></a> Snapshots\(ComWrapper<ICamApiProject\>\)

List of snapshots

```csharp
public static ComWrapper<IListCamApiSnapshot> Snapshots(this ComWrapper<ICamApiProject> projectCom)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListCamApiSnapshot](CAMAPI.Snapshot.IListCamApiSnapshot.md)\>

### <a id="CAMAPI_DotnetHelper_ProjectHelper_Technologist_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__"></a> Technologist\(ComWrapper<ICamApiProject\>\)

Technology of project

```csharp
public static ComWrapper<ICamApiTechnologist> Technologist(this ComWrapper<ICamApiProject> projectCom)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologist](CAMAPI.Technologist.ICamApiTechnologist.md)\>

### <a id="CAMAPI_DotnetHelper_ProjectHelper_ToolsList_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__"></a> ToolsList\(ComWrapper<ICamApiProject\>\)

The list of machining tools used in the project

```csharp
public static ComWrapper<ICamApiMachiningToolsList> ToolsList(this ComWrapper<ICamApiProject> projectCom)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolsList](CAMAPI.ToolsList.ICamApiMachiningToolsList.md)\>

### <a id="CAMAPI_DotnetHelper_ProjectHelper_UnregisterHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__System_String_"></a> UnregisterHandler\(ComWrapper<ICamApiProject\>, string\)

Unsubscribe the handlers of project events registered with the identifier

```csharp
public static void UnregisterHandler(this ComWrapper<ICamApiProject> projectCom, string handlerIdent)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

[Project](CAMAPI.Project.md)

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

Identifier used on subscribing

