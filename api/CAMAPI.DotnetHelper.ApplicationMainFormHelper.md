# <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper"></a> Class ApplicationMainFormHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)

```csharp
public static class ApplicationMainFormHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ApplicationMainFormHelper](CAMAPI.DotnetHelper.ApplicationMainFormHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_ActiveClientRect_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> ActiveClientRect\(ComWrapper<ICamApiApplicationMainForm\>\)

Active client rectangle of the main application window - the area
occupied by the 3D graphic view. Returned in client pixels of the
main application window; use [ClientToScreen(ComWrapper\<ICamApiApplicationMainForm\>, TCamApiRect)](CAMAPI.DotnetHelper.ApplicationMainFormHelper.md#CAMAPI_DotnetHelper_ApplicationMainFormHelper_ClientToScreen_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__CAMAPI_ApplicationMainForm_TCamApiRect_) to translate
into screen coordinates.

```csharp
public static TCamApiRect ActiveClientRect(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

#### Returns

 [TCamApiRect](CAMAPI.ApplicationMainForm.TCamApiRect.md)

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_ActiveMainTabId_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> ActiveMainTabId\(ComWrapper<ICamApiApplicationMainForm\>\)

Id of the active main tab: one of [MainTabIds](CAMAPI.DotnetHelper.MainTabIds.md) for the built-in tabs, the id of the extension for
the tab of an extension of the main_tab group, empty when the application has no main tabs or the main window
has not shown a tab yet

```csharp
public static string ActiveMainTabId(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

Main form

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_BeginFreeze_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__CAMAPI_ApplicationMainForm_TFreezeInterfaceType_"></a> BeginFreeze\(ComWrapper<ICamApiApplicationMainForm\>, TFreezeInterfaceType\)

Freeze main form (user interaction disabled)

```csharp
public static void BeginFreeze(this ComWrapper<ICamApiApplicationMainForm> mainFormCom, TFreezeInterfaceType freezeType)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

`freezeType` [TFreezeInterfaceType](CAMAPI.ApplicationMainForm.TFreezeInterfaceType.md)

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_ClientToScreen_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__CAMAPI_ApplicationMainForm_TCamApiRect_"></a> ClientToScreen\(ComWrapper<ICamApiApplicationMainForm\>, TCamApiRect\)

Translate a rectangle from main application window client
coordinates to screen (desktop) coordinates.

```csharp
public static TCamApiRect ClientToScreen(this ComWrapper<ICamApiApplicationMainForm> mainFormCom, TCamApiRect r)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

`r` [TCamApiRect](CAMAPI.ApplicationMainForm.TCamApiRect.md)

#### Returns

 [TCamApiRect](CAMAPI.ApplicationMainForm.TCamApiRect.md)

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_Close_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> Close\(ComWrapper<ICamApiApplicationMainForm\>\)

Close the application like pressing the close button. Returns at once: the window closes
a moment later, when the main thread of the application processes its messages. Until then
[GetVisible(ComWrapper\<ICamApiApplicationMainForm\>)](CAMAPI.DotnetHelper.ApplicationMainFormHelper.md#CAMAPI_DotnetHelper_ApplicationMainFormHelper_GetVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__) stays true, and closing the application meanwhile once more closes
the window twice.

```csharp
public static void Close(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

Main form

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_CloudsCollabDownload_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> CloudsCollabDownload\(ComWrapper<ICamApiApplicationMainForm\>\)

Download project from cloud collaboration

```csharp
public static void CloudsCollabDownload(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_CloudsCollabOpenChat_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> CloudsCollabOpenChat\(ComWrapper<ICamApiApplicationMainForm\>\)

Open cloud collaboration chat

```csharp
public static void CloudsCollabOpenChat(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_CloudsCollabShare_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> CloudsCollabShare\(ComWrapper<ICamApiApplicationMainForm\>\)

Share in cloud collaboration

```csharp
public static void CloudsCollabShare(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_ConnectPLMConnection_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__System_Int64_"></a> ConnectPLMConnection\(ComWrapper<ICamApiApplicationMainForm\>, long\)

Connect to PLM

```csharp
public static void ConnectPLMConnection(this ComWrapper<ICamApiApplicationMainForm> mainFormCom, long connectionId)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

`connectionId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_CrashReport_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> CrashReport\(ComWrapper<ICamApiApplicationMainForm\>\)

Start a crash report request

```csharp
public static void CrashReport(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_CreateNewProject_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> CreateNewProject\(ComWrapper<ICamApiApplicationMainForm\>\)

Replace current active project with a new one

```csharp
public static void CreateNewProject(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_DisconnectPLMConnection_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__System_Int64_"></a> DisconnectPLMConnection\(ComWrapper<ICamApiApplicationMainForm\>, long\)

Disconnect from PLM

```csharp
public static void DisconnectPLMConnection(this ComWrapper<ICamApiApplicationMainForm> mainFormCom, long connectionId)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

`connectionId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_EndFreeze_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> EndFreeze\(ComWrapper<ICamApiApplicationMainForm\>\)

Unfreeze main form

```csharp
public static void EndFreeze(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_ExportCurrentProject_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> ExportCurrentProject\(ComWrapper<ICamApiApplicationMainForm\>\)

Export current active project with all snapshots

```csharp
public static void ExportCurrentProject(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_ExportDrillPoints_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__System_String_"></a> ExportDrillPoints\(ComWrapper<ICamApiApplicationMainForm\>, string\)

Saves selected drill operation points

```csharp
public static void ExportDrillPoints(this ComWrapper<ICamApiApplicationMainForm> mainFormCom, string fileName)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_ExportProjectToPLM_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__System_Int64_"></a> ExportProjectToPLM\(ComWrapper<ICamApiApplicationMainForm\>, long\)

Export project to PLM

```csharp
public static void ExportProjectToPLM(this ComWrapper<ICamApiApplicationMainForm> mainFormCom, long connectionId)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

`connectionId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_ExportProjectWithHistory_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__System_String_"></a> ExportProjectWithHistory\(ComWrapper<ICamApiApplicationMainForm\>, string\)

Saves current project with full snapshot history

```csharp
public static void ExportProjectWithHistory(this ComWrapper<ICamApiApplicationMainForm> mainFormCom, string fileName)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_ExportSimulationResults_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__System_String_"></a> ExportSimulationResults\(ComWrapper<ICamApiApplicationMainForm\>, string\)

Export simulation results

```csharp
public static void ExportSimulationResults(this ComWrapper<ICamApiApplicationMainForm> mainFormCom, string fileName)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_GetFiltersManager_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> GetFiltersManager\(ComWrapper<ICamApiApplicationMainForm\>\)

Manager for geometry selection filters

```csharp
public static ComWrapper<ICamApiFiltersManager> GetFiltersManager(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFiltersManager](CAMAPI.ApplicationMainForm.ICamApiFiltersManager.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_GetHotkeyManager_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> GetHotkeyManager\(ComWrapper<ICamApiApplicationMainForm\>\)

Manager for plugin-registered global keyboard shortcuts

```csharp
public static ComWrapper<ICamApiHotkeyManager> GetHotkeyManager(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHotkeyManager](CAMAPI.ApplicationMainForm.ICamApiHotkeyManager.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_GetIconManager_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> GetIconManager\(ComWrapper<ICamApiApplicationMainForm\>\)

Icons the interface of the main window draws; null in an application without the interface of CAM

```csharp
public static ComWrapper<ICamApiIconManager> GetIconManager(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiIconManager](CAMAPI.ApplicationMainForm.ICamApiIconManager.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_GetInstanceTag_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> GetInstanceTag\(ComWrapper<ICamApiApplicationMainForm\>\)

Tag of this CAM instance shown in the header of the main window and in the header of prime

```csharp
public static ComWrapper<ICamApiInstanceTag> GetInstanceTag(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInstanceTag](CAMAPI.ApplicationMainForm.ICamApiInstanceTag.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_GetInterfaceTextListAtCursor_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> GetInterfaceTextListAtCursor\(ComWrapper<ICamApiApplicationMainForm\>\)

Texts of the interface under the mouse cursor that have keys in the dictionaries of the interface
language, the windows of prime and the start page too. Iterate them with
[EnumerateTexts(ComWrapper\<ICamApiInterfaceTextList\>)](CAMAPI.DotnetHelper.InterfaceTextListHelper.md#CAMAPI_DotnetHelper_InterfaceTextListHelper_EnumerateTexts_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiInterfaceTextList__)

```csharp
public static ComWrapper<ICamApiInterfaceTextList> GetInterfaceTextListAtCursor(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInterfaceTextList](CAMAPI.ApplicationMainForm.ICamApiInterfaceTextList.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_GetTechnologyForm_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> GetTechnologyForm\(ComWrapper<ICamApiApplicationMainForm\>\)

Get UI for technology

```csharp
public static ComWrapper<ICamApiTechnologyForm> GetTechnologyForm(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechnologyForm](CAMAPI.TechnologyForm.ICamApiTechnologyForm.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_GetUiInfo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> GetUiInfo\(ComWrapper<ICamApiApplicationMainForm\>\)

Get main UI state info

```csharp
public static ComWrapper<ICamApiMainFormUiInfo> GetUiInfo(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMainFormUiInfo](CAMAPI.ApplicationMainForm.ICamApiMainFormUiInfo.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_GetVerifyCompareManager_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> GetVerifyCompareManager\(ComWrapper<ICamApiApplicationMainForm\>\)

Manager for the "Verify compare" mode (machining result vs part)

```csharp
public static ComWrapper<ICamApiVerifyCompareManager> GetVerifyCompareManager(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVerifyCompareManager](CAMAPI.ApplicationMainForm.ICamApiVerifyCompareManager.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_GetVisibilityManager_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> GetVisibilityManager\(ComWrapper<ICamApiApplicationMainForm\>\)

Manager for visibility of 3D scene objects per work mode

```csharp
public static ComWrapper<ICamApiVisibilityManager> GetVisibilityManager(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiVisibilityManager](CAMAPI.ApplicationMainForm.ICamApiVisibilityManager.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_GetVisible_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> GetVisible\(ComWrapper<ICamApiApplicationMainForm\>\)

Get visibility of main form - may change when main window opens/closes

```csharp
public static bool GetVisible(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_GlobalMachineEvaluator_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> GlobalMachineEvaluator\(ComWrapper<ICamApiApplicationMainForm\>\)

Evaluator of the machine as it is shown in the main window: its axes stand where the
machine is drawn right now. GetCurrentWorkpieceCSWorldMatrix of it converts a point of
the scene into the machine. Shared with the application: read from it, do not move its axes.
Null wrapper when the project has no machine to show.

```csharp
public static ComWrapper<ICamApiMachineEvaluator> GlobalMachineEvaluator(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_ImportMachineSetup_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__System_String_"></a> ImportMachineSetup\(ComWrapper<ICamApiApplicationMainForm\>, string\)

Import machine setup

```csharp
public static void ImportMachineSetup(this ComWrapper<ICamApiApplicationMainForm> mainFormCom, string fileName)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_LoadProjectFromPLM_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__System_Int64_"></a> LoadProjectFromPLM\(ComWrapper<ICamApiApplicationMainForm\>, long\)

Import project from PLM

```csharp
public static void LoadProjectFromPLM(this ComWrapper<ICamApiApplicationMainForm> mainFormCom, long connectionId)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

`connectionId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_MainViewPort_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> MainViewPort\(ComWrapper<ICamApiApplicationMainForm\>\)

View port

```csharp
public static ComWrapper<ICamApiViewPort> MainViewPort(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_MainWindowHandle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> MainWindowHandle\(ComWrapper<ICamApiApplicationMainForm\>\)

Handle of the main application window can be used to set this window as a parent for any child window

```csharp
public static long MainWindowHandle(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_OpenAiAssistant_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> OpenAiAssistant\(ComWrapper<ICamApiApplicationMainForm\>\)

Open AI assistant

```csharp
public static void OpenAiAssistant(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_OpenDotnetInterpreterInVSCode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__System_String_"></a> OpenDotnetInterpreterInVSCode\(ComWrapper<ICamApiApplicationMainForm\>, string\)

Open dotnet interpreter in VS Code

```csharp
public static void OpenDotnetInterpreterInVSCode(this ComWrapper<ICamApiApplicationMainForm> mainFormCom, string fileName)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_OpenProject_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__System_String_"></a> OpenProject\(ComWrapper<ICamApiApplicationMainForm\>, string\)

Close current project without saving and open new one

```csharp
public static void OpenProject(this ComWrapper<ICamApiApplicationMainForm> mainFormCom, string fileName)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_OpenProjectSnap_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__System_String_System_String_"></a> OpenProjectSnap\(ComWrapper<ICamApiApplicationMainForm\>, string, string\)

Close current project without saving and open snapshot

```csharp
public static void OpenProjectSnap(this ComWrapper<ICamApiApplicationMainForm> mainFormCom, string fileName, string snapName)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`snapName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_ProcessMessages_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> ProcessMessages\(ComWrapper<ICamApiApplicationMainForm\>\)

Process pending UI messages of the main application thread
(equivalent to Application.ProcessMessages on the Pascal side).

```csharp
public static void ProcessMessages(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_RefreshGeomModelView_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> RefreshGeomModelView\(ComWrapper<ICamApiApplicationMainForm\>\)

Refresh how the geometry model is shown, the same way CAM does after its own import:
scene bounds, geometry tree, zoom to fit the whole scene.
Call it after importing geometry, otherwise the new geometry may stay off screen.

```csharp
public static void RefreshGeomModelView(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

Main form

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_RegisterActiveMainTabChangedHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__System_String_System_Action_System_String__System_Boolean_"></a> RegisterActiveMainTabChangedHandler\(ComWrapper<ICamApiApplicationMainForm\>, string, Action<string\>, bool\)

Subscribe to the change of the active main tab: the user switched the tab, [SetActiveMainTab(ComWrapper\<ICamApiApplicationMainForm\>, string)](CAMAPI.DotnetHelper.ApplicationMainFormHelper.md#CAMAPI_DotnetHelper_ApplicationMainFormHelper_SetActiveMainTab_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__System_String_) was
called, or CAM switched it itself. The callback gets the id of the new tab when its page is already shown. By
default it runs synchronously on the main thread of CAM application, and [SetActiveMainTab(ComWrapper\<ICamApiApplicationMainForm\>, string)](CAMAPI.DotnetHelper.ApplicationMainFormHelper.md#CAMAPI_DotnetHelper_ApplicationMainFormHelper_SetActiveMainTab_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__System_String_) or
setting MainWorkMode from it fails: the main tabs are locked until the synchronous handlers return. An
asynchronous handler starts before them and may get the same refusal

```csharp
public static object RegisterActiveMainTabChangedHandler(this ComWrapper<ICamApiApplicationMainForm> mainFormCom, string handlerIdent, Action<string> onChanged, bool async = false)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

Main form

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

Identifier to unsubscribe with

`onChanged` [Action](https://learn.microsoft.com/dotnet/api/system.action\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

Callback receiving the id of the new active tab

`async` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Whether the callback runs on a background thread

#### Returns

 [object](https://learn.microsoft.com/dotnet/api/system.object)

Handler object - keep the reference alive while subscribed

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_RunAppSetup_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> RunAppSetup\(ComWrapper<ICamApiApplicationMainForm\>\)

Run app setup dialog

```csharp
public static bool RunAppSetup(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_RunUtilitiesSetup_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__CAMAPI_ApplicationMainForm_TCamApiRect_"></a> RunUtilitiesSetup\(ComWrapper<ICamApiApplicationMainForm\>, TCamApiRect\)

Run utilities setup dialog

```csharp
public static void RunUtilitiesSetup(this ComWrapper<ICamApiApplicationMainForm> mainFormCom, TCamApiRect anchorRect = default)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

`anchorRect` [TCamApiRect](CAMAPI.ApplicationMainForm.TCamApiRect.md)

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_SaveAsMachineSetup_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__System_String_"></a> SaveAsMachineSetup\(ComWrapper<ICamApiApplicationMainForm\>, string\)

Saves current project as a machine setup

```csharp
public static void SaveAsMachineSetup(this ComWrapper<ICamApiApplicationMainForm> mainFormCom, string fileName)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_SaveCurrentProject_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> SaveCurrentProject\(ComWrapper<ICamApiApplicationMainForm\>\)

Save current active project

```csharp
public static void SaveCurrentProject(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_SaveCurrentProjectAs_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> SaveCurrentProjectAs\(ComWrapper<ICamApiApplicationMainForm\>\)

Save current active project as a copy (empty path rewrites current file)

```csharp
public static void SaveCurrentProjectAs(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_SaveProject_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> SaveProject\(ComWrapper<ICamApiApplicationMainForm\>\)

Save current project

```csharp
public static void SaveProject(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_SaveProjectAs_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__System_String_"></a> SaveProjectAs\(ComWrapper<ICamApiApplicationMainForm\>, string\)

Save current project to file

```csharp
public static void SaveProjectAs(this ComWrapper<ICamApiApplicationMainForm> mainFormCom, string fileName)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_ScreenToClient_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__CAMAPI_ApplicationMainForm_TCamApiRect_"></a> ScreenToClient\(ComWrapper<ICamApiApplicationMainForm\>, TCamApiRect\)

Translate a rectangle from screen (desktop) coordinates into main
application window client coordinates.

```csharp
public static TCamApiRect ScreenToClient(this ComWrapper<ICamApiApplicationMainForm> mainFormCom, TCamApiRect r)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

`r` [TCamApiRect](CAMAPI.ApplicationMainForm.TCamApiRect.md)

#### Returns

 [TCamApiRect](CAMAPI.ApplicationMainForm.TCamApiRect.md)

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_SetActiveMainTab_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__System_String_"></a> SetActiveMainTab\(ComWrapper<ICamApiApplicationMainForm\>, string\)

Make the main tab with the id active the way the user does. The synchronous handlers of
[RegisterActiveMainTabChangedHandler(ComWrapper\<ICamApiApplicationMainForm\>, string, Action\<string\>, bool)](CAMAPI.DotnetHelper.ApplicationMainFormHelper.md#CAMAPI_DotnetHelper_ApplicationMainFormHelper_RegisterActiveMainTabChangedHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__System_String_System_Action_System_String__System_Boolean_) are called before it returns. If the tab is already active,
it stays as it is and no event comes. Throws, and the active tab stays, when there is no tab with the id, the
main tabs are locked now (a project is opened, the toolpath is calculated, a modal window is open, the tab is
being switched), or the tab has not become active

```csharp
public static void SetActiveMainTab(this ComWrapper<ICamApiApplicationMainForm> mainFormCom, string tabId)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

Main form

`tabId` [string](https://learn.microsoft.com/dotnet/api/system.string)

One of [MainTabIds](CAMAPI.DotnetHelper.MainTabIds.md) or the id of an extension of the main_tab group

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_SetCurrentInPrime_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__System_Boolean_"></a> SetCurrentInPrime\(ComWrapper<ICamApiApplicationMainForm\>, bool\)

Notify app form that it is current in prime

```csharp
public static void SetCurrentInPrime(this ComWrapper<ICamApiApplicationMainForm> mainFormCom, bool value)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_ShowExportGlbDialog_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> ShowExportGlbDialog\(ComWrapper<ICamApiApplicationMainForm\>\)

Show the GLB export panel in the 3D view, as the menu item "Export GLB..." of the Save button does.
The user picks the file and what to include there, starts the export and follows its progress.
Returns at once and does not wait for the export. Throws when GLB export is not available,
for example the license does not allow export, or when the 3D view is not ready.

```csharp
public static void ShowExportGlbDialog(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

Main form

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_ShowHelpContents_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> ShowHelpContents\(ComWrapper<ICamApiApplicationMainForm\>\)

Show help contents

```csharp
public static void ShowHelpContents(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_ShowSnapshotManager_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__System_String_"></a> ShowSnapshotManager\(ComWrapper<ICamApiApplicationMainForm\>, string\)

Show snapshot manager for specified project

```csharp
public static void ShowSnapshotManager(this ComWrapper<ICamApiApplicationMainForm> mainFormCom, string projectPath)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

`projectPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_ShowToolWindow_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__System_String_"></a> ShowToolWindow\(ComWrapper<ICamApiApplicationMainForm\>, string\)

Show the window with the machining tools of the project and select a tool in it.
Use it after importing a tool: without the window the user has no visual sign that the
tool has actually appeared in the project. The main application window is brought
to the front.

```csharp
public static void ShowToolWindow(this ComWrapper<ICamApiApplicationMainForm> mainFormCom, string toolID = "")
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

Main form

`toolID` [string](https://learn.microsoft.com/dotnet/api/system.string)

Identifier of the tool to select, as returned by the tool import methods.
Empty just opens the window.

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_ShowTutorialWnd_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> ShowTutorialWnd\(ComWrapper<ICamApiApplicationMainForm\>\)

Show tutorial window

```csharp
public static void ShowTutorialWnd(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_SupportRequest_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__"></a> SupportRequest\(ComWrapper<ICamApiApplicationMainForm\>\)

Start support request

```csharp
public static void SupportRequest(this ComWrapper<ICamApiApplicationMainForm> mainFormCom)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

### <a id="CAMAPI_DotnetHelper_ApplicationMainFormHelper_UnregisterHandler_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm__System_String_"></a> UnregisterHandler\(ComWrapper<ICamApiApplicationMainForm\>, string\)

Unsubscribe a previously registered handler of the main form events

```csharp
public static void UnregisterHandler(this ComWrapper<ICamApiApplicationMainForm> mainFormCom, string handlerIdent)
```

#### Parameters

`mainFormCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)\>

Main form

`handlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

Identifier used on subscribing

