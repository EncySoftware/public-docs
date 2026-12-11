# <a id="CAMAPI_ToolAssemblies_ICamApiComponentsFramework"></a> Interface ICamApiComponentsFramework

Namespace: [CAMAPI.ToolAssemblies](CAMAPI.ToolAssemblies.md)  
Assembly: CAMAPI.ToolAssemblies.dll  

```csharp
[Guid("1EEB033B-20D1-45C0-A1E6-7AA01E7E0270")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiComponentsFramework
```

## Properties

### <a id="CAMAPI_ToolAssemblies_ICamApiComponentsFramework_LibraryManager"></a> LibraryManager

```csharp
ICamApiComponentLibraryManager LibraryManager { get; }
```

#### Property Value

 [ICamApiComponentLibraryManager](CAMAPI.ToolAssemblies.ICamApiComponentLibraryManager.md)

## Methods

### <a id="CAMAPI_ToolAssemblies_ICamApiComponentsFramework_CreateLibrary_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> CreateLibrary\(string, out TResultStatus\)

```csharp
ICamApiComponentLibrary CreateLibrary(string Path, out TResultStatus ResultStatus)
```

#### Parameters

`Path` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiComponentLibrary](CAMAPI.ToolAssemblies.ICamApiComponentLibrary.md)

