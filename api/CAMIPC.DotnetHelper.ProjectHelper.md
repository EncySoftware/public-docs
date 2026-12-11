# <a id="CAMIPC_DotnetHelper_ProjectHelper"></a> Class ProjectHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcProject](CAMIPC.Project.ICamIpcProject.md)

```csharp
public static class ProjectHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ProjectHelper](CAMIPC.DotnetHelper.ProjectHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ProjectHelper_FeatureFinder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Project_ICamIpcProject__"></a> FeatureFinder\(ComWrapper<ICamIpcProject\>\)

Feature finder — provides access to recognized features of the current project

```csharp
public static ComWrapper<ICamIpcFeatureFinder> FeatureFinder(this ComWrapper<ICamIpcProject> project)
```

#### Parameters

`project` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProject](CAMIPC.Project.ICamIpcProject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFeatureFinder](CAMIPC.FeatureFinder.ICamIpcFeatureFinder.md)\>

### <a id="CAMIPC_DotnetHelper_ProjectHelper_FilePath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Project_ICamIpcProject__"></a> FilePath\(ComWrapper<ICamIpcProject\>\)

Path to the project file — the file the user opened. A project on an external source
(network path, removable drive, cloud folder) is copied to a temp folder and saved back
to the source, but the path reported here stays the source one

```csharp
public static string FilePath(this ComWrapper<ICamIpcProject> project)
```

#### Parameters

`project` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProject](CAMIPC.Project.ICamIpcProject.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ProjectHelper_GenerateNCProgram_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Project_ICamIpcProject__System_String_System_String_System_String_System_String_"></a> GenerateNCProgram\(ComWrapper<ICamIpcProject\>, string, string, string, string\)

Generate NC program (postprocessing) the same way the postprocessing window does:
CLData covers the operations included in the NC program, operations excluded from it are skipped.
Post type is detected from postProcessorFilePath extension (.dll = dotnet, else sppx)

```csharp
public static void GenerateNCProgram(this ComWrapper<ICamIpcProject> project, string postProcessorFilePath, string outputFolder, string ncFileName, string settingsXml)
```

#### Parameters

`project` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProject](CAMIPC.Project.ICamIpcProject.md)\>

`postProcessorFilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`outputFolder` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ncFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`settingsXml` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ProjectHelper_GeomImporter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Project_ICamIpcProject__"></a> GeomImporter\(ComWrapper<ICamIpcProject\>\)

Geometrical files importer

```csharp
public static ComWrapper<ICamIpcGeometryImporter> GeomImporter(this ComWrapper<ICamIpcProject> project)
```

#### Parameters

`project` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProject](CAMIPC.Project.ICamIpcProject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryImporter](CAMIPC.GeomImporter.ICamIpcGeometryImporter.md)\>

### <a id="CAMIPC_DotnetHelper_ProjectHelper_GeomModel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Project_ICamIpcProject__"></a> GeomModel\(ComWrapper<ICamIpcProject\>\)

Geometrical model

```csharp
public static ComWrapper<ICamIpcGeometryModel> GeomModel(this ComWrapper<ICamIpcProject> project)
```

#### Parameters

`project` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProject](CAMIPC.Project.ICamIpcProject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryModel](CAMIPC.GeomModel.ICamIpcGeometryModel.md)\>

### <a id="CAMIPC_DotnetHelper_ProjectHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Project_ICamIpcProject__"></a> Id\(ComWrapper<ICamIpcProject\>\)

Unique identifier of project

```csharp
public static string Id(this ComWrapper<ICamIpcProject> project)
```

#### Parameters

`project` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProject](CAMIPC.Project.ICamIpcProject.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ProjectHelper_IsModified_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Project_ICamIpcProject__"></a> IsModified\(ComWrapper<ICamIpcProject\>\)

True if the project has unsaved changes (live check, same condition that triggers the save prompt)

```csharp
public static bool IsModified(this ComWrapper<ICamIpcProject> project)
```

#### Parameters

`project` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProject](CAMIPC.Project.ICamIpcProject.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ProjectHelper_LoadMachineFromXmlProp_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Project_ICamIpcProject__"></a> LoadMachineFromXmlProp\(ComWrapper<ICamIpcProject\>\)

Rebuild the project machine from its current XML properties — the apply step for edits
made through Machine.XMLProp. Also rebuilds the state derived from the machine.

```csharp
public static void LoadMachineFromXmlProp(this ComWrapper<ICamIpcProject> project)
```

#### Parameters

`project` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProject](CAMIPC.Project.ICamIpcProject.md)\>

### <a id="CAMIPC_DotnetHelper_ProjectHelper_Machine_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Project_ICamIpcProject__"></a> Machine\(ComWrapper<ICamIpcProject\>\)

Machine of the project — kinematics, axes, tool and workpiece connectors

```csharp
public static ComWrapper<ICamIpcMachine> Machine(this ComWrapper<ICamIpcProject> project)
```

#### Parameters

`project` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProject](CAMIPC.Project.ICamIpcProject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachine](CAMIPC.Machine.ICamIpcMachine.md)\>

### <a id="CAMIPC_DotnetHelper_ProjectHelper_NCMaker_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Project_ICamIpcProject__"></a> NCMaker\(ComWrapper<ICamIpcProject\>\)

NC maker of project

```csharp
public static ComWrapper<ICamIpcNCMaker> NCMaker(this ComWrapper<ICamIpcProject> project)
```

#### Parameters

`project` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProject](CAMIPC.Project.ICamIpcProject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNCMaker](CAMIPC.NCMaker.ICamIpcNCMaker.md)\>

### <a id="CAMIPC_DotnetHelper_ProjectHelper_PLMConnectionId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Project_ICamIpcProject__"></a> PLMConnectionId\(ComWrapper<ICamIpcProject\>\)

Identifier of the PLM connection the project came from; Guid.Empty when there is no
PLM origin.

```csharp
public static Guid PLMConnectionId(this ComWrapper<ICamIpcProject> project)
```

#### Parameters

`project` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProject](CAMIPC.Project.ICamIpcProject.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMIPC_DotnetHelper_ProjectHelper_PLMItemId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Project_ICamIpcProject__"></a> PLMItemId\(ComWrapper<ICamIpcProject\>\)

Identifier of the project inside the PLM system it was loaded from; empty string when
the project has no PLM origin. Use PLMConnectionId to tell which PLM system it belongs to.

```csharp
public static string PLMItemId(this ComWrapper<ICamIpcProject> project)
```

#### Parameters

`project` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProject](CAMIPC.Project.ICamIpcProject.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ProjectHelper_RegisterHandler_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Project_ICamIpcProject__System_String_CAMIPC_EventHandler_ICamIpcEventHandler_CAMIPC_EventHandler_ICamIpcEventListener_"></a> RegisterHandler\(ComWrapper<ICamIpcProject\>, string, ICamIpcEventHandler, ICamIpcEventListener\)

Register handler for events from CAM project

```csharp
public static void RegisterHandler(this ComWrapper<ICamIpcProject> project, string handlerIdent, ICamIpcEventHandler handler, ICamIpcEventListener listener)
```

#### Parameters

`project` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProject](CAMIPC.Project.ICamIpcProject.md)\>

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`handler` [ICamIpcEventHandler](CAMIPC.EventHandler.ICamIpcEventHandler.md)

`listener` [ICamIpcEventListener](CAMIPC.EventHandler.ICamIpcEventListener.md)

### <a id="CAMIPC_DotnetHelper_ProjectHelper_SaveCLDataInfo_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Project_ICamIpcProject__System_String_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperationIterator__"></a> SaveCLDataInfo\(ComWrapper<ICamIpcProject\>, string, ComWrapper<ICamIpcTechOperationIterator\>?\)

Create new file with CLData over the given operations and get information about it.
The result is what NCMaker.GenerateNC takes. The file must have the inpcld extension

```csharp
public static ComWrapper<ICamIpcNCMakerCLDataInfo> SaveCLDataInfo(this ComWrapper<ICamIpcProject> project, string outputFileName, ComWrapper<ICamIpcTechOperationIterator>? operationsIteratorCom = null)
```

#### Parameters

`project` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProject](CAMIPC.Project.ICamIpcProject.md)\>

`outputFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`operationsIteratorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperationIterator](CAMIPC.TechOperation.ICamIpcTechOperationIterator.md)\>?

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNCMakerCLDataInfo](CAMIPC.NCMaker.ICamIpcNCMakerCLDataInfo.md)\>

### <a id="CAMIPC_DotnetHelper_ProjectHelper_SetMachine_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Project_ICamIpcProject__System_Guid_System_String_System_String_"></a> SetMachine\(ComWrapper<ICamIpcProject\>, Guid, string, string\)

Set machine for the project by guid, file path and type name

```csharp
public static void SetMachine(this ComWrapper<ICamIpcProject> project, Guid guid, string filePath, string typeName)
```

#### Parameters

`project` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProject](CAMIPC.Project.ICamIpcProject.md)\>

`guid` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

`filePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`typeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ProjectHelper_Simulator_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Project_ICamIpcProject__"></a> Simulator\(ComWrapper<ICamIpcProject\>\)

Manager of simulation of the project

```csharp
public static ComWrapper<ICamIpcSimulator> Simulator(this ComWrapper<ICamIpcProject> project)
```

#### Parameters

`project` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProject](CAMIPC.Project.ICamIpcProject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSimulator](CAMIPC.Simulator.ICamIpcSimulator.md)\>

### <a id="CAMIPC_DotnetHelper_ProjectHelper_Snapshots_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Project_ICamIpcProject__"></a> Snapshots\(ComWrapper<ICamIpcProject\>\)

List of snapshots

```csharp
public static ComWrapper<IListCamIpcSnapshot> Snapshots(this ComWrapper<ICamIpcProject> project)
```

#### Parameters

`project` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProject](CAMIPC.Project.ICamIpcProject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IListCamIpcSnapshot](CAMIPC.Snapshot.IListCamIpcSnapshot.md)\>

### <a id="CAMIPC_DotnetHelper_ProjectHelper_Technologist_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Project_ICamIpcProject__"></a> Technologist\(ComWrapper<ICamIpcProject\>\)

Technology of project

```csharp
public static ComWrapper<ICamIpcTechnologist> Technologist(this ComWrapper<ICamIpcProject> project)
```

#### Parameters

`project` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProject](CAMIPC.Project.ICamIpcProject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechnologist](CAMIPC.Technologist.ICamIpcTechnologist.md)\>

### <a id="CAMIPC_DotnetHelper_ProjectHelper_UnregisterHandler_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Project_ICamIpcProject__System_String_"></a> UnregisterHandler\(ComWrapper<ICamIpcProject\>, string\)

Unregister handler for events from CAM project

```csharp
public static void UnregisterHandler(this ComWrapper<ICamIpcProject> project, string handlerIdent)
```

#### Parameters

`project` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProject](CAMIPC.Project.ICamIpcProject.md)\>

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

