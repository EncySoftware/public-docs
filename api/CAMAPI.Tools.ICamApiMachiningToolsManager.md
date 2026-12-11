# <a id="CAMAPI_Tools_ICamApiMachiningToolsManager"></a> Interface ICamApiMachiningToolsManager

Namespace: [CAMAPI.Tools](CAMAPI.Tools.md)  
Assembly: CAMAPI.Tools.dll  

```csharp
[Guid("1D615FA9-5E39-4275-84E8-1A8CE245946B")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiMachiningToolsManager
```

## Methods

### <a id="CAMAPI_Tools_ICamApiMachiningToolsManager_AddToolToProject_System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> AddToolToProject\(string, string, out TResultStatus\)

```csharp
void AddToolToProject(string LibraryPath, string ToolID, out TResultStatus ResultStatus)
```

#### Parameters

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ToolID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_Tools_ICamApiMachiningToolsManager_OpenExistingLibrary_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> OpenExistingLibrary\(string, out TResultStatus\)

```csharp
void OpenExistingLibrary(string LibraryPath, out TResultStatus ResultStatus)
```

#### Parameters

`LibraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

