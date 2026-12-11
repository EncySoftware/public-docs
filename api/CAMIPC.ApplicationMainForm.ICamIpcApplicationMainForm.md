# <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm"></a> Interface ICamIpcApplicationMainForm

Namespace: [CAMIPC.ApplicationMainForm](CAMIPC.ApplicationMainForm.md)  
Assembly: CAMIPC.ApplicationMainForm.dll  

```csharp
[Guid("056AEB99-3CD9-46DB-8E21-356585742061")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcApplicationMainForm
```

## Methods

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_BeginFreeze_CAMAPI_ApplicationMainForm_TFreezeInterfaceType_"></a> BeginFreeze\(TFreezeInterfaceType\)

```csharp
void BeginFreeze(TFreezeInterfaceType FreezeType)
```

#### Parameters

`FreezeType` [TFreezeInterfaceType](CAMAPI.ApplicationMainForm.TFreezeInterfaceType.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_ClientToScreen_CAMAPI_ApplicationMainForm_TCamApiRect_CAMIPC_ExecuteContext_TExecuteContext__"></a> ClientToScreen\(TCamApiRect, ref TExecuteContext\)

```csharp
TCamApiRect ClientToScreen(TCamApiRect R, ref TExecuteContext ExecuteContext)
```

#### Parameters

`R` [TCamApiRect](CAMAPI.ApplicationMainForm.TCamApiRect.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TCamApiRect](CAMAPI.ApplicationMainForm.TCamApiRect.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_CloudsCollabDownload"></a> CloudsCollabDownload\(\)

```csharp
void CloudsCollabDownload()
```

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_CloudsCollabOpenChat"></a> CloudsCollabOpenChat\(\)

```csharp
void CloudsCollabOpenChat()
```

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_CloudsCollabShare"></a> CloudsCollabShare\(\)

```csharp
void CloudsCollabShare()
```

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_ConnectPLMConnection_System_Int64_"></a> ConnectPLMConnection\(long\)

```csharp
void ConnectPLMConnection(long ConnectionId)
```

#### Parameters

`ConnectionId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_CrashReport"></a> CrashReport\(\)

```csharp
void CrashReport()
```

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_CreateNewProject_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateNewProject\(ref TExecuteContext\)

```csharp
void CreateNewProject(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_CreateProcessIndicator_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateProcessIndicator\(string, ref TExecuteContext\)

```csharp
ICamIpcProgressIndicator CreateProcessIndicator(string Caption, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcProgressIndicator](CAMIPC.ApplicationMainForm.ICamIpcProgressIndicator.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_DisconnectPLMConnection_System_Int64_"></a> DisconnectPLMConnection\(long\)

```csharp
void DisconnectPLMConnection(long ConnectionId)
```

#### Parameters

`ConnectionId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_EndFreeze"></a> EndFreeze\(\)

```csharp
void EndFreeze()
```

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_ExportCurrentProject_CAMIPC_ExecuteContext_TExecuteContext__"></a> ExportCurrentProject\(ref TExecuteContext\)

```csharp
void ExportCurrentProject(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_ExportDrillPoints_System_String_"></a> ExportDrillPoints\(string\)

```csharp
void ExportDrillPoints(string FileName)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_ExportProjectToPLM_System_Int64_"></a> ExportProjectToPLM\(long\)

```csharp
void ExportProjectToPLM(long ConnectionId)
```

#### Parameters

`ConnectionId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_ExportProjectWithHistory_System_String_"></a> ExportProjectWithHistory\(string\)

```csharp
void ExportProjectWithHistory(string FileName)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_ExportSimulationResults_System_String_"></a> ExportSimulationResults\(string\)

```csharp
void ExportSimulationResults(string FileName)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_GetActiveClientRect_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetActiveClientRect\(ref TExecuteContext\)

```csharp
TCamApiRect GetActiveClientRect(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TCamApiRect](CAMAPI.ApplicationMainForm.TCamApiRect.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_GetActiveMainTabId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetActiveMainTabId\(ref TExecuteContext\)

```csharp
string GetActiveMainTabId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_GetFiltersManager_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFiltersManager\(ref TExecuteContext\)

```csharp
ICamIpcFiltersManager GetFiltersManager(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcFiltersManager](CAMIPC.ApplicationMainForm.ICamIpcFiltersManager.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_GetGlobalMachineEvaluator_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetGlobalMachineEvaluator\(ref TExecuteContext\)

```csharp
ICamIpcMachineEvaluator GetGlobalMachineEvaluator(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_GetHotkeyManager_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetHotkeyManager\(ref TExecuteContext\)

```csharp
ICamIpcHotkeyManager GetHotkeyManager(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcHotkeyManager](CAMIPC.ApplicationMainForm.ICamIpcHotkeyManager.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_GetIconManager_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIconManager\(ref TExecuteContext\)

```csharp
ICamIpcIconManager GetIconManager(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcIconManager](CAMIPC.ApplicationMainForm.ICamIpcIconManager.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_GetInstanceTag_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInstanceTag\(ref TExecuteContext\)

```csharp
ICamIpcInstanceTag GetInstanceTag(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcInstanceTag](CAMIPC.ApplicationMainForm.ICamIpcInstanceTag.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_GetInterfaceTextListAtCursor_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInterfaceTextListAtCursor\(ref TExecuteContext\)

```csharp
ICamIpcInterfaceTextList GetInterfaceTextListAtCursor(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcInterfaceTextList](CAMIPC.ApplicationMainForm.ICamIpcInterfaceTextList.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_GetMainViewPort_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMainViewPort\(ref TExecuteContext\)

```csharp
ICamIpcViewPort GetMainViewPort(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcViewPort](CAMIPC.ViewPort.ICamIpcViewPort.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_GetMainWindowHandle_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMainWindowHandle\(ref TExecuteContext\)

```csharp
long GetMainWindowHandle(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_GetUiInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetUiInfo\(ref TExecuteContext\)

```csharp
ICamIpcMainFormUiInfo GetUiInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMainFormUiInfo](CAMIPC.ApplicationMainForm.ICamIpcMainFormUiInfo.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_GetVerifyCompareManager_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetVerifyCompareManager\(ref TExecuteContext\)

```csharp
ICamIpcVerifyCompareManager GetVerifyCompareManager(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcVerifyCompareManager](CAMIPC.ApplicationMainForm.ICamIpcVerifyCompareManager.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_GetVisibilityManager_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetVisibilityManager\(ref TExecuteContext\)

```csharp
ICamIpcVisibilityManager GetVisibilityManager(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcVisibilityManager](CAMIPC.ApplicationMainForm.ICamIpcVisibilityManager.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_GetVisible_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetVisible\(ref TExecuteContext\)

```csharp
bool GetVisible(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_ImportMachineSetup_System_String_"></a> ImportMachineSetup\(string\)

```csharp
void ImportMachineSetup(string FileName)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_LoadProjectFromPLM_System_Int64_"></a> LoadProjectFromPLM\(long\)

```csharp
void LoadProjectFromPLM(long ConnectionId)
```

#### Parameters

`ConnectionId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_OpenAiAssistant"></a> OpenAiAssistant\(\)

```csharp
void OpenAiAssistant()
```

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_OpenDotnetInterpreterInVSCode_System_String_"></a> OpenDotnetInterpreterInVSCode\(string\)

```csharp
void OpenDotnetInterpreterInVSCode(string FileName)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_OpenProject_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> OpenProject\(string, ref TExecuteContext\)

```csharp
void OpenProject(string FileName, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_OpenProjectSnap_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> OpenProjectSnap\(string, string, ref TExecuteContext\)

```csharp
void OpenProjectSnap(string FileName, string SnapName, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`SnapName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_OpenScriptEditor_CAMIPC_ExecuteContext_TExecuteContext__"></a> OpenScriptEditor\(ref TExecuteContext\)

```csharp
ICamIpcScriptEditor OpenScriptEditor(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcScriptEditor](CAMIPC.ApplicationMainForm.ICamIpcScriptEditor.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_RefreshGeomModelView_CAMIPC_ExecuteContext_TExecuteContext__"></a> RefreshGeomModelView\(ref TExecuteContext\)

```csharp
void RefreshGeomModelView(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_RegisterHandler_System_String_CAMIPC_EventHandler_ICamIpcEventHandler_CAMIPC_EventHandler_ICamIpcEventListener_CAMIPC_ExecuteContext_TExecuteContext__"></a> RegisterHandler\(string, ICamIpcEventHandler, ICamIpcEventListener, ref TExecuteContext\)

```csharp
void RegisterHandler(string HandlerIdent, ICamIpcEventHandler Handler, ICamIpcEventListener Listener, ref TExecuteContext ExecuteContext)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Handler` [ICamIpcEventHandler](CAMIPC.EventHandler.ICamIpcEventHandler.md)

`Listener` [ICamIpcEventListener](CAMIPC.EventHandler.ICamIpcEventListener.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_RunAppSetup_System_Boolean__"></a> RunAppSetup\(out bool\)

```csharp
void RunAppSetup(out bool SettingsChanged)
```

#### Parameters

`SettingsChanged` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_RunUtilitiesSetup_CAMAPI_ApplicationMainForm_TCamApiRect_"></a> RunUtilitiesSetup\(TCamApiRect\)

```csharp
void RunUtilitiesSetup(TCamApiRect AnchorRect)
```

#### Parameters

`AnchorRect` [TCamApiRect](CAMAPI.ApplicationMainForm.TCamApiRect.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_SaveAsMachineSetup_System_String_"></a> SaveAsMachineSetup\(string\)

```csharp
void SaveAsMachineSetup(string FileName)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_SaveCurrentProject_CAMIPC_ExecuteContext_TExecuteContext__"></a> SaveCurrentProject\(ref TExecuteContext\)

```csharp
void SaveCurrentProject(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_SaveCurrentProjectAs_CAMIPC_ExecuteContext_TExecuteContext__"></a> SaveCurrentProjectAs\(ref TExecuteContext\)

```csharp
void SaveCurrentProjectAs(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_SaveProject"></a> SaveProject\(\)

```csharp
void SaveProject()
```

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_SaveProjectAs_System_String_"></a> SaveProjectAs\(string\)

```csharp
void SaveProjectAs(string FileName)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_ScreenToClient_CAMAPI_ApplicationMainForm_TCamApiRect_CAMIPC_ExecuteContext_TExecuteContext__"></a> ScreenToClient\(TCamApiRect, ref TExecuteContext\)

```csharp
TCamApiRect ScreenToClient(TCamApiRect R, ref TExecuteContext ExecuteContext)
```

#### Parameters

`R` [TCamApiRect](CAMAPI.ApplicationMainForm.TCamApiRect.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TCamApiRect](CAMAPI.ApplicationMainForm.TCamApiRect.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_SetActiveMainTab_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetActiveMainTab\(string, ref TExecuteContext\)

```csharp
void SetActiveMainTab(string TabId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`TabId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_SetCurrentInPrime_System_Boolean_"></a> SetCurrentInPrime\(bool\)

```csharp
void SetCurrentInPrime(bool Value)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_ShowExportGlbDialog_CAMIPC_ExecuteContext_TExecuteContext__"></a> ShowExportGlbDialog\(ref TExecuteContext\)

```csharp
void ShowExportGlbDialog(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_ShowHelpContents"></a> ShowHelpContents\(\)

```csharp
void ShowHelpContents()
```

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_ShowSnapshotManager_System_String_"></a> ShowSnapshotManager\(string\)

```csharp
void ShowSnapshotManager(string ProjectPath)
```

#### Parameters

`ProjectPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_ShowToolWindow_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> ShowToolWindow\(string, ref TExecuteContext\)

```csharp
void ShowToolWindow(string ToolID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ToolID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_ShowTutorialWnd"></a> ShowTutorialWnd\(\)

```csharp
void ShowTutorialWnd()
```

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_SupportRequest"></a> SupportRequest\(\)

```csharp
void SupportRequest()
```

### <a id="CAMIPC_ApplicationMainForm_ICamIpcApplicationMainForm_UnregisterHandler_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> UnregisterHandler\(string, ref TExecuteContext\)

```csharp
void UnregisterHandler(string HandlerIdent, ref TExecuteContext ExecuteContext)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

