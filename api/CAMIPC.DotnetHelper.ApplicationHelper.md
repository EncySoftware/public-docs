# <a id="CAMIPC_DotnetHelper_ApplicationHelper"></a> Class ApplicationHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)

```csharp
public static class ApplicationHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ApplicationHelper](CAMIPC.DotnetHelper.ApplicationHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_Close_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_Boolean_"></a> Close\(ComWrapper<ICamIpcApplication\>, bool\)

Close CAM application

```csharp
public static ComWrapper<IListString> Close(this ComWrapper<ICamIpcApplication> app, bool asyncMode)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

`asyncMode` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IListString](CAMAPI.Generic.List.IListString.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_CreateListener_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> CreateListener\(ComWrapper<ICamIpcApplication\>\)

Create listener for events from CAM application

```csharp
public static ComWrapper<ICamIpcEventListener> CreateListener(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEventListener](CAMIPC.EventHandler.ICamIpcEventListener.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_CreateNewProject_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> CreateNewProject\(ComWrapper<ICamIpcApplication\>\)

Replace the current project with a new empty one. Works for a console instance too.
Unsaved changes of the current project are lost without asking.

```csharp
public static void CreateNewProject(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_ExecutablePath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> ExecutablePath\(ComWrapper<ICamIpcApplication\>\)

Path to executable file

```csharp
public static string ExecutablePath(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_ExportCurrentProject_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_String_System_Boolean_"></a> ExportCurrentProject\(ComWrapper<ICamIpcApplication\>, string, bool\)

Export current project

```csharp
public static void ExportCurrentProject(this ComWrapper<ICamIpcApplication> app, string targetFileName, bool overwrite)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

`targetFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`overwrite` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_ExtensionManager_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> ExtensionManager\(ComWrapper<ICamIpcApplication\>\)

Returns the extension manager

```csharp
public static ComWrapper<IIpcExtensionManager> ExtensionManager(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_GetDefaultListener_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> GetDefaultListener\(ComWrapper<ICamIpcApplication\>\)

Return instance of default listener for events from CAM application

```csharp
public static ComWrapper<ICamIpcEventListener> GetDefaultListener(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEventListener](CAMIPC.EventHandler.ICamIpcEventListener.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_GetLogFilePath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> GetLogFilePath\(ComWrapper<ICamIpcApplication\>\)

Return path to log file of CAM application

```csharp
public static string GetLogFilePath(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_GetMachineKitManager_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> GetMachineKitManager\(ComWrapper<ICamIpcApplication\>\)

Opens or creates standalone .mKit sessions, see [MachineKitHelper](CAMIPC.DotnetHelper.MachineKitHelper.md). Throws
InvalidOperationException, as the methods of the sessions do. Mirrors ICamApiApplication.GetMachineKitManager

```csharp
public static ComWrapper<ICamIpcMachineKitManager> GetMachineKitManager(this ComWrapper<ICamIpcApplication> appCom)
```

#### Parameters

`appCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineKitManager](CAMIPC.MachineKit.ICamIpcMachineKitManager.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_GetMainFormTimeOut_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_Int32_"></a> GetMainFormTimeOut\(ComWrapper<ICamIpcApplication\>, int\)

Return main form of CAM application with timeout

```csharp
public static ComWrapper<ICamIpcApplicationMainForm> GetMainFormTimeOut(this ComWrapper<ICamIpcApplication> app, int timeout)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

`timeout` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_GetMainWorkMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> GetMainWorkMode\(ComWrapper<ICamIpcApplication\>\)

Return main work mode of CAM application

```csharp
public static TMainWorkMode GetMainWorkMode(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [TMainWorkMode](CAMAPI.ApplicationMainForm.TMainWorkMode.md)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_GetNewProjectUnits_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> GetNewProjectUnits\(ComWrapper<ICamIpcApplication\>\)

System of units new projects are created in, the one the settings show

```csharp
public static TSTSystemUnits GetNewProjectUnits(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [TSTSystemUnits](STTypes.TSTSystemUnits.md)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_GetNotificationManager_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> GetNotificationManager\(ComWrapper<ICamIpcApplication\>\)

Notifications of CAM application: the list under the bell, see [GetList(ComWrapper\<ICamIpcNotificationManager\>)](CAMIPC.DotnetHelper.NotificationManagerHelper.md#CAMIPC_DotnetHelper_NotificationManagerHelper_GetList_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcNotificationManager__),
and the way to show a notification, see [Add(ComWrapper\<ICamIpcNotificationManager\>, TLogEventType, string, string, bool)](CAMIPC.DotnetHelper.NotificationManagerHelper.md#CAMIPC_DotnetHelper_NotificationManagerHelper_Add_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcNotificationManager__CAMAPI_Logger_TLogEventType_System_String_System_String_System_Boolean_). One object for the
application. [ICamIpcHandlerApplicationNotificationAdded](CAMIPC.Application.ICamIpcHandlerApplicationNotificationAdded.md) tells about every new notification

```csharp
public static ComWrapper<ICamIpcNotificationManager> GetNotificationManager(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNotificationManager](CAMIPC.Application.ICamIpcNotificationManager.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_GetPort_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> GetPort\(ComWrapper<ICamIpcApplication\>\)

Get IPC port of CAM application

```csharp
public static int GetPort(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_GetSingletonExtension_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_String_"></a> GetSingletonExtension\(ComWrapper<ICamIpcApplication\>, string\)

Return the single shared instance of a singleton extension by its type id

```csharp
public static ComWrapper<IIpcExtension> GetSingletonExtension(this ComWrapper<ICamIpcApplication> app, string extensionTypeId)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtension](CAMIPC.ExtensionManager.IIpcExtension.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_GetSingletonExtension__1_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_String_"></a> GetSingletonExtension<T\>\(ComWrapper<ICamIpcApplication\>, string\)

Return a singleton extension narrowed to a concrete interface via QI-cast

```csharp
public static ComWrapper<T> GetSingletonExtension<T>(this ComWrapper<ICamIpcApplication> app, string extensionTypeId) where T : class
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

`extensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<T\>

#### Type Parameters

`T` 

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_GetThemes_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> GetThemes\(ComWrapper<ICamIpcApplication\>\)

Themes the user can choose in the settings, in the order of their indexes. Iterate them with
[EnumerateThemes(ComWrapper\<ICamIpcThemeList\>)](CAMIPC.DotnetHelper.ThemeListHelper.md#CAMIPC_DotnetHelper_ThemeListHelper_EnumerateThemes_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcThemeList__)

```csharp
public static ComWrapper<ICamIpcThemeList> GetThemes(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcThemeList](CAMIPC.Application.ICamIpcThemeList.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_ImportToolsFromFile_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_Collections_Generic_IEnumerable_System_String__System_String_"></a> ImportToolsFromFile\(ComWrapper<ICamIpcApplication\>, IEnumerable<string\>, string\)

Import machining tools from local tool exchange files (.sc12tool) into the active project.
A tool whose origin is already in the project replaces that tool.

```csharp
public static IReadOnlyList<string> ImportToolsFromFile(this ComWrapper<ICamIpcApplication> app, IEnumerable<string> fileNames, string operationID = "")
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

[Application](CAMIPC.Application.md)

`fileNames` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

Paths to the tool exchange files.

`operationID` [string](https://learn.microsoft.com/dotnet/api/system.string)

Optional. Operation to set the imported tool as the tool of; a single file only.

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

Identifiers of the imported tools; pass one to ShowToolWindow to show it.

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_ImportToolsFromPLM_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_String_System_Collections_Generic_IEnumerable_System_String__System_String_System_String_"></a> ImportToolsFromPLM\(ComWrapper<ICamIpcApplication\>, string, IEnumerable<string\>, string, string\)

Import machining tools from a PLM system into the active project. The batch is downloaded
in one session; a tool whose origin is already in the project replaces that tool.

```csharp
public static IReadOnlyList<string> ImportToolsFromPLM(this ComWrapper<ICamIpcApplication> app, string extensionTypeId, IEnumerable<string> itemIds, string connectionId = "", string operationID = "")
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

[Application](CAMIPC.Application.md)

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

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_IsAlive_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> IsAlive\(ComWrapper<ICamIpcApplication\>\)

Is instance of CAM application running and can answer on IPC requests

```csharp
public static bool IsAlive(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_IsAsyncWorkStarted_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> IsAsyncWorkStarted\(ComWrapper<ICamIpcApplication\>\)

Is StartAsyncWork in effect, i.e. is this application listening for the verdicts of its
asynchronous commands right now.

Ask before starting it in code that only borrows the verdicts: stopping a listener the
application started itself would cut it off from its own answers.

```csharp
public static bool IsAsyncWorkStarted(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_IsBusy_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> IsBusy\(ComWrapper<ICamIpcApplication\>\)

Is instance of CAM is in process of answering on any IPC request

```csharp
public static bool IsBusy(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_IsFirstRun_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> IsFirstRun\(ComWrapper<ICamIpcApplication\>\)

CAM application starts in the profile of the user for the first time. A new major version starts with a
profile of its own, and resetting the settings empties the profile. Of several CAM applications started
together only the first one gets true. Under /JOB_MODE and in the console application the profile stays as
it is, and the value is false

```csharp
public static bool IsFirstRun(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_IsMainFormReady_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> IsMainFormReady\(ComWrapper<ICamIpcApplication\>\)

Is the main window created and published over IPC, i.e. will reading
[MainForm(ComWrapper\<ICamIpcApplication\>)](CAMIPC.DotnetHelper.ApplicationHelper.md#CAMIPC_DotnetHelper_ApplicationHelper_MainForm_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__) succeed right now. Narrower than
[IsAlive(ComWrapper\<ICamIpcApplication\>)](CAMIPC.DotnetHelper.ApplicationHelper.md#CAMIPC_DotnetHelper_ApplicationHelper_IsAlive_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__), which can be true while the main form is still
unavailable. Does not block; always false for a console instance.

```csharp
public static bool IsMainFormReady(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_IsWindowed_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> IsWindowed\(ComWrapper<ICamIpcApplication\>\)

Instance is windowed or not

```csharp
public static bool IsWindowed(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_LastActionIdleSeconds_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> LastActionIdleSeconds\(ComWrapper<ICamIpcApplication\>\)

Seconds elapsed since the last user input (mouse/keyboard) in the session
that runs the CAM application

```csharp
public static double LastActionIdleSeconds(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_LicenseInfo_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> LicenseInfo\(ComWrapper<ICamIpcApplication\>\)

License CAM application runs under: its edition, whether it is a trial one and when it ends

```csharp
public static ComWrapper<ICamIpcLicenseInfo> LicenseInfo(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcLicenseInfo](CAMIPC.Application.ICamIpcLicenseInfo.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_MachinesLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> MachinesLibrary\(ComWrapper<ICamIpcApplication\>\)

Manager over library of machines of CAM system

```csharp
public static ComWrapper<ICamIpcMachinesLibrary> MachinesLibrary(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachinesLibrary](CAMIPC.MachinesLibrary.ICamIpcMachinesLibrary.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_MachiningToolsManager_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> MachiningToolsManager\(ComWrapper<ICamIpcApplication\>\)

Return the machining tools manager

```csharp
public static ComWrapper<ICamIpcMachiningToolsManager> MachiningToolsManager(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachiningToolsManager](CAMIPC.Tools.ICamIpcMachiningToolsManager.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_MacroManager_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> MacroManager\(ComWrapper<ICamIpcApplication\>\)

Object to manage all macros inside CAM application

```csharp
public static ComWrapper<ICamIpcMacroManager> MacroManager(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMacroManager](CAMIPC.Macros.ICamIpcMacroManager.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_MainForm_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> MainForm\(ComWrapper<ICamIpcApplication\>\)

Main window handle

```csharp
public static ComWrapper<ICamIpcApplicationMainForm> MainForm(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_MaterialRegistry_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> MaterialRegistry\(ComWrapper<ICamIpcApplication\>\)

Catalogue of rendering materials that objects can be assigned by id

```csharp
public static ComWrapper<ICamIpcMaterialRegistry> MaterialRegistry(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMaterialRegistry](CAMIPC.Application.ICamIpcMaterialRegistry.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_OpenProject_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_String_System_Boolean_"></a> OpenProject\(ComWrapper<ICamIpcApplication\>, string, bool\)

Open project

```csharp
public static void OpenProject(this ComWrapper<ICamIpcApplication> app, string fileName, bool addToReOpen)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`addToReOpen` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_OpenProjectFromPLM_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_String_System_String_"></a> OpenProjectFromPLM\(ComWrapper<ICamIpcApplication\>, string, string\)

Open project from PLM

```csharp
public static void OpenProjectFromPLM(this ComWrapper<ICamIpcApplication> app, string plmItemId, string connectionId)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

`plmItemId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`connectionId` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_PLMManager_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> PLMManager\(ComWrapper<ICamIpcApplication\>\)

Return the PLM manager

```csharp
public static ComWrapper<IIpcPLMManager> PLMManager(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcPLMManager](CAMIPC.Extension.PLM.IIpcPLMManager.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_Paths_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> Paths\(ComWrapper<ICamIpcApplication\>\)

Access to paths, used in CAM application

```csharp
public static ComWrapper<ICamIpcPaths> Paths(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPaths](CAMIPC.Singletons.ICamIpcPaths.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_PreviousVersion_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> PreviousVersion\(ComWrapper<ICamIpcApplication\>\)

Version of the previous start of CAM application in the profile of the user, in the form of
[Version(ComWrapper\<ICamIpcApplication\>)](CAMIPC.DotnetHelper.ApplicationHelper.md#CAMIPC_DotnetHelper_ApplicationHelper_Version_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__); empty when the profile does not know it. A different version does not mean an update:
several versions may run in one profile in turn, so compare it with [Version(ComWrapper\<ICamIpcApplication\>)](CAMIPC.DotnetHelper.ApplicationHelper.md#CAMIPC_DotnetHelper_ApplicationHelper_Version_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__)

```csharp
public static string PreviousVersion(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_ProcessId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> ProcessId\(ComWrapper<ICamIpcApplication\>\)

Return process ID of CAM application

```csharp
public static int ProcessId(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_Project_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> Project\(ComWrapper<ICamIpcApplication\>\)

Return the active project

```csharp
public static ComWrapper<ICamIpcProject> Project(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProject](CAMIPC.Project.ICamIpcProject.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_RegisterHandler_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_String_CAMIPC_EventHandler_ICamIpcEventHandler_CAMIPC_EventHandler_ICamIpcEventListener_"></a> RegisterHandler\(ComWrapper<ICamIpcApplication\>, string, ICamIpcEventHandler, ICamIpcEventListener\)

Register handler for events from CAM application

```csharp
public static void RegisterHandler(this ComWrapper<ICamIpcApplication> app, string handlerIdent, ICamIpcEventHandler handler, ICamIpcEventListener listener)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`handler` [ICamIpcEventHandler](CAMIPC.EventHandler.ICamIpcEventHandler.md)

`listener` [ICamIpcEventListener](CAMIPC.EventHandler.ICamIpcEventListener.md)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_RegisterWorkingThread_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_Int32_"></a> RegisterWorkingThread\(ComWrapper<ICamIpcApplication\>, int\)

Register working thread in CAM application

```csharp
public static void RegisterWorkingThread(this ComWrapper<ICamIpcApplication> app, int threadHandle)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

`threadHandle` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_SaveCurrentProject_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_String_"></a> SaveCurrentProject\(ComWrapper<ICamIpcApplication\>, string\)

Save current project

```csharp
public static void SaveCurrentProject(this ComWrapper<ICamIpcApplication> app, string fileName)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_SetActiveProjectMachine_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__CAMIPC_Machine_ICamIpcMachineInfo_"></a> SetActiveProjectMachine\(ComWrapper<ICamIpcApplication\>, ICamIpcMachineInfo\)

Set active project machine

```csharp
public static void SetActiveProjectMachine(this ComWrapper<ICamIpcApplication> app, ICamIpcMachineInfo machineInfo)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

`machineInfo` [ICamIpcMachineInfo](CAMIPC.Machine.ICamIpcMachineInfo.md)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_SetMainWorkMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__CAMAPI_ApplicationMainForm_TMainWorkMode_"></a> SetMainWorkMode\(ComWrapper<ICamIpcApplication\>, TMainWorkMode\)

Set main work mode of CAM application

```csharp
public static void SetMainWorkMode(this ComWrapper<ICamIpcApplication> app, TMainWorkMode workMode)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

`workMode` [TMainWorkMode](CAMAPI.ApplicationMainForm.TMainWorkMode.md)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_SetNewProjectUnits_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__STTypes_TSTSystemUnits_"></a> SetNewProjectUnits\(ComWrapper<ICamIpcApplication\>, TSTSystemUnits\)

Choose the system of units for new projects the way the settings do: the number of decimal digits takes
the default of the system, and CAM application saves the choice for the next start at once. The open
project switches along only while it is a new project nobody has saved or changed, and stays new and
unchanged. Throws, and nothing changes, when the open project is saved or changed

```csharp
public static void SetNewProjectUnits(this ComWrapper<ICamIpcApplication> app, TSTSystemUnits units)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

[Application](CAMIPC.Application.md)

`units` [TSTSystemUnits](STTypes.TSTSystemUnits.md)

System of units for new projects

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_SetTheme_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_Int32_"></a> SetTheme\(ComWrapper<ICamIpcApplication\>, int\)

Switch the theme the way the settings do: CAM application repaints its windows at once and keeps the
theme for the next start, prime repaints its window, the start page and the other CAM applications.
[ICamIpcHandlerApplicationThemeChanged](CAMIPC.Application.ICamIpcHandlerApplicationThemeChanged.md) comes after the windows are repainted. The active theme
is left as it is, without the event. Throws, and nothing changes, when there is no theme with this index
or the application has no main window

```csharp
public static void SetTheme(this ComWrapper<ICamIpcApplication> app, int themeIndex)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

[Application](CAMIPC.Application.md)

`themeIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Index of a theme from [GetThemes(ComWrapper\<ICamIpcApplication\>)](CAMIPC.DotnetHelper.ApplicationHelper.md#CAMIPC_DotnetHelper_ApplicationHelper_GetThemes_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_StartAsyncWork_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> StartAsyncWork\(ComWrapper<ICamIpcApplication\>\)

Start async work in CAM application

```csharp
public static void StartAsyncWork(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_StopAsyncWork_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> StopAsyncWork\(ComWrapper<ICamIpcApplication\>\)

Stop async work in CAM application

```csharp
public static void StopAsyncWork(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_Theme_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> Theme\(ComWrapper<ICamIpcApplication\>\)

Snapshot of currently active UI theme palette

```csharp
public static ComWrapper<ICamIpcTheme> Theme(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTheme](CAMIPC.Application.ICamIpcTheme.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_UnregisterHandler_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_String_"></a> UnregisterHandler\(ComWrapper<ICamIpcApplication\>, string\)

Unregister handler for events from CAM application

```csharp
public static void UnregisterHandler(this ComWrapper<ICamIpcApplication> app, string handlerIdent)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_UnregisterWorkingThread_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_Int32_"></a> UnregisterWorkingThread\(ComWrapper<ICamIpcApplication\>, int\)

Unregister working thread in CAM application

```csharp
public static void UnregisterWorkingThread(this ComWrapper<ICamIpcApplication> app, int threadHandle)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

`threadHandle` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_UserAccount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> UserAccount\(ComWrapper<ICamIpcApplication\>\)

Account of the user CAM application is signed in with

```csharp
public static ComWrapper<ICamIpcUserAccount> UserAccount(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcUserAccount](CAMIPC.Application.ICamIpcUserAccount.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_UserTechOperationList_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> UserTechOperationList\(ComWrapper<ICamIpcApplication\>\)

List of user operations available to be created in the current technologist

```csharp
public static ComWrapper<ICamIpcUserTechOperationList> UserTechOperationList(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcUserTechOperationList](CAMIPC.UserTechOperation.ICamIpcUserTechOperationList.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_UtilityManager_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> UtilityManager\(ComWrapper<ICamIpcApplication\>\)

Return the utility manager

```csharp
public static ComWrapper<ICamIpcUtilityManager> UtilityManager(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcUtilityManager](CAMIPC.Utilities.ICamIpcUtilityManager.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_Version_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> Version\(ComWrapper<ICamIpcApplication\>\)

Full version of the installation CAM application runs from, such as 3.4.1-dev.47. A build without the
manifest of the installation gives only the major version

```csharp
public static string Version(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_WaitForAsyncWork_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_Int32_"></a> WaitForAsyncWork\(ComWrapper<ICamIpcApplication\>, int\)

Wait for the asynchronous command this thread sent last and throw if it failed.

An asynchronous command answers "queued" at once, so a failure while it was actually
running has nowhere to go until it is asked for here. Requires
[StartAsyncWork(ComWrapper\<ICamIpcApplication\>)](CAMIPC.DotnetHelper.ApplicationHelper.md#CAMIPC_DotnetHelper_ApplicationHelper_StartAsyncWork_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__): without it CAM has no port to answer on.

```csharp
public static void WaitForAsyncWork(this ComWrapper<ICamIpcApplication> app, int timeoutMs)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

`timeoutMs` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Exceptions

 [Exception](https://learn.microsoft.com/dotnet/api/system.exception)

The command failed, nothing was sent asynchronously from this thread, or the answer
did not arrive within the timeout

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_WaitForLoadingStarted_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_Int32_"></a> WaitForLoadingStarted\(ComWrapper<ICamIpcApplication\>, int\)

Wait for CAM application to pass the license check and start loading; 0 checks without waiting

```csharp
public static void WaitForLoadingStarted(this ComWrapper<ICamIpcApplication> app, int timeout)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

`timeout` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ApplicationHelper_WaitForStarted_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__System_Int32_"></a> WaitForStarted\(ComWrapper<ICamIpcApplication\>, int\)

Wait for CAM application to start

```csharp
public static void WaitForStarted(this ComWrapper<ICamIpcApplication> app, int timeout)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

`timeout` [int](https://learn.microsoft.com/dotnet/api/system.int32)

