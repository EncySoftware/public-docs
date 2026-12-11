# <a id="AppStarterInterface_ISCStarterNativeUtils"></a> Interface ISCStarterNativeUtils

Namespace: [AppStarterInterface](AppStarterInterface.md)  
Assembly: AppStarterInterface.dll  

```csharp
[Guid("8737E4D6-AD3B-4145-964A-0E2A2E0A51D6")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ISCStarterNativeUtils
```

## Methods

### <a id="AppStarterInterface_ISCStarterNativeUtils_CheckRunParams_System_String_"></a> CheckRunParams\(string\)

```csharp
bool CheckRunParams(string parameters)
```

#### Parameters

`parameters` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="AppStarterInterface_ISCStarterNativeUtils_CheckSign_System_String_"></a> CheckSign\(string\)

```csharp
bool CheckSign(string fileName)
```

#### Parameters

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="AppStarterInterface_ISCStarterNativeUtils_DetachLoggers"></a> DetachLoggers\(\)

```csharp
void DetachLoggers()
```

### <a id="AppStarterInterface_ISCStarterNativeUtils_GetPidFolderPath"></a> GetPidFolderPath\(\)

```csharp
string GetPidFolderPath()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="AppStarterInterface_ISCStarterNativeUtils_InitLogs_System_Boolean_"></a> InitLogs\(bool\)

```csharp
void InitLogs(bool aprocDependentFileName)
```

#### Parameters

`aprocDependentFileName` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="AppStarterInterface_ISCStarterNativeUtils_Logger"></a> Logger\(\)

```csharp
IST_Logger Logger()
```

#### Returns

 [IST\_Logger](STLoggingInterface.IST_Logger.md)

### <a id="AppStarterInterface_ISCStarterNativeUtils_SetAppStarter_AppStarterInterface_ICAMAppStarter_"></a> SetAppStarter\(ICAMAppStarter\)

```csharp
void SetAppStarter(ICAMAppStarter appStarter)
```

#### Parameters

`appStarter` [ICAMAppStarter](AppStarterInterface.ICAMAppStarter.md)

### <a id="AppStarterInterface_ISCStarterNativeUtils_StopLog_System_Boolean_"></a> StopLog\(bool\)

```csharp
void StopLog(bool Free)
```

#### Parameters

`Free` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

