# <a id="CAMIPC_Application_ICamIpcApplication"></a> Interface ICamIpcApplication

Namespace: [CAMIPC.Application](CAMIPC.Application.md)  
Assembly: CAMIPC.Application.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("5E2B8B0E-4B0A-4B7E-8B0A-5B4B7E8B0A5E")]
public interface ICamIpcApplication
```

## Properties

### <a id="CAMIPC_Application_ICamIpcApplication_ComponentsFramework"></a> ComponentsFramework

```csharp
ICamIpcComponentsFramework ComponentsFramework { get; }
```

#### Property Value

 [ICamIpcComponentsFramework](CAMIPC.ToolAssemblies.ICamIpcComponentsFramework.md)

### <a id="CAMIPC_Application_ICamIpcApplication_ExecutablePath"></a> ExecutablePath

```csharp
string ExecutablePath { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Application_ICamIpcApplication_IsAlive"></a> IsAlive

```csharp
bool IsAlive { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Application_ICamIpcApplication_IsAsyncWorkStarted"></a> IsAsyncWorkStarted

```csharp
bool IsAsyncWorkStarted { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Application_ICamIpcApplication_IsBusy"></a> IsBusy

```csharp
bool IsBusy { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Application_ICamIpcApplication_IsMainFormReady"></a> IsMainFormReady

```csharp
bool IsMainFormReady { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Application_ICamIpcApplication_IsWindowed"></a> IsWindowed

```csharp
bool IsWindowed { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Application_ICamIpcApplication_LastActionIdleSeconds"></a> LastActionIdleSeconds

```csharp
double LastActionIdleSeconds { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_Application_ICamIpcApplication_MachinesLibrary"></a> MachinesLibrary

```csharp
ICamIpcMachinesLibrary MachinesLibrary { get; }
```

#### Property Value

 [ICamIpcMachinesLibrary](CAMIPC.MachinesLibrary.ICamIpcMachinesLibrary.md)

### <a id="CAMIPC_Application_ICamIpcApplication_MacroManager"></a> MacroManager

```csharp
ICamIpcMacroManager MacroManager { get; }
```

#### Property Value

 [ICamIpcMacroManager](CAMIPC.Macros.ICamIpcMacroManager.md)

### <a id="CAMIPC_Application_ICamIpcApplication_MainForm"></a> MainForm

```csharp
ICamIpcApplicationMainForm MainForm { get; }
```

#### Property Value

 [ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)

### <a id="CAMIPC_Application_ICamIpcApplication_Paths"></a> Paths

```csharp
ICamIpcPaths Paths { get; }
```

#### Property Value

 [ICamIpcPaths](CAMIPC.Singletons.ICamIpcPaths.md)

### <a id="CAMIPC_Application_ICamIpcApplication_ProcessId"></a> ProcessId

```csharp
int ProcessId { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Application_ICamIpcApplication_UserTechOperationList"></a> UserTechOperationList

```csharp
ICamIpcUserTechOperationList UserTechOperationList { get; }
```

#### Property Value

 [ICamIpcUserTechOperationList](CAMIPC.UserTechOperation.ICamIpcUserTechOperationList.md)

## Methods

### <a id="CAMIPC_Application_ICamIpcApplication_AskCamAgent_System_String_System_Boolean_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> AskCamAgent\(string, bool, int, ref TExecuteContext\)

```csharp
string AskCamAgent(string message, bool interruptOnError, int timeoutMs, ref TExecuteContext ExecuteContext)
```

#### Parameters

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

`interruptOnError` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`timeoutMs` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Application_ICamIpcApplication_Close_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> Close\(bool, out TResultStatus\)

```csharp
IListString Close(bool AsyncMode, out TResultStatus ResultStatus)
```

#### Parameters

`AsyncMode` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_Application_ICamIpcApplication_CreateListener_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateListener\(ref TExecuteContext\)

```csharp
ICamIpcEventListener CreateListener(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcEventListener](CAMIPC.EventHandler.ICamIpcEventListener.md)

### <a id="CAMIPC_Application_ICamIpcApplication_CreateNewProject_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateNewProject\(ref TExecuteContext\)

```csharp
void CreateNewProject(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Application_ICamIpcApplication_CreateNewProjectInToolsMode_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreateNewProjectInToolsMode\(bool, ref TExecuteContext\)

```csharp
void CreateNewProjectInToolsMode(bool AdvancedTools, ref TExecuteContext ExecuteContext)
```

#### Parameters

`AdvancedTools` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Application_ICamIpcApplication_ExportCurrentProject_System_String_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> ExportCurrentProject\(string, bool, ref TExecuteContext\)

```csharp
void ExportCurrentProject(string TargetFileName, bool Overwrite, ref TExecuteContext ExecuteContext)
```

#### Parameters

`TargetFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Overwrite` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Application_ICamIpcApplication_GetActiveProject_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetActiveProject\(ref TExecuteContext\)

```csharp
ICamIpcProject GetActiveProject(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcProject](CAMIPC.Project.ICamIpcProject.md)

### <a id="CAMIPC_Application_ICamIpcApplication_GetDefaultListener"></a> GetDefaultListener\(\)

```csharp
ICamIpcEventListener GetDefaultListener()
```

#### Returns

 [ICamIpcEventListener](CAMIPC.EventHandler.ICamIpcEventListener.md)

### <a id="CAMIPC_Application_ICamIpcApplication_GetExtensionManager_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetExtensionManager\(ref TExecuteContext\)

```csharp
IIpcExtensionManager GetExtensionManager(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IIpcExtensionManager](CAMIPC.ExtensionManager.IIpcExtensionManager.md)

### <a id="CAMIPC_Application_ICamIpcApplication_GetIsFirstRun_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsFirstRun\(ref TExecuteContext\)

```csharp
bool GetIsFirstRun(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Application_ICamIpcApplication_GetLicenseInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetLicenseInfo\(ref TExecuteContext\)

```csharp
ICamIpcLicenseInfo GetLicenseInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcLicenseInfo](CAMIPC.Application.ICamIpcLicenseInfo.md)

### <a id="CAMIPC_Application_ICamIpcApplication_GetLogFilePath_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetLogFilePath\(ref TExecuteContext\)

```csharp
string GetLogFilePath(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Application_ICamIpcApplication_GetMachineKitManager_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMachineKitManager\(ref TExecuteContext\)

```csharp
ICamIpcMachineKitManager GetMachineKitManager(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMachineKitManager](CAMIPC.MachineKit.ICamIpcMachineKitManager.md)

### <a id="CAMIPC_Application_ICamIpcApplication_GetMachiningToolsManager_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMachiningToolsManager\(ref TExecuteContext\)

```csharp
ICamIpcMachiningToolsManager GetMachiningToolsManager(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMachiningToolsManager](CAMIPC.Tools.ICamIpcMachiningToolsManager.md)

### <a id="CAMIPC_Application_ICamIpcApplication_GetMainFormTimeOut_System_Int32_"></a> GetMainFormTimeOut\(int\)

```csharp
ICamIpcApplicationMainForm GetMainFormTimeOut(int timeout)
```

#### Parameters

`timeout` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamIpcApplicationMainForm](CAMIPC.ApplicationMainForm.ICamIpcApplicationMainForm.md)

### <a id="CAMIPC_Application_ICamIpcApplication_GetMainWorkMode_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMainWorkMode\(ref TExecuteContext\)

```csharp
TMainWorkMode GetMainWorkMode(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TMainWorkMode](CAMAPI.ApplicationMainForm.TMainWorkMode.md)

### <a id="CAMIPC_Application_ICamIpcApplication_GetMaterialRegistry_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMaterialRegistry\(ref TExecuteContext\)

```csharp
ICamIpcMaterialRegistry GetMaterialRegistry(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMaterialRegistry](CAMIPC.Application.ICamIpcMaterialRegistry.md)

### <a id="CAMIPC_Application_ICamIpcApplication_GetNewProjectUnits_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetNewProjectUnits\(ref TExecuteContext\)

```csharp
TSTSystemUnits GetNewProjectUnits(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TSTSystemUnits](STTypes.TSTSystemUnits.md)

### <a id="CAMIPC_Application_ICamIpcApplication_GetNotificationManager_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetNotificationManager\(ref TExecuteContext\)

```csharp
ICamIpcNotificationManager GetNotificationManager(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcNotificationManager](CAMIPC.Application.ICamIpcNotificationManager.md)

### <a id="CAMIPC_Application_ICamIpcApplication_GetPLMManager_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetPLMManager\(ref TExecuteContext\)

```csharp
IIpcPLMManager GetPLMManager(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IIpcPLMManager](CAMIPC.Extension.PLM.IIpcPLMManager.md)

### <a id="CAMIPC_Application_ICamIpcApplication_GetPort_CAMAPI_ResultStatus_TResultStatus__"></a> GetPort\(out TResultStatus\)

```csharp
int GetPort(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Application_ICamIpcApplication_GetPreviousVersion_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetPreviousVersion\(ref TExecuteContext\)

```csharp
string GetPreviousVersion(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Application_ICamIpcApplication_GetScadUi_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetScadUi\(ref TExecuteContext\)

```csharp
IScadIpcUi GetScadUi(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IScadIpcUi](SCADIPC.Model.IScadIpcUi.md)

### <a id="CAMIPC_Application_ICamIpcApplication_GetTheme_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetTheme\(ref TExecuteContext\)

```csharp
ICamIpcTheme GetTheme(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcTheme](CAMIPC.Application.ICamIpcTheme.md)

### <a id="CAMIPC_Application_ICamIpcApplication_GetThemes_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetThemes\(ref TExecuteContext\)

```csharp
ICamIpcThemeList GetThemes(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcThemeList](CAMIPC.Application.ICamIpcThemeList.md)

### <a id="CAMIPC_Application_ICamIpcApplication_GetUserAccount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetUserAccount\(ref TExecuteContext\)

```csharp
ICamIpcUserAccount GetUserAccount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcUserAccount](CAMIPC.Application.ICamIpcUserAccount.md)

### <a id="CAMIPC_Application_ICamIpcApplication_GetUtilityManager_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetUtilityManager\(ref TExecuteContext\)

```csharp
ICamIpcUtilityManager GetUtilityManager(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcUtilityManager](CAMIPC.Utilities.ICamIpcUtilityManager.md)

### <a id="CAMIPC_Application_ICamIpcApplication_GetVersion_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetVersion\(ref TExecuteContext\)

```csharp
string GetVersion(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Application_ICamIpcApplication_ImportToolsFromFile_CAMAPI_Generic_List_IListString_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> ImportToolsFromFile\(IListString, string, ref TExecuteContext\)

```csharp
IListString ImportToolsFromFile(IListString FileNames, string OperationID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FileNames` [IListString](CAMAPI.Generic.List.IListString.md)

`OperationID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_Application_ICamIpcApplication_ImportToolsFromPLM_System_String_CAMAPI_Generic_List_IListString_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> ImportToolsFromPLM\(string, IListString, string, string, ref TExecuteContext\)

```csharp
IListString ImportToolsFromPLM(string ExtensionTypeId, IListString ItemIds, string ConnectionId, string OperationID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ItemIds` [IListString](CAMAPI.Generic.List.IListString.md)

`ConnectionId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`OperationID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_Application_ICamIpcApplication_OpenProject_System_String_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> OpenProject\(string, bool, ref TExecuteContext\)

```csharp
void OpenProject(string FileName, bool AddToReOpen, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AddToReOpen` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Application_ICamIpcApplication_OpenProjectFromPLM_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> OpenProjectFromPLM\(string, string, ref TExecuteContext\)

```csharp
void OpenProjectFromPLM(string PLMItemId, string ConnectionId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`PLMItemId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ConnectionId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Application_ICamIpcApplication_RegisterHandler_System_String_CAMIPC_EventHandler_ICamIpcEventHandler_CAMIPC_EventHandler_ICamIpcEventListener_CAMIPC_ExecuteContext_TExecuteContext__"></a> RegisterHandler\(string, ICamIpcEventHandler, ICamIpcEventListener, ref TExecuteContext\)

```csharp
void RegisterHandler(string HandlerIdent, ICamIpcEventHandler Handler, ICamIpcEventListener Listener, ref TExecuteContext ExecuteContext)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Handler` [ICamIpcEventHandler](CAMIPC.EventHandler.ICamIpcEventHandler.md)

`Listener` [ICamIpcEventListener](CAMIPC.EventHandler.ICamIpcEventListener.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Application_ICamIpcApplication_RegisterWorkingThread_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> RegisterWorkingThread\(int, out TResultStatus\)

```csharp
void RegisterWorkingThread(int ThreadHandle, out TResultStatus ResultStatus)
```

#### Parameters

`ThreadHandle` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_Application_ICamIpcApplication_SaveCurrentProject_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SaveCurrentProject\(string, ref TExecuteContext\)

```csharp
void SaveCurrentProject(string FileName, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Application_ICamIpcApplication_SetActiveProjectMachine_CAMIPC_Machine_ICamIpcMachineInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetActiveProjectMachine\(ICamIpcMachineInfo, ref TExecuteContext\)

```csharp
void SetActiveProjectMachine(ICamIpcMachineInfo MachineInfo, ref TExecuteContext ExecuteContext)
```

#### Parameters

`MachineInfo` [ICamIpcMachineInfo](CAMIPC.Machine.ICamIpcMachineInfo.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Application_ICamIpcApplication_SetMainWorkMode_CAMAPI_ApplicationMainForm_TMainWorkMode_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetMainWorkMode\(TMainWorkMode, ref TExecuteContext\)

```csharp
void SetMainWorkMode(TMainWorkMode WorkMode, ref TExecuteContext ExecuteContext)
```

#### Parameters

`WorkMode` [TMainWorkMode](CAMAPI.ApplicationMainForm.TMainWorkMode.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Application_ICamIpcApplication_SetNewProjectUnits_STTypes_TSTSystemUnits_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetNewProjectUnits\(TSTSystemUnits, ref TExecuteContext\)

```csharp
void SetNewProjectUnits(TSTSystemUnits Units, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Units` [TSTSystemUnits](STTypes.TSTSystemUnits.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Application_ICamIpcApplication_SetTheme_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetTheme\(int, ref TExecuteContext\)

```csharp
void SetTheme(int ThemeIndex, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ThemeIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Application_ICamIpcApplication_StartAsyncWork_CAMAPI_ResultStatus_TResultStatus__"></a> StartAsyncWork\(out TResultStatus\)

```csharp
void StartAsyncWork(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_Application_ICamIpcApplication_StopAsyncWork_CAMAPI_ResultStatus_TResultStatus__"></a> StopAsyncWork\(out TResultStatus\)

```csharp
void StopAsyncWork(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_Application_ICamIpcApplication_UnregisterHandler_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> UnregisterHandler\(string, ref TExecuteContext\)

```csharp
void UnregisterHandler(string HandlerIdent, ref TExecuteContext ExecuteContext)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Application_ICamIpcApplication_UnregisterWorkingThread_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> UnregisterWorkingThread\(int, out TResultStatus\)

```csharp
void UnregisterWorkingThread(int ThreadHandle, out TResultStatus ResultStatus)
```

#### Parameters

`ThreadHandle` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_Application_ICamIpcApplication_WaitForAsyncWork_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> WaitForAsyncWork\(int, out TResultStatus\)

```csharp
void WaitForAsyncWork(int timeout, out TResultStatus ResultStatus)
```

#### Parameters

`timeout` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_Application_ICamIpcApplication_WaitForLoadingStarted_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> WaitForLoadingStarted\(int, out TResultStatus\)

```csharp
void WaitForLoadingStarted(int timeout, out TResultStatus ResultStatus)
```

#### Parameters

`timeout` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMIPC_Application_ICamIpcApplication_WaitForStarted_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> WaitForStarted\(int, out TResultStatus\)

```csharp
void WaitForStarted(int timeout, out TResultStatus ResultStatus)
```

#### Parameters

`timeout` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

