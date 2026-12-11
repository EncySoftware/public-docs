# <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper"></a> Class ToolAssembliesHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for tool assemblies: component libraries, GTC import and tool installation

```csharp
public static class ToolAssembliesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ToolAssembliesHelper](CAMAPI.DotnetHelper.ToolAssembliesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_Adapters_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiMachineToolNode__"></a> Adapters\(ComWrapper<ICamApiMachineToolNode\>\)

Captions of the adapters of the assembly, from the tool to the magazine

```csharp
public static IReadOnlyList<string> Adapters(this ComWrapper<ICamApiMachineToolNode> toolCom)
```

#### Parameters

`toolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineToolNode](CAMAPI.ToolAssemblies.ICamApiMachineToolNode.md)\>

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_AsWithToolAssembly_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechOperation_ICamApiTechOperation__"></a> AsWithToolAssembly\(ComWrapper<ICamApiTechOperation\>\)

The operation seen through its tool assembly; null wrapper when the operation does not support it

```csharp
public static ComWrapper<ICamApiTechOperationWithToolAssembly> AsWithToolAssembly(this ComWrapper<ICamApiTechOperation> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperationWithToolAssembly](CAMAPI.ToolAssemblies.ICamApiTechOperationWithToolAssembly.md)\>

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_ChangePosition_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiMachineTools__System_Int32_System_Int32_"></a> ChangePosition\(ComWrapper<ICamApiMachineTools\>, int, int\)

Moves the assembly of the tool to another position of its magazine (an occupied position is allowed)

```csharp
public static void ChangePosition(this ComWrapper<ICamApiMachineTools> machineToolsCom, int toolNodeID, int position)
```

#### Parameters

`machineToolsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineTools](CAMAPI.ToolAssemblies.ICamApiMachineTools.md)\>

`toolNodeID` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`position` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_ClearTool_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiTechOperationWithToolAssembly__"></a> ClearTool\(ComWrapper<ICamApiTechOperationWithToolAssembly\>\)

Clears the tool of the operation; the assembly stays in the magazine

```csharp
public static void ClearTool(this ComWrapper<ICamApiTechOperationWithToolAssembly> operationCom)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperationWithToolAssembly](CAMAPI.ToolAssemblies.ICamApiTechOperationWithToolAssembly.md)\>

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_ComponentCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiToolComponent__"></a> ComponentCaption\(ComWrapper<ICamApiToolComponent\>\)

Evaluated name of the component

```csharp
public static string ComponentCaption(this ComWrapper<ICamApiToolComponent> componentCom)
```

#### Parameters

`componentCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiToolComponent](CAMAPI.ToolAssemblies.ICamApiToolComponent.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_ComponentDiameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiToolComponent__"></a> ComponentDiameter\(ComWrapper<ICamApiToolComponent\>\)

Cutting diameter, mm; 0 when the component has no diameter

```csharp
public static double ComponentDiameter(this ComWrapper<ICamApiToolComponent> componentCom)
```

#### Parameters

`componentCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiToolComponent](CAMAPI.ToolAssemblies.ICamApiToolComponent.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_ComponentKind_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiToolComponent__"></a> ComponentKind\(ComWrapper<ICamApiToolComponent\>\)

Kind of the component

```csharp
public static TCamApiToolComponentKind ComponentKind(this ComWrapper<ICamApiToolComponent> componentCom)
```

#### Parameters

`componentCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiToolComponent](CAMAPI.ToolAssemblies.ICamApiToolComponent.md)\>

#### Returns

 [TCamApiToolComponentKind](CAMAPI.ToolAssemblies.TCamApiToolComponentKind.md)

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_ComponentOverhang_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiToolComponent__"></a> ComponentOverhang\(ComWrapper<ICamApiToolComponent\>\)

Own overhang of a milling tool, mm, as the simulation takes it; 0 when the component is not a milling tool.
Not the overhang of an installed assembly from the holder face

```csharp
public static double ComponentOverhang(this ComWrapper<ICamApiToolComponent> componentCom)
```

#### Parameters

`componentCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiToolComponent](CAMAPI.ToolAssemblies.ICamApiToolComponent.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_ComponentParameter_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiToolComponent__System_String_"></a> ComponentParameter\(ComWrapper<ICamApiToolComponent\>, string\)

Value of the numeric parameter of the component as the kit stores it. Throws on an unknown key

```csharp
public static double ComponentParameter(this ComWrapper<ICamApiToolComponent> componentCom, string key)
```

#### Parameters

`componentCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiToolComponent](CAMAPI.ToolAssemblies.ICamApiToolComponent.md)\>

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_ComponentParameters_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiToolComponent__"></a> ComponentParameters\(ComWrapper<ICamApiToolComponent\>\)

Keys of the numeric parameters of the component, the same keys as the MachineKit file API uses

```csharp
public static IReadOnlyList<string> ComponentParameters(this ComWrapper<ICamApiToolComponent> componentCom)
```

#### Parameters

`componentCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiToolComponent](CAMAPI.ToolAssemblies.ICamApiToolComponent.md)\>

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_ComponentPlugCode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiToolComponent__"></a> ComponentPlugCode\(ComWrapper<ICamApiToolComponent\>\)

Code of the plug connection (CCMS)

```csharp
public static string ComponentPlugCode(this ComWrapper<ICamApiToolComponent> componentCom)
```

#### Parameters

`componentCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiToolComponent](CAMAPI.ToolAssemblies.ICamApiToolComponent.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_ComponentToolType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiToolComponent__"></a> ComponentToolType\(ComWrapper<ICamApiToolComponent\>\)

Tool type tag; empty for components that are not tools

```csharp
public static string ComponentToolType(this ComWrapper<ICamApiToolComponent> componentCom)
```

#### Parameters

`componentCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiToolComponent](CAMAPI.ToolAssemblies.ICamApiToolComponent.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_ComponentWorkingLength_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiToolComponent__"></a> ComponentWorkingLength\(ComWrapper<ICamApiToolComponent\>\)

Working length, mm; 0 when the component has no working length

```csharp
public static double ComponentWorkingLength(this ComWrapper<ICamApiToolComponent> componentCom)
```

#### Parameters

`componentCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiToolComponent](CAMAPI.ToolAssemblies.ICamApiToolComponent.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_Components_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiComponentLibrary__"></a> Components\(ComWrapper<ICamApiComponentLibrary\>\)

Components of the library

```csharp
public static IEnumerable<ComWrapper<ICamApiToolComponent>> Components(this ComWrapper<ICamApiComponentLibrary> libraryCom)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiComponentLibrary](CAMAPI.ToolAssemblies.ICamApiComponentLibrary.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiToolComponent](CAMAPI.ToolAssemblies.ICamApiToolComponent.md)\>\>

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_Components_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiGTCImportResult__"></a> Components\(ComWrapper<ICamApiGTCImportResult\>\)

Components of the package that the library holds

```csharp
public static IReadOnlyList<ComWrapper<ICamApiToolComponent>> Components(this ComWrapper<ICamApiGTCImportResult> importCom)
```

#### Parameters

`importCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGTCImportResult](CAMAPI.ToolAssemblies.ICamApiGTCImportResult.md)\>

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiToolComponent](CAMAPI.ToolAssemblies.ICamApiToolComponent.md)\>\>

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_ComponentsFramework_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> ComponentsFramework\(ComWrapper<ICamApiApplication\>\)

Component libraries and tool assemblies of the application

```csharp
public static ComWrapper<ICamApiComponentsFramework> ComponentsFramework(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiComponentsFramework](CAMAPI.ToolAssemblies.ICamApiComponentsFramework.md)\>

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_ComponentsLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiGTCImportResult__"></a> ComponentsLibrary\(ComWrapper<ICamApiGTCImportResult\>\)

Library created for the package

```csharp
public static ComWrapper<ICamApiComponentLibrary> ComponentsLibrary(this ComWrapper<ICamApiGTCImportResult> importCom)
```

#### Parameters

`importCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGTCImportResult](CAMAPI.ToolAssemblies.ICamApiGTCImportResult.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiComponentLibrary](CAMAPI.ToolAssemblies.ICamApiComponentLibrary.md)\>

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_CreateLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiComponentsFramework__System_String_"></a> CreateLibrary\(ComWrapper<ICamApiComponentsFramework\>, string\)

Creates an empty personal library (*.mKit), registers it enabled and returns it loaded

```csharp
public static ComWrapper<ICamApiComponentLibrary> CreateLibrary(this ComWrapper<ICamApiComponentsFramework> frameworkCom, string path)
```

#### Parameters

`frameworkCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiComponentsFramework](CAMAPI.ToolAssemblies.ICamApiComponentsFramework.md)\>

`path` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiComponentLibrary](CAMAPI.ToolAssemblies.ICamApiComponentLibrary.md)\>

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_CreateNewProjectInToolsMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__System_Boolean_"></a> CreateNewProjectInToolsMode\(ComWrapper<ICamApiApplication\>, bool\)

Closes the current project and creates a new one in the given tools mode. Throws when the advanced mode is
asked and the machine of the new project has no kit (the project stays classic)

```csharp
public static void CreateNewProjectInToolsMode(this ComWrapper<ICamApiApplication> appCom, bool advancedTools)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

`advancedTools` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_DeleteTool_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiMachineTools__System_Int32_"></a> DeleteTool\(ComWrapper<ICamApiMachineTools\>, int\)

Deletes the assembly of the tool; operations of the deleted tools are left without a tool

```csharp
public static void DeleteTool(this ComWrapper<ICamApiMachineTools> machineToolsCom, int toolNodeID)
```

#### Parameters

`machineToolsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineTools](CAMAPI.ToolAssemblies.ICamApiMachineTools.md)\>

`toolNodeID` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_FindTools_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiMachineTools__System_String_System_Double_System_Double_System_String_"></a> FindTools\(ComWrapper<ICamApiMachineTools\>, string, double, double, string\)

Tools of the machine kit and of the enabled libraries; 0 diameter - no bound, '' - any

```csharp
public static IReadOnlyList<ComWrapper<ICamApiToolComponent>> FindTools(this ComWrapper<ICamApiMachineTools> machineToolsCom, string toolType = "", double diameterMin = 0, double diameterMax = 0, string nameContains = "")
```

#### Parameters

`machineToolsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineTools](CAMAPI.ToolAssemblies.ICamApiMachineTools.md)\>

`toolType` [string](https://learn.microsoft.com/dotnet/api/system.string)

`diameterMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`diameterMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`nameContains` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiToolComponent](CAMAPI.ToolAssemblies.ICamApiToolComponent.md)\>\>

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_FirstFreePosition_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiToolMagazine__"></a> FirstFreePosition\(ComWrapper<ICamApiToolMagazine\>\)

First free position; -1 when the magazine is full

```csharp
public static int FirstFreePosition(this ComWrapper<ICamApiToolMagazine> magazineCom)
```

#### Parameters

`magazineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiToolMagazine](CAMAPI.ToolAssemblies.ICamApiToolMagazine.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_ImportGTC_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiComponentLibrary__System_String_"></a> ImportGTC\(ComWrapper<ICamApiComponentLibrary\>, string\)

Imports a GTC package (*.zip) into the library and saves it; returns the components of the package

```csharp
public static IReadOnlyList<ComWrapper<ICamApiToolComponent>> ImportGTC(this ComWrapper<ICamApiComponentLibrary> libraryCom, string fileName)
```

#### Parameters

`libraryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiComponentLibrary](CAMAPI.ToolAssemblies.ICamApiComponentLibrary.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiToolComponent](CAMAPI.ToolAssemblies.ICamApiToolComponent.md)\>\>

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_ImportGTC_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiMachineTools__System_String_System_String_System_String_"></a> ImportGTC\(ComWrapper<ICamApiMachineTools\>, string, string, string\)

Imports a GTC package (*.zip) into a new library and installs every tool of the package with that library
preferred. Empty library path - next to the package; empty magazine name - the first suitable magazine.
Throws when the package cannot be read or has no components; no library is left then

```csharp
public static ComWrapper<ICamApiGTCImportResult> ImportGTC(this ComWrapper<ICamApiMachineTools> machineToolsCom, string packagePath, string libraryPath = "", string magazineName = "")
```

#### Parameters

`machineToolsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineTools](CAMAPI.ToolAssemblies.ICamApiMachineTools.md)\>

`packagePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`libraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`magazineName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGTCImportResult](CAMAPI.ToolAssemblies.ICamApiGTCImportResult.md)\>

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_IndexOfPath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiComponentLibraryManager__System_String_"></a> IndexOfPath\(ComWrapper<ICamApiComponentLibraryManager\>, string\)

Index of the registered library with the given path; -1 when it is not registered

```csharp
public static int IndexOfPath(this ComWrapper<ICamApiComponentLibraryManager> managerCom, string path)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiComponentLibraryManager](CAMAPI.ToolAssemblies.ICamApiComponentLibraryManager.md)\>

`path` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_InstallErrors_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiGTCImportResult__"></a> InstallErrors\(ComWrapper<ICamApiGTCImportResult\>\)

Tools of the package that were not installed, one line per tool: caption and reason

```csharp
public static IReadOnlyList<string> InstallErrors(this ComWrapper<ICamApiGTCImportResult> importCom)
```

#### Parameters

`importCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGTCImportResult](CAMAPI.ToolAssemblies.ICamApiGTCImportResult.md)\>

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_InstallTool_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiMachineTools__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiToolComponent__System_String_System_Int32_System_Collections_Generic_IEnumerable_System_String__System_Collections_Generic_IEnumerable_System_String__System_Boolean_"></a> InstallTool\(ComWrapper<ICamApiMachineTools\>, ComWrapper<ICamApiToolComponent\>, string, int, IEnumerable<string\>?, IEnumerable<string\>?, bool\)

Builds an assembly for the tool and installs it; returns the node of the installed tool.
Empty magazine name - the first suitable magazine; position -1 - the first free position

```csharp
public static int InstallTool(this ComWrapper<ICamApiMachineTools> machineToolsCom, ComWrapper<ICamApiToolComponent> toolCom, string magazineName = "", int position = -1, IEnumerable<string>? preferredAdapters = null, IEnumerable<string>? preferredLibraries = null, bool allowUnknownAdapter = false)
```

#### Parameters

`machineToolsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineTools](CAMAPI.ToolAssemblies.ICamApiMachineTools.md)\>

`toolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiToolComponent](CAMAPI.ToolAssemblies.ICamApiToolComponent.md)\>

`magazineName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`position` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`preferredAdapters` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>?

`preferredLibraries` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>?

`allowUnknownAdapter` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_InstallTool_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiTechOperationWithToolAssembly__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiToolComponent__System_Collections_Generic_IEnumerable_System_String__System_Collections_Generic_IEnumerable_System_String__System_Boolean_"></a> InstallTool\(ComWrapper<ICamApiTechOperationWithToolAssembly\>, ComWrapper<ICamApiToolComponent\>, IEnumerable<string\>?, IEnumerable<string\>?, bool\)

Builds an assembly for the tool and puts it in place of the assembly of the operation (Replace);
returns the node of the installed tool

```csharp
public static int InstallTool(this ComWrapper<ICamApiTechOperationWithToolAssembly> operationCom, ComWrapper<ICamApiToolComponent> toolCom, IEnumerable<string>? preferredAdapters = null, IEnumerable<string>? preferredLibraries = null, bool allowUnknownAdapter = false)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperationWithToolAssembly](CAMAPI.ToolAssemblies.ICamApiTechOperationWithToolAssembly.md)\>

`toolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiToolComponent](CAMAPI.ToolAssemblies.ICamApiToolComponent.md)\>

`preferredAdapters` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>?

`preferredLibraries` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>?

`allowUnknownAdapter` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_IsComponentLibraryEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiComponentLibraryInfo__"></a> IsComponentLibraryEnabled\(ComWrapper<ICamApiComponentLibraryInfo\>\)

True when the library takes part in tool search and assembly building

```csharp
public static bool IsComponentLibraryEnabled(this ComWrapper<ICamApiComponentLibraryInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiComponentLibraryInfo](CAMAPI.ToolAssemblies.ICamApiComponentLibraryInfo.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_IsUnlimited_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiToolMagazine__"></a> IsUnlimited\(ComWrapper<ICamApiToolMagazine\>\)

True for a magazine without fixed positions

```csharp
public static bool IsUnlimited(this ComWrapper<ICamApiToolMagazine> magazineCom)
```

#### Parameters

`magazineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiToolMagazine](CAMAPI.ToolAssemblies.ICamApiToolMagazine.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_Libraries_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiComponentLibraryManager__"></a> Libraries\(ComWrapper<ICamApiComponentLibraryManager\>\)

Registered libraries, without loading them

```csharp
public static IEnumerable<ComWrapper<ICamApiComponentLibraryInfo>> Libraries(this ComWrapper<ICamApiComponentLibraryManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiComponentLibraryManager](CAMAPI.ToolAssemblies.ICamApiComponentLibraryManager.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiComponentLibraryInfo](CAMAPI.ToolAssemblies.ICamApiComponentLibraryInfo.md)\>\>

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_LibraryManager_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiComponentsFramework__"></a> LibraryManager\(ComWrapper<ICamApiComponentsFramework\>\)

Registry of component libraries

```csharp
public static ComWrapper<ICamApiComponentLibraryManager> LibraryManager(this ComWrapper<ICamApiComponentsFramework> frameworkCom)
```

#### Parameters

`frameworkCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiComponentsFramework](CAMAPI.ToolAssemblies.ICamApiComponentsFramework.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiComponentLibraryManager](CAMAPI.ToolAssemblies.ICamApiComponentLibraryManager.md)\>

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_MachineKit_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiMachineTools__"></a> MachineKit\(ComWrapper<ICamApiMachineTools\>\)

Kit of the machine; null wrapper when the machine has no kit

```csharp
public static ComWrapper<ICamApiComponentLibrary> MachineKit(this ComWrapper<ICamApiMachineTools> machineToolsCom)
```

#### Parameters

`machineToolsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineTools](CAMAPI.ToolAssemblies.ICamApiMachineTools.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiComponentLibrary](CAMAPI.ToolAssemblies.ICamApiComponentLibrary.md)\>

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_MachineTools_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Project_ICamApiProject__"></a> MachineTools\(ComWrapper<ICamApiProject\>\)

Tools installed in the machine magazines of the project; null wrapper in the classic tools mode

```csharp
public static ComWrapper<ICamApiMachineTools> MachineTools(this ComWrapper<ICamApiProject> projectCom)
```

#### Parameters

`projectCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineTools](CAMAPI.ToolAssemblies.ICamApiMachineTools.md)\>

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_Magazines_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiMachineTools__"></a> Magazines\(ComWrapper<ICamApiMachineTools\>\)

Magazines of the machine

```csharp
public static IEnumerable<ComWrapper<ICamApiToolMagazine>> Magazines(this ComWrapper<ICamApiMachineTools> machineToolsCom)
```

#### Parameters

`machineToolsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineTools](CAMAPI.ToolAssemblies.ICamApiMachineTools.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiToolMagazine](CAMAPI.ToolAssemblies.ICamApiToolMagazine.md)\>\>

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_Open_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiComponentLibraryInfo__"></a> Open\(ComWrapper<ICamApiComponentLibraryInfo\>\)

Loads the library on first access

```csharp
public static ComWrapper<ICamApiComponentLibrary> Open(this ComWrapper<ICamApiComponentLibraryInfo> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiComponentLibraryInfo](CAMAPI.ToolAssemblies.ICamApiComponentLibraryInfo.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiComponentLibrary](CAMAPI.ToolAssemblies.ICamApiComponentLibrary.md)\>

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_SetComponentLibraryEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiComponentLibraryInfo__System_Boolean_"></a> SetComponentLibraryEnabled\(ComWrapper<ICamApiComponentLibraryInfo\>, bool\)

Turns the library on or off for tool search and assembly building

```csharp
public static void SetComponentLibraryEnabled(this ComWrapper<ICamApiComponentLibraryInfo> infoCom, bool enabled)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiComponentLibraryInfo](CAMAPI.ToolAssemblies.ICamApiComponentLibraryInfo.md)\>

`enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_SetTool_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiTechOperationWithToolAssembly__System_Int32_"></a> SetTool\(ComWrapper<ICamApiTechOperationWithToolAssembly\>, int\)

Binds the operation to an installed tool node

```csharp
public static void SetTool(this ComWrapper<ICamApiTechOperationWithToolAssembly> operationCom, int toolNodeID)
```

#### Parameters

`operationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperationWithToolAssembly](CAMAPI.ToolAssemblies.ICamApiTechOperationWithToolAssembly.md)\>

`toolNodeID` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_ToolMagazineCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiToolMagazine__"></a> ToolMagazineCaption\(ComWrapper<ICamApiToolMagazine\>\)

Caption of the magazine

```csharp
public static string ToolMagazineCaption(this ComWrapper<ICamApiToolMagazine> magazineCom)
```

#### Parameters

`magazineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiToolMagazine](CAMAPI.ToolAssemblies.ICamApiToolMagazine.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_ToolMagazineName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiToolMagazine__"></a> ToolMagazineName\(ComWrapper<ICamApiToolMagazine\>\)

Name of the magazine (identifier of the machine schema node)

```csharp
public static string ToolMagazineName(this ComWrapper<ICamApiToolMagazine> magazineCom)
```

#### Parameters

`magazineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiToolMagazine](CAMAPI.ToolAssemblies.ICamApiToolMagazine.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_ToolNodeCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiMachineToolNode__"></a> ToolNodeCaption\(ComWrapper<ICamApiMachineToolNode\>\)

Evaluated name of the tool component

```csharp
public static string ToolNodeCaption(this ComWrapper<ICamApiMachineToolNode> toolCom)
```

#### Parameters

`toolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineToolNode](CAMAPI.ToolAssemblies.ICamApiMachineToolNode.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_ToolNodeComponent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiMachineToolNode__"></a> ToolNodeComponent\(ComWrapper<ICamApiMachineToolNode\>\)

Component of the tool in the project kit

```csharp
public static ComWrapper<ICamApiToolComponent> ToolNodeComponent(this ComWrapper<ICamApiMachineToolNode> toolCom)
```

#### Parameters

`toolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineToolNode](CAMAPI.ToolAssemblies.ICamApiMachineToolNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiToolComponent](CAMAPI.ToolAssemblies.ICamApiToolComponent.md)\>

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_ToolNodeMagazineName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiMachineToolNode__"></a> ToolNodeMagazineName\(ComWrapper<ICamApiMachineToolNode\>\)

Name of the magazine of the tool

```csharp
public static string ToolNodeMagazineName(this ComWrapper<ICamApiMachineToolNode> toolCom)
```

#### Parameters

`toolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineToolNode](CAMAPI.ToolAssemblies.ICamApiMachineToolNode.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_ToolNodePosition_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiMachineToolNode__"></a> ToolNodePosition\(ComWrapper<ICamApiMachineToolNode\>\)

Position of the assembly in the magazine

```csharp
public static int ToolNodePosition(this ComWrapper<ICamApiMachineToolNode> toolCom)
```

#### Parameters

`toolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineToolNode](CAMAPI.ToolAssemblies.ICamApiMachineToolNode.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_ToolOperations_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiMachineTools__System_Int32_"></a> ToolOperations\(ComWrapper<ICamApiMachineTools\>, int\)

Identifiers of the operations that use the tool node

```csharp
public static IReadOnlyList<string> ToolOperations(this ComWrapper<ICamApiMachineTools> machineToolsCom, int toolNodeID)
```

#### Parameters

`machineToolsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineTools](CAMAPI.ToolAssemblies.ICamApiMachineTools.md)\>

`toolNodeID` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_Tools_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiToolMagazine__"></a> Tools\(ComWrapper<ICamApiToolMagazine\>\)

Tools installed in the magazine, in the order of positions

```csharp
public static IEnumerable<ComWrapper<ICamApiMachineToolNode>> Tools(this ComWrapper<ICamApiToolMagazine> magazineCom)
```

#### Parameters

`magazineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiToolMagazine](CAMAPI.ToolAssemblies.ICamApiToolMagazine.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineToolNode](CAMAPI.ToolAssemblies.ICamApiMachineToolNode.md)\>\>

### <a id="CAMAPI_DotnetHelper_ToolAssembliesHelper_Tools_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolAssemblies_ICamApiGTCImportResult__"></a> Tools\(ComWrapper<ICamApiGTCImportResult\>\)

Installed tools, in the order of the package

```csharp
public static IEnumerable<ComWrapper<ICamApiMachineToolNode>> Tools(this ComWrapper<ICamApiGTCImportResult> importCom)
```

#### Parameters

`importCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGTCImportResult](CAMAPI.ToolAssemblies.ICamApiGTCImportResult.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineToolNode](CAMAPI.ToolAssemblies.ICamApiMachineToolNode.md)\>\>

