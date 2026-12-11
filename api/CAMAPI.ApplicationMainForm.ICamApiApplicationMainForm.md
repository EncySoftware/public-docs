# <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm"></a> Interface ICamApiApplicationMainForm

Namespace: [CAMAPI.ApplicationMainForm](CAMAPI.ApplicationMainForm.md)  
Assembly: CAMAPI.ApplicationMainForm.dll  

```csharp
[Guid("4890D827-4A4E-475E-B82B-D3A38A51849C")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiApplicationMainForm
```

## Properties

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_ActiveClientRect"></a> ActiveClientRect

```csharp
TCamApiRect ActiveClientRect { get; }
```

#### Property Value

 [TCamApiRect](CAMAPI.ApplicationMainForm.TCamApiRect.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_ActiveMainTabId"></a> ActiveMainTabId

```csharp
string ActiveMainTabId { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_FiltersManager"></a> FiltersManager

```csharp
ICamApiFiltersManager FiltersManager { get; }
```

#### Property Value

 [ICamApiFiltersManager](CAMAPI.ApplicationMainForm.ICamApiFiltersManager.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_GlobalMachineEvaluator"></a> GlobalMachineEvaluator

```csharp
ICamApiMachineEvaluator GlobalMachineEvaluator { get; }
```

#### Property Value

 [ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_HotkeyManager"></a> HotkeyManager

```csharp
ICamApiHotkeyManager HotkeyManager { get; }
```

#### Property Value

 [ICamApiHotkeyManager](CAMAPI.ApplicationMainForm.ICamApiHotkeyManager.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_IconManager"></a> IconManager

```csharp
ICamApiIconManager IconManager { get; }
```

#### Property Value

 [ICamApiIconManager](CAMAPI.ApplicationMainForm.ICamApiIconManager.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_InstanceTag"></a> InstanceTag

```csharp
ICamApiInstanceTag InstanceTag { get; }
```

#### Property Value

 [ICamApiInstanceTag](CAMAPI.ApplicationMainForm.ICamApiInstanceTag.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_MainViewPort"></a> MainViewPort

```csharp
ICamApiViewPort MainViewPort { get; }
```

#### Property Value

 [ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_MainWindowHandle"></a> MainWindowHandle

```csharp
long MainWindowHandle { get; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_VerifyCompareManager"></a> VerifyCompareManager

```csharp
ICamApiVerifyCompareManager VerifyCompareManager { get; }
```

#### Property Value

 [ICamApiVerifyCompareManager](CAMAPI.ApplicationMainForm.ICamApiVerifyCompareManager.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_VisibilityManager"></a> VisibilityManager

```csharp
ICamApiVisibilityManager VisibilityManager { get; }
```

#### Property Value

 [ICamApiVisibilityManager](CAMAPI.ApplicationMainForm.ICamApiVisibilityManager.md)

## Methods

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_BeginFreeze_CAMAPI_ApplicationMainForm_TFreezeInterfaceType_"></a> BeginFreeze\(TFreezeInterfaceType\)

```csharp
void BeginFreeze(TFreezeInterfaceType FreezeType)
```

#### Parameters

`FreezeType` [TFreezeInterfaceType](CAMAPI.ApplicationMainForm.TFreezeInterfaceType.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_ClientToScreen_CAMAPI_ApplicationMainForm_TCamApiRect_"></a> ClientToScreen\(TCamApiRect\)

```csharp
TCamApiRect ClientToScreen(TCamApiRect R)
```

#### Parameters

`R` [TCamApiRect](CAMAPI.ApplicationMainForm.TCamApiRect.md)

#### Returns

 [TCamApiRect](CAMAPI.ApplicationMainForm.TCamApiRect.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_Close"></a> Close\(\)

```csharp
void Close()
```

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_CloudsCollabDownload"></a> CloudsCollabDownload\(\)

```csharp
void CloudsCollabDownload()
```

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_CloudsCollabOpenChat"></a> CloudsCollabOpenChat\(\)

```csharp
void CloudsCollabOpenChat()
```

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_CloudsCollabShare"></a> CloudsCollabShare\(\)

```csharp
void CloudsCollabShare()
```

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_ConnectPLMConnection_System_Int64_"></a> ConnectPLMConnection\(long\)

```csharp
void ConnectPLMConnection(long ConnectionId)
```

#### Parameters

`ConnectionId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_CrashReport"></a> CrashReport\(\)

```csharp
void CrashReport()
```

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_CreateNewProject_CAMAPI_ResultStatus_TResultStatus__"></a> CreateNewProject\(out TResultStatus\)

```csharp
void CreateNewProject(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_CreateProcessIndicator_System_String_"></a> CreateProcessIndicator\(string\)

```csharp
ICamApiProgressIndicator CreateProcessIndicator(string Caption)
```

#### Parameters

`Caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiProgressIndicator](CAMAPI.ApplicationMainForm.ICamApiProgressIndicator.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_DisconnectPLMConnection_System_Int64_"></a> DisconnectPLMConnection\(long\)

```csharp
void DisconnectPLMConnection(long ConnectionId)
```

#### Parameters

`ConnectionId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_EndFreeze"></a> EndFreeze\(\)

```csharp
void EndFreeze()
```

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_ExportCurrentProject_CAMAPI_ResultStatus_TResultStatus__"></a> ExportCurrentProject\(out TResultStatus\)

```csharp
void ExportCurrentProject(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_ExportDrillPoints_System_String_"></a> ExportDrillPoints\(string\)

```csharp
void ExportDrillPoints(string FileName)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_ExportProjectToPLM_System_Int64_"></a> ExportProjectToPLM\(long\)

```csharp
void ExportProjectToPLM(long ConnectionId)
```

#### Parameters

`ConnectionId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_ExportProjectWithHistory_System_String_"></a> ExportProjectWithHistory\(string\)

```csharp
void ExportProjectWithHistory(string FileName)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_ExportSimulationResults_System_String_"></a> ExportSimulationResults\(string\)

```csharp
void ExportSimulationResults(string FileName)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_GetInterfaceTextListAtCursor_CAMAPI_ResultStatus_TResultStatus__"></a> GetInterfaceTextListAtCursor\(out TResultStatus\)

```csharp
ICamApiInterfaceTextList GetInterfaceTextListAtCursor(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiInterfaceTextList](CAMAPI.ApplicationMainForm.ICamApiInterfaceTextList.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_GetTechnologyForm_CAMAPI_ResultStatus_TResultStatus__"></a> GetTechnologyForm\(out TResultStatus\)

```csharp
ICamApiTechnologyForm GetTechnologyForm(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiTechnologyForm](CAMAPI.TechnologyForm.ICamApiTechnologyForm.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_GetUiInfo"></a> GetUiInfo\(\)

```csharp
ICamApiMainFormUiInfo GetUiInfo()
```

#### Returns

 [ICamApiMainFormUiInfo](CAMAPI.ApplicationMainForm.ICamApiMainFormUiInfo.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_GetVisible"></a> GetVisible\(\)

```csharp
bool GetVisible()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_ImportMachineSetup_System_String_"></a> ImportMachineSetup\(string\)

```csharp
void ImportMachineSetup(string FileName)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_LoadProjectFromPLM_System_Int64_"></a> LoadProjectFromPLM\(long\)

```csharp
void LoadProjectFromPLM(long ConnectionId)
```

#### Parameters

`ConnectionId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_OpenAiAssistant"></a> OpenAiAssistant\(\)

```csharp
void OpenAiAssistant()
```

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_OpenDotnetInterpreterInVSCode_System_String_"></a> OpenDotnetInterpreterInVSCode\(string\)

```csharp
void OpenDotnetInterpreterInVSCode(string FileName)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_OpenProject_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> OpenProject\(string, out TResultStatus\)

```csharp
void OpenProject(string FileName, out TResultStatus ResultStatus)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_OpenProjectSnap_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> OpenProjectSnap\(string, string, out TResultStatus\)

```csharp
void OpenProjectSnap(string FileName, string SnapName, out TResultStatus ResultStatus)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SnapName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_OpenScriptEditor"></a> OpenScriptEditor\(\)

```csharp
ICamApiScriptEditor OpenScriptEditor()
```

#### Returns

 [ICamApiScriptEditor](CAMAPI.ApplicationMainForm.ICamApiScriptEditor.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_ProcessMessages"></a> ProcessMessages\(\)

```csharp
void ProcessMessages()
```

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_RefreshGeomModelView_CAMAPI_ResultStatus_TResultStatus__"></a> RefreshGeomModelView\(out TResultStatus\)

```csharp
void RefreshGeomModelView(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_RegisterHandler_System_String_CAMAPI_EventHandler_ICamApiEventHandler_CAMAPI_Generic_List_IListString_CAMAPI_ResultStatus_TResultStatus__"></a> RegisterHandler\(string, ICamApiEventHandler, IListString, out TResultStatus\)

```csharp
void RegisterHandler(string HandlerIdent, ICamApiEventHandler Handler, IListString Events, out TResultStatus ResultStatus)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Handler` [ICamApiEventHandler](CAMAPI.EventHandler.ICamApiEventHandler.md)

`Events` [IListString](CAMAPI.Generic.List.IListString.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_RunAppSetup_System_Boolean__"></a> RunAppSetup\(out bool\)

```csharp
void RunAppSetup(out bool SettingsChanged)
```

#### Parameters

`SettingsChanged` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_RunUtilitiesSetup_CAMAPI_ApplicationMainForm_TCamApiRect_"></a> RunUtilitiesSetup\(TCamApiRect\)

```csharp
void RunUtilitiesSetup(TCamApiRect AnchorRect)
```

#### Parameters

`AnchorRect` [TCamApiRect](CAMAPI.ApplicationMainForm.TCamApiRect.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_SaveAsMachineSetup_System_String_"></a> SaveAsMachineSetup\(string\)

```csharp
void SaveAsMachineSetup(string FileName)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_SaveCurrentProject_CAMAPI_ResultStatus_TResultStatus__"></a> SaveCurrentProject\(out TResultStatus\)

```csharp
void SaveCurrentProject(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_SaveCurrentProjectAs_CAMAPI_ResultStatus_TResultStatus__"></a> SaveCurrentProjectAs\(out TResultStatus\)

```csharp
void SaveCurrentProjectAs(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_SaveProject"></a> SaveProject\(\)

```csharp
void SaveProject()
```

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_SaveProjectAs_System_String_"></a> SaveProjectAs\(string\)

```csharp
void SaveProjectAs(string FileName)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_ScreenToClient_CAMAPI_ApplicationMainForm_TCamApiRect_"></a> ScreenToClient\(TCamApiRect\)

```csharp
TCamApiRect ScreenToClient(TCamApiRect R)
```

#### Parameters

`R` [TCamApiRect](CAMAPI.ApplicationMainForm.TCamApiRect.md)

#### Returns

 [TCamApiRect](CAMAPI.ApplicationMainForm.TCamApiRect.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_SetActiveMainTab_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SetActiveMainTab\(string, out TResultStatus\)

```csharp
void SetActiveMainTab(string TabId, out TResultStatus ResultStatus)
```

#### Parameters

`TabId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_SetCurrentInPrime_System_Boolean_"></a> SetCurrentInPrime\(bool\)

```csharp
void SetCurrentInPrime(bool Value)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_ShowExportGlbDialog_CAMAPI_ResultStatus_TResultStatus__"></a> ShowExportGlbDialog\(out TResultStatus\)

```csharp
void ShowExportGlbDialog(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_ShowHelpContents"></a> ShowHelpContents\(\)

```csharp
void ShowHelpContents()
```

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_ShowSnapshotManager_System_String_"></a> ShowSnapshotManager\(string\)

```csharp
void ShowSnapshotManager(string ProjectPath)
```

#### Parameters

`ProjectPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_ShowToolWindow_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> ShowToolWindow\(string, out TResultStatus\)

```csharp
void ShowToolWindow(string ToolID, out TResultStatus ResultStatus)
```

#### Parameters

`ToolID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_ShowTutorialWnd"></a> ShowTutorialWnd\(\)

```csharp
void ShowTutorialWnd()
```

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_SupportRequest"></a> SupportRequest\(\)

```csharp
void SupportRequest()
```

### <a id="CAMAPI_ApplicationMainForm_ICamApiApplicationMainForm_UnregisterHandler_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> UnregisterHandler\(string, out TResultStatus\)

```csharp
void UnregisterHandler(string HandlerIdent, out TResultStatus ResultStatus)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

