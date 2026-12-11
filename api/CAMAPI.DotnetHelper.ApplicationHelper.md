# <a id="CAMAPI_DotnetHelper_ApplicationHelper"></a> Class ApplicationHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)

```csharp
public static class ApplicationHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ApplicationHelper](CAMAPI.DotnetHelper.ApplicationHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_AskCamAgent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__System_String_System_Boolean_System_Int32_"></a> AskCamAgent\(ComWrapper<ICamApiApplication\>, string, bool, int\)

Send a free-text instruction to the paired CAM Agent (headless --serve) and block until it
finishes. Throws when the agent fails AND interruptOnError is true (the Delphi side only
reports rsError in that case), which stops the caller (e.g. the macro run).
timeoutMs is the overall wait budget for the agent; 0 keeps the client default (10 min).
Returns the agent's answer text (empty on failure or when the answer is empty).

```csharp
public static string AskCamAgent(this ComWrapper<ICamApiApplication> appCom, string message, bool interruptOnError, int timeoutMs = 0)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

`interruptOnError` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`timeoutMs` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_AttributesManager_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> AttributesManager\(ComWrapper<ICamApiApplication\>\)

Object to manage custom user defined attributes and their libraries

```csharp
public static ComWrapper<ICamApiCustomAttributesManager> AttributesManager(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributesManager](CAMAPI.CustomAttributes.ICamApiCustomAttributesManager.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_Constants_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> Constants\(ComWrapper<ICamApiApplication\>\)

Constants used in CAM application

```csharp
public static ComWrapper<ICamApiConstants> Constants(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiConstants](CAMAPI.Singletons.ICamApiConstants.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_CreateNewProject_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> CreateNewProject\(ComWrapper<ICamApiApplication\>\)

Close the current project without saving and create a new empty project

```csharp
public static void CreateNewProject(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_ExecutablePath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> ExecutablePath\(ComWrapper<ICamApiApplication\>\)

Path to executable file

```csharp
public static string ExecutablePath(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_ExportCurrentProject_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__System_String_System_Boolean_"></a> ExportCurrentProject\(ComWrapper<ICamApiApplication\>, string, bool\)

Export current active project with all snapshots to target file

```csharp
public static void ExportCurrentProject(this ComWrapper<ICamApiApplication> appCom, string targetFileName, bool overwrite)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

`targetFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`overwrite` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_GetActiveProject_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> GetActiveProject\(ComWrapper<ICamApiApplication\>\)

Active project of instance (can be null if no active project)

```csharp
public static ComWrapper<ICamApiProject> GetActiveProject(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProject](CAMAPI.Project.ICamApiProject.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_GetExtensionManager_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> GetExtensionManager\(ComWrapper<ICamApiApplication\>\)

Instance of extension manager

```csharp
public static ComWrapper<IExtensionManager> GetExtensionManager(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_GetMachineKitManager_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> GetMachineKitManager\(ComWrapper<ICamApiApplication\>\)

Opens or creates standalone .mKit sessions on the CAM application thread, see [MachineKitHelper](CAMAPI.DotnetHelper.MachineKitHelper.md).
Throws InvalidOperationException, as the methods of the sessions do

```csharp
public static ComWrapper<ICamApiMachineKitManager> GetMachineKitManager(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineKitManager](CAMAPI.MachineKit.ICamApiMachineKitManager.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_GetNewProjectUnits_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> GetNewProjectUnits\(ComWrapper<ICamApiApplication\>\)

System of units new projects are created in, the one the settings show

```csharp
public static TSTSystemUnits GetNewProjectUnits(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [TSTSystemUnits](STTypes.TSTSystemUnits.md)

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_GetNotificationManager_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> GetNotificationManager\(ComWrapper<ICamApiApplication\>\)

Notifications of CAM application: the list under the bell, see [GetList(ComWrapper\<ICamApiNotificationManager\>)](CAMAPI.DotnetHelper.NotificationManagerHelper.md#CAMAPI_DotnetHelper_NotificationManagerHelper_GetList_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiNotificationManager__),
and the way to show a notification, see [Add(ComWrapper\<ICamApiNotificationManager\>, TLogEventType, string, string, bool)](CAMAPI.DotnetHelper.NotificationManagerHelper.md#CAMAPI_DotnetHelper_NotificationManagerHelper_Add_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiNotificationManager__CAMAPI_Logger_TLogEventType_System_String_System_String_System_Boolean_). One object for the
application

```csharp
public static ComWrapper<ICamApiNotificationManager> GetNotificationManager(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNotificationManager](CAMAPI.Application.ICamApiNotificationManager.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_GetThemes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> GetThemes\(ComWrapper<ICamApiApplication\>\)

Themes the user can choose in the settings, in the order of their indexes. Iterate them with
[EnumerateThemes(ComWrapper\<ICamApiThemeList\>)](CAMAPI.DotnetHelper.ThemeListHelper.md#CAMAPI_DotnetHelper_ThemeListHelper_EnumerateThemes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiThemeList__)

```csharp
public static ComWrapper<ICamApiThemeList> GetThemes(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiThemeList](CAMAPI.Application.ICamApiThemeList.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_HotkeyManager_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> HotkeyManager\(ComWrapper<ICamApiApplication\>\)

Manager for plugin-registered global keyboard shortcuts. Reachable during
startup (before the main form exists). Returns null in headless / kernel-only
builds where no GUI hotkey registry was created.

```csharp
public static ComWrapper<ICamApiHotkeyManager>? HotkeyManager(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHotkeyManager](CAMAPI.ApplicationMainForm.ICamApiHotkeyManager.md)\>?

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_ImportToolsFromFile_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__System_Collections_Generic_IEnumerable_System_String__System_String_"></a> ImportToolsFromFile\(ComWrapper<ICamApiApplication\>, IEnumerable<string\>, string\)

Import machining tools from local tool exchange files (.sc12tool) into the active project.
A tool whose origin is already in the project replaces that tool.

```csharp
public static IReadOnlyList<string> ImportToolsFromFile(this ComWrapper<ICamApiApplication> appCom, IEnumerable<string> fileNames, string operationID = "")
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

`fileNames` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

Paths to the tool exchange files.

`operationID` [string](https://learn.microsoft.com/dotnet/api/system.string)

Optional. Operation to set the imported tool as the tool of; a single file only.

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

Identifiers of the imported tools; pass one to ShowToolWindow to show it.

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_ImportToolsFromPLM_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__System_String_System_Collections_Generic_IEnumerable_System_String__System_String_System_String_"></a> ImportToolsFromPLM\(ComWrapper<ICamApiApplication\>, string, IEnumerable<string\>, string, string\)

Import machining tools from a PLM system into the active project. The batch is downloaded
in one session; a tool whose origin is already in the project replaces that tool.

```csharp
public static IReadOnlyList<string> ImportToolsFromPLM(this ComWrapper<ICamApiApplication> appCom, string extensionTypeId, IEnumerable<string> itemIds, string connectionId = "", string operationID = "")
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

Identifier of the PLM extension to use. Required.

`itemIds` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

Identifiers of the tool assembly items in the PLM system.

`connectionId` [string](https://learn.microsoft.com/dotnet/api/system.string)

Optional. A specific PLM connection; empty means the only connection of that extension type.

`operationID` [string](https://learn.microsoft.com/dotnet/api/system.string)

Optional. Operation to set the imported tool as the tool of; a single item only.

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

Identifiers of the imported tools; pass one to ShowToolWindow to show it.

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_IsFirstRun_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> IsFirstRun\(ComWrapper<ICamApiApplication\>\)

CAM application starts in the profile of the user for the first time. A new major version starts with a
profile of its own, and resetting the settings empties the profile. Of several CAM applications started
together only the first one gets true. Under /JOB_MODE and in the console application the profile stays as
it is, and the value is false

```csharp
public static bool IsFirstRun(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_LanguageCode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> LanguageCode\(ComWrapper<ICamApiApplication\>\)

Windows Language Code Identifier (LCID) selected for the application

```csharp
public static int LanguageCode(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_LanguageName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> LanguageName\(ComWrapper<ICamApiApplication\>\)

Name of the language selected for the application

```csharp
public static string LanguageName(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_LastActionIdleSeconds_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> LastActionIdleSeconds\(ComWrapper<ICamApiApplication\>\)

Seconds elapsed since the last raw user input (mouse click / key / wheel)
in CAM windows. Returns 0 if there was no input yet.
Native modal dialogs (message boxes, file pickers) are not tracked.

```csharp
public static double LastActionIdleSeconds(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_LicenseInfo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> LicenseInfo\(ComWrapper<ICamApiApplication\>\)

License CAM application runs under: its edition, whether it is a trial one and when it ends

```csharp
public static ComWrapper<ICamApiLicenseInfo> LicenseInfo(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLicenseInfo](CAMAPI.Application.ICamApiLicenseInfo.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_LogFilePath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> LogFilePath\(ComWrapper<ICamApiApplication\>\)

Path to the log file of CAM

```csharp
public static string LogFilePath(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_MachinesLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> MachinesLibrary\(ComWrapper<ICamApiApplication\>\)

Manager over a library of machines of CAM system

```csharp
public static ComWrapper<ICamApiMachinesLibrary> MachinesLibrary(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachinesLibrary](CAMAPI.MachinesLibrary.ICamApiMachinesLibrary.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_MachiningToolsManager_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> MachiningToolsManager\(ComWrapper<ICamApiApplication\>\)

Manager over list of machining tools of CAM system

```csharp
public static ComWrapper<ICamApiMachiningToolsManager> MachiningToolsManager(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolsManager](CAMAPI.Tools.ICamApiMachiningToolsManager.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_MacroManager_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> MacroManager\(ComWrapper<ICamApiApplication\>\)

Object to manage all macros inside a CAM application

```csharp
public static ComWrapper<ICamApiMacroManager> MacroManager(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMacroManager](CAMAPI.Macros.ICamApiMacroManager.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_MainForm_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> MainForm\(ComWrapper<ICamApiApplication\>\)

Main window handle

```csharp
public static ComWrapper<ICamApiApplicationMainForm> MainForm(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_MainWorkMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> MainWorkMode\(ComWrapper<ICamApiApplication\>\)

Work mode of application

```csharp
public static TMainWorkMode MainWorkMode(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [TMainWorkMode](CAMAPI.ApplicationMainForm.TMainWorkMode.md)

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_MaterialRegistry_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> MaterialRegistry\(ComWrapper<ICamApiApplication\>\)

Catalogue of rendering materials that objects can be assigned by asset id

```csharp
public static ComWrapper<ICamApiMaterialRegistry> MaterialRegistry(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMaterialRegistry](CAMAPI.ViewPort.ICamApiMaterialRegistry.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_OpenProject_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__System_String_System_Boolean_"></a> OpenProject\(ComWrapper<ICamApiApplication\>, string, bool\)

Close current project without saving and open new one in instance of active project

```csharp
public static void OpenProject(this ComWrapper<ICamApiApplication> appCom, string fileName, bool addToReOpen)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`addToReOpen` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_OpenProjectFromPLM_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__System_String_System_String_"></a> OpenProjectFromPLM\(ComWrapper<ICamApiApplication\>, string, string\)

Close the current project without saving and open one from a PLM system in instance of an active project

```csharp
public static void OpenProjectFromPLM(this ComWrapper<ICamApiApplication> appCom, string plmItemId, string connectionId)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

`plmItemId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`connectionId` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_PLMManager_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> PLMManager\(ComWrapper<ICamApiApplication\>\)

Object which works with PLM extensions

```csharp
public static ComWrapper<IPLMManager> PLMManager(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IPLMManager](CAMAPI.Extension.PLM.IPLMManager.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_Paths_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> Paths\(ComWrapper<ICamApiApplication\>\)

Paths used in CAM application

```csharp
public static ComWrapper<ICamApiPaths> Paths(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPaths](CAMAPI.Singletons.ICamApiPaths.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_PreviousVersion_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> PreviousVersion\(ComWrapper<ICamApiApplication\>\)

Version of the previous start of CAM application in the profile of the user, in the form of
[Version(ComWrapper\<ICamApiApplication\>)](CAMAPI.DotnetHelper.ApplicationHelper.md#CAMAPI_DotnetHelper_ApplicationHelper_Version_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__); empty when the profile does not know it. A different version does not mean an update:
several versions may run in one profile in turn, so compare it with [Version(ComWrapper\<ICamApiApplication\>)](CAMAPI.DotnetHelper.ApplicationHelper.md#CAMAPI_DotnetHelper_ApplicationHelper_Version_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__)

```csharp
public static string PreviousVersion(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_RegisterMainWorkModeChangedHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__System_String_System_Action_CAMAPI_ApplicationMainForm_TMainWorkMode__System_Boolean_"></a> RegisterMainWorkModeChangedHandler\(ComWrapper<ICamApiApplication\>, string, Action<TMainWorkMode\>, bool\)

Subscribe to the change of MainWorkMode. By default the callback runs synchronously on the thread that
changed the mode, so the modes come in the order they were set. With async=true it runs on a background
thread, where two quick changes may come in the opposite order

```csharp
public static object RegisterMainWorkModeChangedHandler(this ComWrapper<ICamApiApplication> appCom, string handlerIdent, Action<TMainWorkMode> onChanged, bool async = false)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

[Application](CAMAPI.Application.md)

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

Identifier to unsubscribe with

`onChanged` [Action](https://learn.microsoft.com/dotnet/api/system.action\-1)<[TMainWorkMode](CAMAPI.ApplicationMainForm.TMainWorkMode.md)\>

Callback receiving the new mode

`async` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Whether the callback runs on a background thread

#### Returns

 [object](https://learn.microsoft.com/dotnet/api/system.object)

Handler object - keep the reference alive while subscribed

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_RegisterNotificationAddedHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__System_String_System_Action_System_Int32__System_Boolean_"></a> RegisterNotificationAddedHandler\(ComWrapper<ICamApiApplication\>, string, Action<int\>, bool\)

Subscribe to new notifications: from CAM application itself, from the logger of an extension or from
[Add(ComWrapper\<ICamApiNotificationManager\>, TLogEventType, string, string, bool)](CAMAPI.DotnetHelper.NotificationManagerHelper.md#CAMAPI_DotnetHelper_NotificationManagerHelper_Add_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiNotificationManager__CAMAPI_Logger_TLogEventType_System_String_System_String_System_Boolean_). The callback gets the key of the notification for
[GetByKey(ComWrapper\<ICamApiNotificationManager\>, int)](CAMAPI.DotnetHelper.NotificationManagerHelper.md#CAMAPI_DotnetHelper_NotificationManagerHelper_GetByKey_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiNotificationManager__System_Int32_). By default it runs on the main thread of CAM application when
it is free, never in the middle of the code that showed the notification

```csharp
public static object RegisterNotificationAddedHandler(this ComWrapper<ICamApiApplication> appCom, string handlerIdent, Action<int> onAdded, bool async = false)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

[Application](CAMAPI.Application.md)

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

Identifier to unsubscribe with

`onAdded` [Action](https://learn.microsoft.com/dotnet/api/system.action\-1)<[int](https://learn.microsoft.com/dotnet/api/system.int32)\>

Callback receiving the key of the new notification

`async` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Whether the callback runs on a background thread

#### Returns

 [object](https://learn.microsoft.com/dotnet/api/system.object)

Handler object - keep the reference alive while subscribed

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_RegisterThemeChangedHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__System_String_System_Action_System_Int32__System_Boolean_"></a> RegisterThemeChangedHandler\(ComWrapper<ICamApiApplication\>, string, Action<int\>, bool\)

Subscribe to the change of the theme: the user chose another theme in the settings, an extension called
[SetTheme(ComWrapper\<ICamApiApplication\>, int)](CAMAPI.DotnetHelper.ApplicationHelper.md#CAMAPI_DotnetHelper_ApplicationHelper_SetTheme_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__System_Int32_), or another CAM application of the same prime changed it. The callback gets the index
of the new theme when the windows of CAM application are already repainted, so [Theme(ComWrapper\<ICamApiApplication\>)](CAMAPI.DotnetHelper.ApplicationHelper.md#CAMAPI_DotnetHelper_ApplicationHelper_Theme_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__) gives
the new palette. By default it runs synchronously on the main thread of CAM application

```csharp
public static object RegisterThemeChangedHandler(this ComWrapper<ICamApiApplication> appCom, string handlerIdent, Action<int> onChanged, bool async = false)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

[Application](CAMAPI.Application.md)

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

Identifier to unsubscribe with

`onChanged` [Action](https://learn.microsoft.com/dotnet/api/system.action\-1)<[int](https://learn.microsoft.com/dotnet/api/system.int32)\>

Callback receiving the index of the new theme

`async` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Whether the callback runs on a background thread

#### Returns

 [object](https://learn.microsoft.com/dotnet/api/system.object)

Handler object - keep the reference alive while subscribed

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_SaveCurrentProject_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__System_String_"></a> SaveCurrentProject\(ComWrapper<ICamApiApplication\>, string\)

Save current active project (empty FileName rewrites current file)

```csharp
public static void SaveCurrentProject(this ComWrapper<ICamApiApplication> appCom, string fileName)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_SetActiveProjectMachine_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineInfo__"></a> SetActiveProjectMachine\(ComWrapper<ICamApiApplication\>, ComWrapper<ICamApiMachineInfo\>\)

Set machine of the current active project

```csharp
public static void SetActiveProjectMachine(this ComWrapper<ICamApiApplication> appCom, ComWrapper<ICamApiMachineInfo> machineInfo)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

`machineInfo` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineInfo](CAMAPI.Machine.ICamApiMachineInfo.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_SetMainWorkMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__CAMAPI_ApplicationMainForm_TMainWorkMode_"></a> SetMainWorkMode\(ComWrapper<ICamApiApplication\>, TMainWorkMode\)

Set work mode of application. Throws while the main tab is being switched, for example from a synchronous
handler of [RegisterActiveMainTabChangedHandler(ComWrapper\<ICamApiApplicationMainForm\>, string, Action\<string\>, bool)](CAMAPI.DotnetHelper.ApplicationMainFormHelper.md#CAMAPI_DotnetHelper_ApplicationMainFormHelper_RegisterActiveMainTabChangedHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__System_String_System_Action_System_String__System_Boolean_)

```csharp
public static void SetMainWorkMode(this ComWrapper<ICamApiApplication> appCom, TMainWorkMode value)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

`value` [TMainWorkMode](CAMAPI.ApplicationMainForm.TMainWorkMode.md)

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_SetNewProjectUnits_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__STTypes_TSTSystemUnits_"></a> SetNewProjectUnits\(ComWrapper<ICamApiApplication\>, TSTSystemUnits\)

Choose the system of units for new projects the way the settings do: the number of decimal digits takes
the default of the system, and CAM application saves the choice for the next start at once. The open
project switches along only while it is a new project nobody has saved or changed, and stays new and
unchanged. Throws, and nothing changes, when the open project is saved or changed

```csharp
public static void SetNewProjectUnits(this ComWrapper<ICamApiApplication> appCom, TSTSystemUnits units)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

[Application](CAMAPI.Application.md)

`units` [TSTSystemUnits](STTypes.TSTSystemUnits.md)

System of units for new projects

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_SetTheme_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__System_Int32_"></a> SetTheme\(ComWrapper<ICamApiApplication\>, int\)

Switch the theme the way the settings do: CAM application repaints its windows at once and keeps the
theme for the next start, prime repaints its window, the start page and the other CAM applications.
The handlers of [RegisterThemeChangedHandler(ComWrapper\<ICamApiApplication\>, string, Action\<int\>, bool)](CAMAPI.DotnetHelper.ApplicationHelper.md#CAMAPI_DotnetHelper_ApplicationHelper_RegisterThemeChangedHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__System_String_System_Action_System_Int32__System_Boolean_) are called after the windows are repainted.
The active theme is left as it is, without the event. Throws, and nothing changes, when there is no theme
with this index or the application has no main window

```csharp
public static void SetTheme(this ComWrapper<ICamApiApplication> appCom, int themeIndex)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

[Application](CAMAPI.Application.md)

`themeIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Index of a theme from [GetThemes(ComWrapper\<ICamApiApplication\>)](CAMAPI.DotnetHelper.ApplicationHelper.md#CAMAPI_DotnetHelper_ApplicationHelper_GetThemes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__)

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_Theme_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> Theme\(ComWrapper<ICamApiApplication\>\)

Snapshot of currently active UI theme palette.
Returns null in headless / kernel-only builds where the theme
factory was not registered.

```csharp
public static ComWrapper<ICamApiTheme>? Theme(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTheme](CAMAPI.Application.ICamApiTheme.md)\>?

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_UnregisterHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__System_String_"></a> UnregisterHandler\(ComWrapper<ICamApiApplication\>, string\)

Unsubscribe a previously registered handler of application events

```csharp
public static void UnregisterHandler(this ComWrapper<ICamApiApplication> appCom, string handlerIdent)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

[Application](CAMAPI.Application.md)

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

Identifier used on subscribing

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_UserAccount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> UserAccount\(ComWrapper<ICamApiApplication\>\)

Account of the user CAM application is signed in with

```csharp
public static ComWrapper<ICamApiUserAccount> UserAccount(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserAccount](CAMAPI.Application.ICamApiUserAccount.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_UserTechOperationList_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> UserTechOperationList\(ComWrapper<ICamApiApplication\>\)

List of user operations available to be created in the current technologist

```csharp
public static ComWrapper<ICamApiUserTechOperationList> UserTechOperationList(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiUserTechOperationList](CAMAPI.UserTechOperation.ICamApiUserTechOperationList.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationHelper_Version_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> Version\(ComWrapper<ICamApiApplication\>\)

Full version of the installation CAM application runs from, such as 3.4.1-dev.47. A build without the
manifest of the installation gives only the major version, as ICamApiConstants.ExeVersion does

```csharp
public static string Version(this ComWrapper<ICamApiApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

