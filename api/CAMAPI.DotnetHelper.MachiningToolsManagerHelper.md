# <a id="CAMAPI_DotnetHelper_MachiningToolsManagerHelper"></a> Class MachiningToolsManagerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMachiningToolsManager](CAMAPI.Tools.ICamApiMachiningToolsManager.md)

```csharp
public static class MachiningToolsManagerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MachiningToolsManagerHelper](CAMAPI.DotnetHelper.MachiningToolsManagerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MachiningToolsManagerHelper_AddToolToProject_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Tools_ICamApiMachiningToolsManager__System_String_System_String_"></a> AddToolToProject\(ComWrapper<ICamApiMachiningToolsManager\>, string, string\)

Add tool to the current active project

```csharp
public static void AddToolToProject(this ComWrapper<ICamApiMachiningToolsManager> managerCom, string libraryPath, string toolId)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolsManager](CAMAPI.Tools.ICamApiMachiningToolsManager.md)\>

COM wrapper for machining tools manager

`libraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

Path to library, where tool is located

`toolId` [string](https://learn.microsoft.com/dotnet/api/system.string)

Unique identifier of the tool in the library

### <a id="CAMAPI_DotnetHelper_MachiningToolsManagerHelper_OpenExistingLibrary_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Tools_ICamApiMachiningToolsManager__System_String_"></a> OpenExistingLibrary\(ComWrapper<ICamApiMachiningToolsManager\>, string\)

Attach existing library to the manager, so it will be used for searching tools

```csharp
public static void OpenExistingLibrary(this ComWrapper<ICamApiMachiningToolsManager> managerCom, string libraryPath)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolsManager](CAMAPI.Tools.ICamApiMachiningToolsManager.md)\>

`libraryPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

