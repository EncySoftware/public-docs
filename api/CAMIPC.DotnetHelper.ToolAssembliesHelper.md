# <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper"></a> Class ToolAssembliesHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for tool assemblies over IPC: component libraries, GTC import and tool installation.
Mirrors CAMAPI.DotnetHelper.ToolAssembliesHelper

```csharp
public static class ToolAssembliesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ToolAssembliesHelper](CAMIPC.DotnetHelper.ToolAssembliesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_Adapters_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcMachineToolNode__"></a> Adapters\(ComWrapper<ICamIpcMachineToolNode\>\)

Captions of the adapters of the assembly, from the tool to the magazine

```csharp
public static IReadOnlyList<string> Adapters(this ComWrapper<ICamIpcMachineToolNode> toolCom)
```

#### Parameters

`toolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineToolNode](CAMIPC.ToolAssemblies.ICamIpcMachineToolNode.md)\>

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_AsWithToolAssembly_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperation__"></a> AsWithToolAssembly\(ComWrapper<ICamIpcTechOperation\>\)

The operation seen through its tool assembly; null wrapper when the operation does not support it

```csharp
public static ComWrapper<ICamIpcTechOperationWithToolAssembly> AsWithToolAssembly(this ComWrapper<ICamIpcTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperationWithToolAssembly](CAMIPC.ToolAssemblies.ICamIpcTechOperationWithToolAssembly.md)\>

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_ChangePosition_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcMachineTools__System_Int32_System_Int32_"></a> ChangePosition\(ComWrapper<ICamIpcMachineTools\>, int, int\)

Moves the assembly of the tool to another position of its magazine (an occupied position is allowed)

```csharp
public static void ChangePosition(this ComWrapper<ICamIpcMachineTools> machineToolsCom, int toolNodeID, int position)
```

#### Parameters

`machineToolsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineTools](CAMIPC.ToolAssemblies.ICamIpcMachineTools.md)\>

`toolNodeID` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`position` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_ClearTool_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcTechOperationWithToolAssembly__"></a> ClearTool\(ComWrapper<ICamIpcTechOperationWithToolAssembly\>\)

Clears the tool of the operation; the assembly stays in the magazine

```csharp
public static void ClearTool(this ComWrapper<ICamIpcTechOperationWithToolAssembly> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperationWithToolAssembly](CAMIPC.ToolAssemblies.ICamIpcTechOperationWithToolAssembly.md)\>

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_ComponentCaption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcToolComponent__"></a> ComponentCaption\(ComWrapper<ICamIpcToolComponent\>\)

Evaluated name of the component

```csharp
public static string ComponentCaption(this ComWrapper<ICamIpcToolComponent> componentCom)
```

#### Parameters

`componentCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolComponent](CAMIPC.ToolAssemblies.ICamIpcToolComponent.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_ComponentDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcToolComponent__"></a> ComponentDiameter\(ComWrapper<ICamIpcToolComponent\>\)

Cutting diameter, mm; 0 when the component has no diameter

```csharp
public static double ComponentDiameter(this ComWrapper<ICamIpcToolComponent> componentCom)
```

#### Parameters

`componentCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolComponent](CAMIPC.ToolAssemblies.ICamIpcToolComponent.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_ComponentKind_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcToolComponent__"></a> ComponentKind\(ComWrapper<ICamIpcToolComponent\>\)

Kind of the component

```csharp
public static TCamApiToolComponentKind ComponentKind(this ComWrapper<ICamIpcToolComponent> componentCom)
```

#### Parameters

`componentCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolComponent](CAMIPC.ToolAssemblies.ICamIpcToolComponent.md)\>

#### Returns

 [TCamApiToolComponentKind](CAMAPI.ToolAssemblies.TCamApiToolComponentKind.md)

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_ComponentOverhang_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcToolComponent__"></a> ComponentOverhang\(ComWrapper<ICamIpcToolComponent\>\)

Own overhang of a milling tool, mm, as the simulation takes it; 0 when the component is not a milling tool.
Not the overhang of an installed assembly from the holder face

```csharp
public static double ComponentOverhang(this ComWrapper<ICamIpcToolComponent> componentCom)
```

#### Parameters

`componentCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolComponent](CAMIPC.ToolAssemblies.ICamIpcToolComponent.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_ComponentParameter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcToolComponent__System_String_"></a> ComponentParameter\(ComWrapper<ICamIpcToolComponent\>, string\)

Value of the numeric parameter of the component as the kit stores it. Throws on an unknown key

```csharp
public static double ComponentParameter(this ComWrapper<ICamIpcToolComponent> componentCom, string key)
```

#### Parameters

`componentCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolComponent](CAMIPC.ToolAssemblies.ICamIpcToolComponent.md)\>

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_ComponentParameters_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcToolComponent__"></a> ComponentParameters\(ComWrapper<ICamIpcToolComponent\>\)

Keys of the numeric parameters of the component, the same keys as the MachineKit file API uses

```csharp
public static IReadOnlyList<string> ComponentParameters(this ComWrapper<ICamIpcToolComponent> componentCom)
```

#### Parameters

`componentCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolComponent](CAMIPC.ToolAssemblies.ICamIpcToolComponent.md)\>

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_ComponentPlugCode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcToolComponent__"></a> ComponentPlugCode\(ComWrapper<ICamIpcToolComponent\>\)

Code of the plug connection (CCMS)

```csharp
public static string ComponentPlugCode(this ComWrapper<ICamIpcToolComponent> componentCom)
```

#### Parameters

`componentCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolComponent](CAMIPC.ToolAssemblies.ICamIpcToolComponent.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_ComponentToolType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcToolComponent__"></a> ComponentToolType\(ComWrapper<ICamIpcToolComponent\>\)

Tool type tag; empty for components that are not tools

```csharp
public static string ComponentToolType(this ComWrapper<ICamIpcToolComponent> componentCom)
```

#### Parameters

`componentCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolComponent](CAMIPC.ToolAssemblies.ICamIpcToolComponent.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_ComponentWorkingLength_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcToolComponent__"></a> ComponentWorkingLength\(ComWrapper<ICamIpcToolComponent\>\)

Working length, mm; 0 when the component has no working length

```csharp
public static double ComponentWorkingLength(this ComWrapper<ICamIpcToolComponent> componentCom)
```

#### Parameters

`componentCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolComponent](CAMIPC.ToolAssemblies.ICamIpcToolComponent.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_Components_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcComponentLibrary__"></a> Components\(ComWrapper<ICamIpcComponentLibrary\>\)

Components of the library

```csharp
public static IEnumerable<ComWrapper<ICamIpcToolComponent>> Components(this ComWrapper<ICamIpcComponentLibrary> libraryCom)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcComponentLibrary](CAMIPC.ToolAssemblies.ICamIpcComponentLibrary.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolComponent](CAMIPC.ToolAssemblies.ICamIpcToolComponent.md)\>\>

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_Components_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcGTCImportResult__"></a> Components\(ComWrapper<ICamIpcGTCImportResult\>\)

Components of the package that the library holds

```csharp
public static IReadOnlyList<ComWrapper<ICamIpcToolComponent>> Components(this ComWrapper<ICamIpcGTCImportResult> importCom)
```

#### Parameters

`importCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGTCImportResult](CAMIPC.ToolAssemblies.ICamIpcGTCImportResult.md)\>

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolComponent](CAMIPC.ToolAssemblies.ICamIpcToolComponent.md)\>\>

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_ComponentsFramework_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> ComponentsFramework\(ComWrapper<ICamIpcApplication\>\)

Component libraries and tool assemblies of the application

```csharp
public static ComWrapper<ICamIpcComponentsFramework> ComponentsFramework(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcComponentsFramework](CAMIPC.ToolAssemblies.ICamIpcComponentsFramework.md)\>

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_ComponentsLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcGTCImportResult__"></a> ComponentsLibrary\(ComWrapper<ICamIpcGTCImportResult\>\)

Library created for the package

```csharp
public static ComWrapper<ICamIpcComponentLibrary> ComponentsLibrary(this ComWrapper<ICamIpcGTCImportResult> importCom)
```

#### Parameters

`importCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGTCImportResult](CAMIPC.ToolAssemblies.ICamIpcGTCImportResult.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcComponentLibrary](CAMIPC.ToolAssemblies.ICamIpcComponentLibrary.md)\>

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_CreateLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcComponentsFramework__System_String_"></a> CreateLibrary\(ComWrapper<ICamIpcComponentsFramework\>, string\)

Creates an empty personal library (*.mKit), registers it enabled and returns it loaded

```csharp
public static ComWrapper<ICamIpcComponentLibrary> CreateLibrary(this ComWrapper<ICamIpcComponentsFramework> frameworkCom, string path)
```

#### Parameters

`frameworkCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcComponentsFramework](CAMIPC.ToolAssemblies.ICamIpcComponentsFramework.md)\>

`path` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcComponentLibrary](CAMIPC.ToolAssemblies.ICamIpcComponentLibrary.md)\>

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_CreateNewProjectInToolsMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_Boolean_"></a> CreateNewProjectInToolsMode\(ComWrapper<ICamIpcApplication\>, bool\)

Closes the current project and creates a new one in the given tools mode. Throws when the advanced mode is
asked and the machine of the new project has no kit (the project stays classic)

```csharp
public static void CreateNewProjectInToolsMode(this ComWrapper<ICamIpcApplication> app, bool advancedTools)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

`advancedTools` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_DeleteTool_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcMachineTools__System_Int32_"></a> DeleteTool\(ComWrapper<ICamIpcMachineTools\>, int\)

Deletes the assembly of the tool; operations of the deleted tools are left without a tool

```csharp
public static void DeleteTool(this ComWrapper<ICamIpcMachineTools> machineToolsCom, int toolNodeID)
```

#### Parameters

`machineToolsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineTools](CAMIPC.ToolAssemblies.ICamIpcMachineTools.md)\>

`toolNodeID` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_FindTools_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcMachineTools__System_String_System_Double_System_Double_System_String_"></a> FindTools\(ComWrapper<ICamIpcMachineTools\>, string, double, double, string\)

Tools of the machine kit and of the enabled libraries; 0 diameter - no bound, '' - any

```csharp
public static IReadOnlyList<ComWrapper<ICamIpcToolComponent>> FindTools(this ComWrapper<ICamIpcMachineTools> machineToolsCom, string toolType = "", double diameterMin = 0, double diameterMax = 0, string nameContains = "")
```

#### Parameters

`machineToolsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineTools](CAMIPC.ToolAssemblies.ICamIpcMachineTools.md)\>

`toolType` [string](https://learn.microsoft.com/dotnet/api/system.string)

`diameterMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`diameterMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`nameContains` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolComponent](CAMIPC.ToolAssemblies.ICamIpcToolComponent.md)\>\>

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_FirstFreePosition_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcToolMagazine__"></a> FirstFreePosition\(ComWrapper<ICamIpcToolMagazine\>\)

First free position; -1 when the magazine is full

```csharp
public static int FirstFreePosition(this ComWrapper<ICamIpcToolMagazine> magazineCom)
```

#### Parameters

`magazineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolMagazine](CAMIPC.ToolAssemblies.ICamIpcToolMagazine.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_ImportGTC_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcComponentLibrary__System_String_"></a> ImportGTC\(ComWrapper<ICamIpcComponentLibrary\>, string\)

Imports a GTC package (*.zip) into the library and saves it; returns the components of the package

```csharp
public static IReadOnlyList<ComWrapper<ICamIpcToolComponent>> ImportGTC(this ComWrapper<ICamIpcComponentLibrary> libraryCom, string fileName)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcComponentLibrary](CAMIPC.ToolAssemblies.ICamIpcComponentLibrary.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolComponent](CAMIPC.ToolAssemblies.ICamIpcToolComponent.md)\>\>

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_ImportGTC_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcMachineTools__System_String_System_String_System_String_"></a> ImportGTC\(ComWrapper<ICamIpcMachineTools\>, string, string, string\)

Imports a GTC package (*.zip) into a new library and installs every tool of the package with that library
preferred. Empty library path - next to the package; empty magazine name - the first suitable magazine.
Throws when the package cannot be read or has no components; no library is left then

```csharp
public static ComWrapper<ICamIpcGTCImportResult> ImportGTC(this ComWrapper<ICamIpcMachineTools> machineToolsCom, string packagePath, string libraryPath = "", string magazineName = "")
```

#### Parameters

`machineToolsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineTools](CAMIPC.ToolAssemblies.ICamIpcMachineTools.md)\>

`packagePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`libraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`magazineName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGTCImportResult](CAMIPC.ToolAssemblies.ICamIpcGTCImportResult.md)\>

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_IndexOfPath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcComponentLibraryManager__System_String_"></a> IndexOfPath\(ComWrapper<ICamIpcComponentLibraryManager\>, string\)

Index of the registered library with the given path; -1 when it is not registered

```csharp
public static int IndexOfPath(this ComWrapper<ICamIpcComponentLibraryManager> managerCom, string path)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcComponentLibraryManager](CAMIPC.ToolAssemblies.ICamIpcComponentLibraryManager.md)\>

`path` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_InstallErrors_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcGTCImportResult__"></a> InstallErrors\(ComWrapper<ICamIpcGTCImportResult\>\)

Tools of the package that were not installed, one line per tool: caption and reason

```csharp
public static IReadOnlyList<string> InstallErrors(this ComWrapper<ICamIpcGTCImportResult> importCom)
```

#### Parameters

`importCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGTCImportResult](CAMIPC.ToolAssemblies.ICamIpcGTCImportResult.md)\>

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_InstallTool_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcMachineTools__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcToolComponent__System_String_System_Int32_System_Collections_Generic_IEnumerable_System_String__System_Collections_Generic_IEnumerable_System_String__System_Boolean_"></a> InstallTool\(ComWrapper<ICamIpcMachineTools\>, ComWrapper<ICamIpcToolComponent\>, string, int, IEnumerable<string\>?, IEnumerable<string\>?, bool\)

Builds an assembly for the tool and installs it; returns the node of the installed tool.
Empty magazine name - the first suitable magazine; position -1 - the first free position

```csharp
public static int InstallTool(this ComWrapper<ICamIpcMachineTools> machineToolsCom, ComWrapper<ICamIpcToolComponent> toolCom, string magazineName = "", int position = -1, IEnumerable<string>? preferredAdapters = null, IEnumerable<string>? preferredLibraries = null, bool allowUnknownAdapter = false)
```

#### Parameters

`machineToolsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineTools](CAMIPC.ToolAssemblies.ICamIpcMachineTools.md)\>

`toolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolComponent](CAMIPC.ToolAssemblies.ICamIpcToolComponent.md)\>

`magazineName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`position` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`preferredAdapters` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>?

`preferredLibraries` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>?

`allowUnknownAdapter` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_InstallTool_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcTechOperationWithToolAssembly__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcToolComponent__System_Collections_Generic_IEnumerable_System_String__System_Collections_Generic_IEnumerable_System_String__System_Boolean_"></a> InstallTool\(ComWrapper<ICamIpcTechOperationWithToolAssembly\>, ComWrapper<ICamIpcToolComponent\>, IEnumerable<string\>?, IEnumerable<string\>?, bool\)

Builds an assembly for the tool and puts it in place of the assembly of the operation (Replace);
returns the node of the installed tool

```csharp
public static int InstallTool(this ComWrapper<ICamIpcTechOperationWithToolAssembly> operationCom, ComWrapper<ICamIpcToolComponent> toolCom, IEnumerable<string>? preferredAdapters = null, IEnumerable<string>? preferredLibraries = null, bool allowUnknownAdapter = false)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperationWithToolAssembly](CAMIPC.ToolAssemblies.ICamIpcTechOperationWithToolAssembly.md)\>

`toolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolComponent](CAMIPC.ToolAssemblies.ICamIpcToolComponent.md)\>

`preferredAdapters` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>?

`preferredLibraries` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>?

`allowUnknownAdapter` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_IsComponentLibraryEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcComponentLibraryInfo__"></a> IsComponentLibraryEnabled\(ComWrapper<ICamIpcComponentLibraryInfo\>\)

True when the library takes part in tool search and assembly building

```csharp
public static bool IsComponentLibraryEnabled(this ComWrapper<ICamIpcComponentLibraryInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcComponentLibraryInfo](CAMIPC.ToolAssemblies.ICamIpcComponentLibraryInfo.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_IsUnlimited_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcToolMagazine__"></a> IsUnlimited\(ComWrapper<ICamIpcToolMagazine\>\)

True for a magazine without fixed positions

```csharp
public static bool IsUnlimited(this ComWrapper<ICamIpcToolMagazine> magazineCom)
```

#### Parameters

`magazineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolMagazine](CAMIPC.ToolAssemblies.ICamIpcToolMagazine.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_Libraries_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcComponentLibraryManager__"></a> Libraries\(ComWrapper<ICamIpcComponentLibraryManager\>\)

Registered libraries, without loading them

```csharp
public static IEnumerable<ComWrapper<ICamIpcComponentLibraryInfo>> Libraries(this ComWrapper<ICamIpcComponentLibraryManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcComponentLibraryManager](CAMIPC.ToolAssemblies.ICamIpcComponentLibraryManager.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcComponentLibraryInfo](CAMIPC.ToolAssemblies.ICamIpcComponentLibraryInfo.md)\>\>

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_LibraryManager_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcComponentsFramework__"></a> LibraryManager\(ComWrapper<ICamIpcComponentsFramework\>\)

Registry of component libraries

```csharp
public static ComWrapper<ICamIpcComponentLibraryManager> LibraryManager(this ComWrapper<ICamIpcComponentsFramework> frameworkCom)
```

#### Parameters

`frameworkCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcComponentsFramework](CAMIPC.ToolAssemblies.ICamIpcComponentsFramework.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcComponentLibraryManager](CAMIPC.ToolAssemblies.ICamIpcComponentLibraryManager.md)\>

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_MachineKit_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcMachineTools__"></a> MachineKit\(ComWrapper<ICamIpcMachineTools\>\)

Kit of the machine; null wrapper when the machine has no kit

```csharp
public static ComWrapper<ICamIpcComponentLibrary> MachineKit(this ComWrapper<ICamIpcMachineTools> machineToolsCom)
```

#### Parameters

`machineToolsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineTools](CAMIPC.ToolAssemblies.ICamIpcMachineTools.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcComponentLibrary](CAMIPC.ToolAssemblies.ICamIpcComponentLibrary.md)\>

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_MachineTools_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Project_ICamIpcProject__"></a> MachineTools\(ComWrapper<ICamIpcProject\>\)

Tools installed in the machine magazines of the project; null wrapper in the classic tools mode

```csharp
public static ComWrapper<ICamIpcMachineTools> MachineTools(this ComWrapper<ICamIpcProject> project)
```

#### Parameters

`project` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProject](CAMIPC.Project.ICamIpcProject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineTools](CAMIPC.ToolAssemblies.ICamIpcMachineTools.md)\>

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_Magazines_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcMachineTools__"></a> Magazines\(ComWrapper<ICamIpcMachineTools\>\)

Magazines of the machine

```csharp
public static IEnumerable<ComWrapper<ICamIpcToolMagazine>> Magazines(this ComWrapper<ICamIpcMachineTools> machineToolsCom)
```

#### Parameters

`machineToolsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineTools](CAMIPC.ToolAssemblies.ICamIpcMachineTools.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolMagazine](CAMIPC.ToolAssemblies.ICamIpcToolMagazine.md)\>\>

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_Open_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcComponentLibraryInfo__"></a> Open\(ComWrapper<ICamIpcComponentLibraryInfo\>\)

Loads the library on first access

```csharp
public static ComWrapper<ICamIpcComponentLibrary> Open(this ComWrapper<ICamIpcComponentLibraryInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcComponentLibraryInfo](CAMIPC.ToolAssemblies.ICamIpcComponentLibraryInfo.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcComponentLibrary](CAMIPC.ToolAssemblies.ICamIpcComponentLibrary.md)\>

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_SetComponentLibraryEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcComponentLibraryInfo__System_Boolean_"></a> SetComponentLibraryEnabled\(ComWrapper<ICamIpcComponentLibraryInfo\>, bool\)

Turns the library on or off for tool search and assembly building

```csharp
public static void SetComponentLibraryEnabled(this ComWrapper<ICamIpcComponentLibraryInfo> infoCom, bool enabled)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcComponentLibraryInfo](CAMIPC.ToolAssemblies.ICamIpcComponentLibraryInfo.md)\>

`enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_SetTool_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcTechOperationWithToolAssembly__System_Int32_"></a> SetTool\(ComWrapper<ICamIpcTechOperationWithToolAssembly\>, int\)

Binds the operation to an installed tool node

```csharp
public static void SetTool(this ComWrapper<ICamIpcTechOperationWithToolAssembly> operationCom, int toolNodeID)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperationWithToolAssembly](CAMIPC.ToolAssemblies.ICamIpcTechOperationWithToolAssembly.md)\>

`toolNodeID` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_ToolMagazineCaption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcToolMagazine__"></a> ToolMagazineCaption\(ComWrapper<ICamIpcToolMagazine\>\)

Caption of the magazine

```csharp
public static string ToolMagazineCaption(this ComWrapper<ICamIpcToolMagazine> magazineCom)
```

#### Parameters

`magazineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolMagazine](CAMIPC.ToolAssemblies.ICamIpcToolMagazine.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_ToolMagazineName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcToolMagazine__"></a> ToolMagazineName\(ComWrapper<ICamIpcToolMagazine\>\)

Name of the magazine (identifier of the machine schema node)

```csharp
public static string ToolMagazineName(this ComWrapper<ICamIpcToolMagazine> magazineCom)
```

#### Parameters

`magazineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolMagazine](CAMIPC.ToolAssemblies.ICamIpcToolMagazine.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_ToolNodeCaption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcMachineToolNode__"></a> ToolNodeCaption\(ComWrapper<ICamIpcMachineToolNode\>\)

Evaluated name of the tool component

```csharp
public static string ToolNodeCaption(this ComWrapper<ICamIpcMachineToolNode> toolCom)
```

#### Parameters

`toolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineToolNode](CAMIPC.ToolAssemblies.ICamIpcMachineToolNode.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_ToolNodeComponent_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcMachineToolNode__"></a> ToolNodeComponent\(ComWrapper<ICamIpcMachineToolNode\>\)

Component of the tool in the project kit

```csharp
public static ComWrapper<ICamIpcToolComponent> ToolNodeComponent(this ComWrapper<ICamIpcMachineToolNode> toolCom)
```

#### Parameters

`toolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineToolNode](CAMIPC.ToolAssemblies.ICamIpcMachineToolNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolComponent](CAMIPC.ToolAssemblies.ICamIpcToolComponent.md)\>

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_ToolNodeMagazineName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcMachineToolNode__"></a> ToolNodeMagazineName\(ComWrapper<ICamIpcMachineToolNode\>\)

Name of the magazine of the tool

```csharp
public static string ToolNodeMagazineName(this ComWrapper<ICamIpcMachineToolNode> toolCom)
```

#### Parameters

`toolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineToolNode](CAMIPC.ToolAssemblies.ICamIpcMachineToolNode.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_ToolNodePosition_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcMachineToolNode__"></a> ToolNodePosition\(ComWrapper<ICamIpcMachineToolNode\>\)

Position of the assembly in the magazine

```csharp
public static int ToolNodePosition(this ComWrapper<ICamIpcMachineToolNode> toolCom)
```

#### Parameters

`toolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineToolNode](CAMIPC.ToolAssemblies.ICamIpcMachineToolNode.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_ToolOperations_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcMachineTools__System_Int32_"></a> ToolOperations\(ComWrapper<ICamIpcMachineTools\>, int\)

Identifiers of the operations that use the tool node

```csharp
public static IReadOnlyList<string> ToolOperations(this ComWrapper<ICamIpcMachineTools> machineToolsCom, int toolNodeID)
```

#### Parameters

`machineToolsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineTools](CAMIPC.ToolAssemblies.ICamIpcMachineTools.md)\>

`toolNodeID` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_Tools_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcToolMagazine__"></a> Tools\(ComWrapper<ICamIpcToolMagazine\>\)

Tools installed in the magazine, in the order of positions

```csharp
public static IEnumerable<ComWrapper<ICamIpcMachineToolNode>> Tools(this ComWrapper<ICamIpcToolMagazine> magazineCom)
```

#### Parameters

`magazineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcToolMagazine](CAMIPC.ToolAssemblies.ICamIpcToolMagazine.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineToolNode](CAMIPC.ToolAssemblies.ICamIpcMachineToolNode.md)\>\>

### <a id="CAMIPC_DotnetHelper_ToolAssembliesHelper_Tools_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ToolAssemblies_ICamIpcGTCImportResult__"></a> Tools\(ComWrapper<ICamIpcGTCImportResult\>\)

Installed tools, in the order of the package

```csharp
public static IEnumerable<ComWrapper<ICamIpcMachineToolNode>> Tools(this ComWrapper<ICamIpcGTCImportResult> importCom)
```

#### Parameters

`importCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGTCImportResult](CAMIPC.ToolAssemblies.ICamIpcGTCImportResult.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineToolNode](CAMIPC.ToolAssemblies.ICamIpcMachineToolNode.md)\>\>

