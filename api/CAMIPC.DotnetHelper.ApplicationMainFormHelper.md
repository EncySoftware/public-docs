# <a id="CAMIPC_DotnetHelper_ApplicationMainFormHelper"></a> Class ApplicationMainFormHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)

```csharp
public static class ApplicationMainFormHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ApplicationMainFormHelper](CAMIPC.DotnetHelper.ApplicationMainFormHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ApplicationMainFormHelper_GetActiveMainTabId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm__"></a> GetActiveMainTabId\(ComWrapper<ICamIpcApplicationMainForm\>\)

Id of the active main tab: "model", "machining" or "simulation" for the built-in tabs, the id of the
extension for the tab of an extension of the main_tab group, empty when the application has no main tabs or
the main window has not shown a tab yet

```csharp
public static string GetActiveMainTabId(this ComWrapper<ICamIpcApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ApplicationMainFormHelper_GetFiltersManager_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm__"></a> GetFiltersManager\(ComWrapper<ICamIpcApplicationMainForm\>\)

Manager for geometry selection filters

```csharp
public static ComWrapper<ICamIpcFiltersManager> GetFiltersManager(this ComWrapper<ICamIpcApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFiltersManager](CAMIPC.ApplicationMainForm.ICamIpcFiltersManager.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationMainFormHelper_GetGlobalMachineEvaluator_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm__"></a> GetGlobalMachineEvaluator\(ComWrapper<ICamIpcApplicationMainForm\>\)

Evaluator of the machine as it is shown in the main window: its axes stand where the
machine is drawn right now. CurrentWorkpieceCSWorldMatrix of it converts a point of
the scene into the machine. Shared with the application: read from it, do not move its axes.

```csharp
public static ComWrapper<ICamIpcMachineEvaluator> GetGlobalMachineEvaluator(this ComWrapper<ICamIpcApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationMainFormHelper_GetHotkeyManager_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm__"></a> GetHotkeyManager\(ComWrapper<ICamIpcApplicationMainForm\>\)

Manager for plugin-registered global keyboard shortcuts

```csharp
public static ComWrapper<ICamIpcHotkeyManager> GetHotkeyManager(this ComWrapper<ICamIpcApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHotkeyManager](CAMIPC.ApplicationMainForm.ICamIpcHotkeyManager.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationMainFormHelper_GetIconManager_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm__"></a> GetIconManager\(ComWrapper<ICamIpcApplicationMainForm\>\)

Icons the interface of the main window draws. Throws in an application without the interface of CAM

```csharp
public static ComWrapper<ICamIpcIconManager> GetIconManager(this ComWrapper<ICamIpcApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcIconManager](CAMIPC.ApplicationMainForm.ICamIpcIconManager.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationMainFormHelper_GetInstanceTag_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm__"></a> GetInstanceTag\(ComWrapper<ICamIpcApplicationMainForm\>\)

Tag of this CAM instance shown in the header of the main window and in the header of prime

```csharp
public static ComWrapper<ICamIpcInstanceTag> GetInstanceTag(this ComWrapper<ICamIpcApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcInstanceTag](CAMIPC.ApplicationMainForm.ICamIpcInstanceTag.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationMainFormHelper_GetInterfaceTextListAtCursor_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm__"></a> GetInterfaceTextListAtCursor\(ComWrapper<ICamIpcApplicationMainForm\>\)

Texts of the interface under the mouse cursor that have keys in the dictionaries of the interface
language, the windows of prime and the start page too. Those are asked over IPC and answer within
a few seconds or not at all, so the call may take several seconds. Iterate them with
[EnumerateTexts(ComWrapper\<ICamIpcInterfaceTextList\>)](CAMIPC.DotnetHelper.InterfaceTextListHelper.md#CAMIPC_DotnetHelper_InterfaceTextListHelper_EnumerateTexts_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcInterfaceTextList__)

```csharp
public static ComWrapper<ICamIpcInterfaceTextList> GetInterfaceTextListAtCursor(this ComWrapper<ICamIpcApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcInterfaceTextList](CAMIPC.ApplicationMainForm.ICamIpcInterfaceTextList.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationMainFormHelper_GetMainViewPort_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm__"></a> GetMainViewPort\(ComWrapper<ICamIpcApplicationMainForm\>\)

Main viewport of the application window

```csharp
public static ComWrapper<ICamIpcViewPort> GetMainViewPort(this ComWrapper<ICamIpcApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcViewPort](CAMIPC.ViewPort.ICamIpcViewPort.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationMainFormHelper_GetMainWindowHandle_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm__"></a> GetMainWindowHandle\(ComWrapper<ICamIpcApplicationMainForm\>\)

Handle of main application window, can be used to set this window as parent for any child window

```csharp
public static long GetMainWindowHandle(this ComWrapper<ICamIpcApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMIPC_DotnetHelper_ApplicationMainFormHelper_GetUiInfo_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm__"></a> GetUiInfo\(ComWrapper<ICamIpcApplicationMainForm\>\)

Main UI state info, including the instance tag shown in the header of prime

```csharp
public static ComWrapper<ICamIpcMainFormUiInfo> GetUiInfo(this ComWrapper<ICamIpcApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMainFormUiInfo](CAMIPC.ApplicationMainForm.ICamIpcMainFormUiInfo.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationMainFormHelper_GetVerifyCompareManager_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm__"></a> GetVerifyCompareManager\(ComWrapper<ICamIpcApplicationMainForm\>\)

Manager for the "Verify compare" mode (machining result vs part)

```csharp
public static ComWrapper<ICamIpcVerifyCompareManager> GetVerifyCompareManager(this ComWrapper<ICamIpcApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcVerifyCompareManager](CAMIPC.ApplicationMainForm.ICamIpcVerifyCompareManager.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationMainFormHelper_GetVisibilityManager_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm__"></a> GetVisibilityManager\(ComWrapper<ICamIpcApplicationMainForm\>\)

Manager for visibility of 3D scene objects per work mode

```csharp
public static ComWrapper<ICamIpcVisibilityManager> GetVisibilityManager(this ComWrapper<ICamIpcApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcVisibilityManager](CAMIPC.ApplicationMainForm.ICamIpcVisibilityManager.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationMainFormHelper_GetVisible_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm__"></a> GetVisible\(ComWrapper<ICamIpcApplicationMainForm\>\)

Whether the main window is visible: false before it is shown, after it is closed and while the tab of the
instance in prime is in the background. Changes come to ICamIpcHandlerApplicationMainFormIsVisibleChanged

```csharp
public static bool GetVisible(this ComWrapper<ICamIpcApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ApplicationMainFormHelper_OpenScriptEditor_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm__"></a> OpenScriptEditor\(ComWrapper<ICamIpcApplicationMainForm\>\)

Open the script editor (Sprut Script IDE) and return its handle for loading files

```csharp
public static ComWrapper<ICamIpcScriptEditor> OpenScriptEditor(this ComWrapper<ICamIpcApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcScriptEditor](CAMIPC.ApplicationMainForm.ICamIpcScriptEditor.md)\>

### <a id="CAMIPC_DotnetHelper_ApplicationMainFormHelper_RefreshGeomModelView_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm__"></a> RefreshGeomModelView\(ComWrapper<ICamIpcApplicationMainForm\>\)

Refresh how the geometry model is shown, the same way CAM does after its own import:
scene bounds, geometry tree, zoom to fit the whole scene.
Call it after importing geometry, otherwise the new geometry may stay off screen.

```csharp
public static void RefreshGeomModelView(this ComWrapper<ICamIpcApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)\>

Main form

### <a id="CAMIPC_DotnetHelper_ApplicationMainFormHelper_RegisterHandler_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm__System_String_CAMIPC_EventHandler_ICamIpcEventHandler_CAMIPC_EventHandler_ICamIpcEventListener_"></a> RegisterHandler\(ComWrapper<ICamIpcApplicationMainForm\>, string, ICamIpcEventHandler, ICamIpcEventListener\)

Register a handler for main form events, such as ApplicationMainFormUiInfoChanged

```csharp
public static void RegisterHandler(this ComWrapper<ICamIpcApplicationMainForm> mainFormCom, string handlerIdent, ICamIpcEventHandler handler, ICamIpcEventListener listener)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)\>

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`handler` [ICamIpcEventHandler](CAMIPC.EventHandler.ICamIpcEventHandler.md)

`listener` [ICamIpcEventListener](CAMIPC.EventHandler.ICamIpcEventListener.md)

### <a id="CAMIPC_DotnetHelper_ApplicationMainFormHelper_SetActiveMainTab_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm__System_String_"></a> SetActiveMainTab\(ComWrapper<ICamIpcApplicationMainForm\>, string\)

Make the main tab with the id active the way the user does. The call runs on the main thread of CAM, and
ApplicationMainFormActiveMainTabChanged is sent before it returns: a synchronous handler must not call CAM
methods that run on the main thread, such a call waits until the handler times out and only then runs, and
with GetTimeOut 0 CAM and the handler wait for each other for good. A synchronous handler of this client cannot
call CAM at all, this call holds the only connection of the client. If the tab is already active, it stays as
it is and no event comes. Throws, and the active tab stays, when there is no tab with the id, the main tabs are
locked now (a project is opened, the toolpath is calculated, a modal window is open, the tab is being switched),
or the tab has not become active

```csharp
public static void SetActiveMainTab(this ComWrapper<ICamIpcApplicationMainForm> mainFormCom, string tabId)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)\>

`tabId` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ApplicationMainFormHelper_ShowExportGlbDialog_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm__"></a> ShowExportGlbDialog\(ComWrapper<ICamIpcApplicationMainForm\>\)

Show the GLB export panel in the 3D view, as the menu item "Export GLB..." of the Save button does.
The user picks the file and what to include there, starts the export and follows its progress.
Returns at once and does not wait for the export. Throws when GLB export is not available,
for example the license does not allow export, or when the 3D view is not ready.

```csharp
public static void ShowExportGlbDialog(this ComWrapper<ICamIpcApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)\>

Main form

### <a id="CAMIPC_DotnetHelper_ApplicationMainFormHelper_ShowToolWindow_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm__System_String_"></a> ShowToolWindow\(ComWrapper<ICamIpcApplicationMainForm\>, string\)

Show the window with the machining tools of the project and select a tool in it.
Use it after importing a tool: without the window the user has no visual sign that the
tool has actually appeared in the project. The main application window is brought
to the front.

```csharp
public static void ShowToolWindow(this ComWrapper<ICamIpcApplicationMainForm> mainFormCom, string toolID = "")
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)\>

Main form

`toolID` [string](https://learn.microsoft.com/dotnet/api/system.string)

Identifier of the tool to select, as returned by the tool import methods.
Empty just opens the window.

### <a id="CAMIPC_DotnetHelper_ApplicationMainFormHelper_UnregisterHandler_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm__System_String_"></a> UnregisterHandler\(ComWrapper<ICamIpcApplicationMainForm\>, string\)

Unregister a previously registered main form event handler

```csharp
public static void UnregisterHandler(this ComWrapper<ICamIpcApplicationMainForm> mainFormCom, string handlerIdent)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)\>

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

