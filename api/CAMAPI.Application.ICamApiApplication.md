# <a id="CAMAPI_Application_ICamApiApplication"></a> Interface ICamApiApplication

Namespace: [CAMAPI.Application](CAMAPI.Application.md)  
Assembly: CAMAPI.Application.dll  

```csharp
[Guid("79A78312-DA90-46E8-8418-C4E71BBD1627")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiApplication
```

## Properties

### <a id="CAMAPI_Application_ICamApiApplication_AttributesManager"></a> AttributesManager

```csharp
ICamApiCustomAttributesManager AttributesManager { get; }
```

#### Property Value

 [ICamApiCustomAttributesManager](CAMAPI.CustomAttributes.ICamApiCustomAttributesManager.md)

### <a id="CAMAPI_Application_ICamApiApplication_ComponentsFramework"></a> ComponentsFramework

```csharp
ICamApiComponentsFramework ComponentsFramework { get; }
```

#### Property Value

 [ICamApiComponentsFramework](CAMAPI.ToolAssemblies.ICamApiComponentsFramework.md)

### <a id="CAMAPI_Application_ICamApiApplication_Constants"></a> Constants

```csharp
ICamApiConstants Constants { get; }
```

#### Property Value

 [ICamApiConstants](CAMAPI.Singletons.ICamApiConstants.md)

### <a id="CAMAPI_Application_ICamApiApplication_ExecutablePath"></a> ExecutablePath

```csharp
string ExecutablePath { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Application_ICamApiApplication_HotkeyManager"></a> HotkeyManager

```csharp
ICamApiHotkeyManager HotkeyManager { get; }
```

#### Property Value

 [ICamApiHotkeyManager](CAMAPI.ApplicationMainForm.ICamApiHotkeyManager.md)

### <a id="CAMAPI_Application_ICamApiApplication_IsFirstRun"></a> IsFirstRun

```csharp
bool IsFirstRun { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Application_ICamApiApplication_LanguageCode"></a> LanguageCode

```csharp
int LanguageCode { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Application_ICamApiApplication_LanguageName"></a> LanguageName

```csharp
string LanguageName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Application_ICamApiApplication_LastActionIdleSeconds"></a> LastActionIdleSeconds

```csharp
double LastActionIdleSeconds { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_Application_ICamApiApplication_LicenseInfo"></a> LicenseInfo

```csharp
ICamApiLicenseInfo LicenseInfo { get; }
```

#### Property Value

 [ICamApiLicenseInfo](CAMAPI.Application.ICamApiLicenseInfo.md)

### <a id="CAMAPI_Application_ICamApiApplication_LogFilePath"></a> LogFilePath

```csharp
string LogFilePath { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Application_ICamApiApplication_MachinesLibrary"></a> MachinesLibrary

```csharp
ICamApiMachinesLibrary MachinesLibrary { get; }
```

#### Property Value

 [ICamApiMachinesLibrary](CAMAPI.MachinesLibrary.ICamApiMachinesLibrary.md)

### <a id="CAMAPI_Application_ICamApiApplication_MachiningToolsManager"></a> MachiningToolsManager

```csharp
ICamApiMachiningToolsManager MachiningToolsManager { get; }
```

#### Property Value

 [ICamApiMachiningToolsManager](CAMAPI.Tools.ICamApiMachiningToolsManager.md)

### <a id="CAMAPI_Application_ICamApiApplication_MacroManager"></a> MacroManager

```csharp
ICamApiMacroManager MacroManager { get; }
```

#### Property Value

 [ICamApiMacroManager](CAMAPI.Macros.ICamApiMacroManager.md)

### <a id="CAMAPI_Application_ICamApiApplication_MainForm"></a> MainForm

```csharp
ICamApiApplicationMainForm MainForm { get; }
```

#### Property Value

 [ICamApiApplicationMainForm](CAMAPI.ApplicationMainForm.ICamApiApplicationMainForm.md)

### <a id="CAMAPI_Application_ICamApiApplication_MainWorkMode"></a> MainWorkMode

```csharp
TMainWorkMode MainWorkMode { get; set; }
```

#### Property Value

 [TMainWorkMode](CAMAPI.ApplicationMainForm.TMainWorkMode.md)

### <a id="CAMAPI_Application_ICamApiApplication_MaterialRegistry"></a> MaterialRegistry

```csharp
ICamApiMaterialRegistry MaterialRegistry { get; }
```

#### Property Value

 [ICamApiMaterialRegistry](CAMAPI.ViewPort.ICamApiMaterialRegistry.md)

### <a id="CAMAPI_Application_ICamApiApplication_PLMManager"></a> PLMManager

```csharp
IPLMManager PLMManager { get; }
```

#### Property Value

 [IPLMManager](CAMAPI.Extension.PLM.IPLMManager.md)

### <a id="CAMAPI_Application_ICamApiApplication_Paths"></a> Paths

```csharp
ICamApiPaths Paths { get; }
```

#### Property Value

 [ICamApiPaths](CAMAPI.Singletons.ICamApiPaths.md)

### <a id="CAMAPI_Application_ICamApiApplication_PreviousVersion"></a> PreviousVersion

```csharp
string PreviousVersion { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Application_ICamApiApplication_SmartHintManager"></a> SmartHintManager

```csharp
ICamApiSmartHintManager SmartHintManager { get; }
```

#### Property Value

 [ICamApiSmartHintManager](CAMAPI.Application.ICamApiSmartHintManager.md)

### <a id="CAMAPI_Application_ICamApiApplication_Started"></a> Started

```csharp
bool Started { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Application_ICamApiApplication_Theme"></a> Theme

```csharp
ICamApiTheme Theme { get; }
```

#### Property Value

 [ICamApiTheme](CAMAPI.Application.ICamApiTheme.md)

### <a id="CAMAPI_Application_ICamApiApplication_UserAccount"></a> UserAccount

```csharp
ICamApiUserAccount UserAccount { get; }
```

#### Property Value

 [ICamApiUserAccount](CAMAPI.Application.ICamApiUserAccount.md)

### <a id="CAMAPI_Application_ICamApiApplication_UserTechOperationList"></a> UserTechOperationList

```csharp
ICamApiUserTechOperationList UserTechOperationList { get; }
```

#### Property Value

 [ICamApiUserTechOperationList](CAMAPI.UserTechOperation.ICamApiUserTechOperationList.md)

### <a id="CAMAPI_Application_ICamApiApplication_UtilityManager"></a> UtilityManager

```csharp
ICamApiUtilityManager UtilityManager { get; }
```

#### Property Value

 [ICamApiUtilityManager](CAMAPI.Utilities.ICamApiUtilityManager.md)

### <a id="CAMAPI_Application_ICamApiApplication_Version"></a> Version

```csharp
string Version { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMAPI_Application_ICamApiApplication_AskCamAgent_System_String_System_Boolean_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> AskCamAgent\(string, bool, int, out TResultStatus\)

```csharp
string AskCamAgent(string message, bool interruptOnError, int timeoutMs, out TResultStatus ret)
```

#### Parameters

`message` [string](https://learn.microsoft.com/dotnet/api/system.string)

`interruptOnError` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`timeoutMs` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Application_ICamApiApplication_CreateNewProject_CAMAPI_ResultStatus_TResultStatus__"></a> CreateNewProject\(out TResultStatus\)

```csharp
void CreateNewProject(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Application_ICamApiApplication_CreateNewProjectInToolsMode_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> CreateNewProjectInToolsMode\(bool, out TResultStatus\)

```csharp
void CreateNewProjectInToolsMode(bool AdvancedTools, out TResultStatus ResultStatus)
```

#### Parameters

`AdvancedTools` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Application_ICamApiApplication_ExportCurrentProject_System_String_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> ExportCurrentProject\(string, bool, out TResultStatus\)

```csharp
void ExportCurrentProject(string TargetFileName, bool Overwrite, out TResultStatus ResultStatus)
```

#### Parameters

`TargetFileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Overwrite` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Application_ICamApiApplication_GetActiveProject_CAMAPI_ResultStatus_TResultStatus__"></a> GetActiveProject\(out TResultStatus\)

```csharp
ICamApiProject GetActiveProject(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiProject](CAMAPI.Project.ICamApiProject.md)

### <a id="CAMAPI_Application_ICamApiApplication_GetExtensionManager_CAMAPI_ResultStatus_TResultStatus__"></a> GetExtensionManager\(out TResultStatus\)

```csharp
IExtensionManager GetExtensionManager(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IExtensionManager](CAMAPI.Extensions.IExtensionManager.md)

### <a id="CAMAPI_Application_ICamApiApplication_GetMachineKitManager_CAMAPI_ResultStatus_TResultStatus__"></a> GetMachineKitManager\(out TResultStatus\)

```csharp
ICamApiMachineKitManager GetMachineKitManager(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiMachineKitManager](CAMAPI.MachineKit.ICamApiMachineKitManager.md)

### <a id="CAMAPI_Application_ICamApiApplication_GetNewProjectUnits_CAMAPI_ResultStatus_TResultStatus__"></a> GetNewProjectUnits\(out TResultStatus\)

```csharp
TSTSystemUnits GetNewProjectUnits(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TSTSystemUnits](STTypes.TSTSystemUnits.md)

### <a id="CAMAPI_Application_ICamApiApplication_GetNotificationManager_CAMAPI_ResultStatus_TResultStatus__"></a> GetNotificationManager\(out TResultStatus\)

```csharp
ICamApiNotificationManager GetNotificationManager(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiNotificationManager](CAMAPI.Application.ICamApiNotificationManager.md)

### <a id="CAMAPI_Application_ICamApiApplication_GetPrime_CAMAPI_ResultStatus_TResultStatus__"></a> GetPrime\(out TResultStatus\)

```csharp
object GetPrime(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="CAMAPI_Application_ICamApiApplication_GetScadUi_CAMAPI_ResultStatus_TResultStatus__"></a> GetScadUi\(out TResultStatus\)

```csharp
IScadApiUi GetScadUi(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiUi](SCADAPI.Model.IScadApiUi.md)

### <a id="CAMAPI_Application_ICamApiApplication_GetThemes_CAMAPI_ResultStatus_TResultStatus__"></a> GetThemes\(out TResultStatus\)

```csharp
ICamApiThemeList GetThemes(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiThemeList](CAMAPI.Application.ICamApiThemeList.md)

### <a id="CAMAPI_Application_ICamApiApplication_ImportToolsFromFile_CAMAPI_Generic_List_IListString_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> ImportToolsFromFile\(IListString, string, out TResultStatus\)

```csharp
IListString ImportToolsFromFile(IListString FileNames, string OperationID, out TResultStatus ResultStatus)
```

#### Parameters

`FileNames` [IListString](CAMAPI.Generic.List.IListString.md)

`OperationID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_Application_ICamApiApplication_ImportToolsFromPLM_System_String_CAMAPI_Generic_List_IListString_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> ImportToolsFromPLM\(string, IListString, string, string, out TResultStatus\)

```csharp
IListString ImportToolsFromPLM(string ExtensionTypeId, IListString ItemIds, string ConnectionId, string OperationID, out TResultStatus ResultStatus)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ItemIds` [IListString](CAMAPI.Generic.List.IListString.md)

`ConnectionId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`OperationID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_Application_ICamApiApplication_OpenProject_System_String_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> OpenProject\(string, bool, out TResultStatus\)

```csharp
void OpenProject(string FileName, bool AddToReOpen, out TResultStatus ResultStatus)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`AddToReOpen` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Application_ICamApiApplication_OpenProjectFromPLM_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> OpenProjectFromPLM\(string, string, out TResultStatus\)

```csharp
void OpenProjectFromPLM(string PLMItemId, string ConnectionId, out TResultStatus ResultStatus)
```

#### Parameters

`PLMItemId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ConnectionId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Application_ICamApiApplication_RegisterHandler_System_String_CAMAPI_EventHandler_ICamApiEventHandler_CAMAPI_Generic_List_IListString_CAMAPI_ResultStatus_TResultStatus__"></a> RegisterHandler\(string, ICamApiEventHandler, IListString, out TResultStatus\)

```csharp
void RegisterHandler(string HandlerIdent, ICamApiEventHandler Handler, IListString Events, out TResultStatus ResultStatus)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Handler` [ICamApiEventHandler](CAMAPI.EventHandler.ICamApiEventHandler.md)

`Events` [IListString](CAMAPI.Generic.List.IListString.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Application_ICamApiApplication_SaveCurrentProject_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SaveCurrentProject\(string, out TResultStatus\)

```csharp
void SaveCurrentProject(string FileName, out TResultStatus ResultStatus)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Application_ICamApiApplication_SetActiveProjectMachine_CAMAPI_Machine_ICamApiMachineInfo_CAMAPI_ResultStatus_TResultStatus__"></a> SetActiveProjectMachine\(ICamApiMachineInfo, out TResultStatus\)

```csharp
void SetActiveProjectMachine(ICamApiMachineInfo MachineInfo, out TResultStatus ResultStatus)
```

#### Parameters

`MachineInfo` [ICamApiMachineInfo](CAMAPI.Machine.ICamApiMachineInfo.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Application_ICamApiApplication_SetNewProjectUnits_STTypes_TSTSystemUnits_CAMAPI_ResultStatus_TResultStatus__"></a> SetNewProjectUnits\(TSTSystemUnits, out TResultStatus\)

```csharp
void SetNewProjectUnits(TSTSystemUnits Units, out TResultStatus ResultStatus)
```

#### Parameters

`Units` [TSTSystemUnits](STTypes.TSTSystemUnits.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Application_ICamApiApplication_SetTheme_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> SetTheme\(int, out TResultStatus\)

```csharp
void SetTheme(int ThemeIndex, out TResultStatus ResultStatus)
```

#### Parameters

`ThemeIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Application_ICamApiApplication_UnregisterHandler_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> UnregisterHandler\(string, out TResultStatus\)

```csharp
void UnregisterHandler(string HandlerIdent, out TResultStatus ResultStatus)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

